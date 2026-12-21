# M06 Write-Up — Firebase on a Bare Project

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

I created a new `TodoApp` Expo bare/dev-client project (not `PersonalProfileApp`) for the Full-Stack To-Do App. I configured Dev/Staging/Prod app variants in `app.config.js` and EAS build profiles in `eas.json` (same variant pattern as M03), using one Firebase project with separate Firebase app configs per environment.

I installed React Native Firebase modules (`@react-native-firebase/app`, `auth`, `firestore`, `messaging`) and wired Firebase config files for Android/iOS. I then built an email/password auth flow (sign up, sign in, sign out) with `onAuthStateChanged` as the source of truth for routing. After sign-in, the app shows a per-user to-do list backed by Firestore.

The Firestore data model stores each todo under the signed-in user’s path: `users/{uid}/todos/{todoId}`. I added locked Firestore rules so only the authenticated owner can read/write their own todo documents, and I verified the rules with a Firebase Rules Playground test showing a different user is denied.

## Why it's built this way (key decisions)

- **Firestore data model:** `users/{uid}/todos/{todoId}` with fields `title` (string), `completed` (boolean), `ownerUid` (string), `createdAt` (server timestamp), `updatedAt` (server timestamp).
  - **Why this shape:** it scopes data by owner in the document path, which makes the security rule simple and reliable (`request.auth.uid == userId`). It also matches how the app reads data (subscribe to the current user’s `todos` subcollection only). I kept `ownerUid` in the document too so the record is explicit when inspecting data, even though the path is the main access boundary.
- **Security rule and proof:** the final rule allows read/write only when the user is signed in and their UID matches the `{userId}` path segment; everything else is denied.
  - **Failing/unsafe case (what to avoid):** the default “any signed-in user can read/write” starter rule is unsafe because *any* authenticated user could read or modify another user’s todos. Test mode/open rules are also unsafe for real data.
  - **Proof:** in Firestore Rules Playground I ran a `get` simulation on `users/<USER_A_UID>/todos/<USER_A_TODO_ID>` with **Authenticated = ON** and **Firebase UID = <USER_B_UID>**. Result: **Simulated read denied**. The owner case (Firebase UID = `<USER_A_UID>` on the same path) returned **Simulated read allowed**. Screenshot evidence: `./rules-playground-denied.png`.

## How to build it (teach it to the next trainee)

This guide uses the actual `TodoApp` setup from this module.

### 1) Create the app and install native Firebase packages

- Create a new Expo app (RN 0.88 / Expo SDK 58) and use a **development build** (not Expo Go) because React Native Firebase uses native modules.
- Install packages with Expo-compatible versions:
  - `npx expo install expo-dev-client expo-build-properties`
  - `npm install @react-native-firebase/app @react-native-firebase/auth @react-native-firebase/firestore @react-native-firebase/messaging`
- Use Node 24 LTS before installing/running (Firebase/RN tooling warns or behaves badly on older Node versions).

### 2) Configure Dev/Staging/Prod variants (M03 pattern)

In `app.config.js`, compute values from `APP_VARIANT` (`development` / `staging` / `production`):
- App name (`Todo Dev`, `Todo Staging`, `Todo`)
- Bundle ID / Android package (`com.cvillamer13.todoapp.dev`, `.staging`, prod base)
- Firebase config file paths (`googleServicesFile` for Android, `googleServicesFile` for iOS `GoogleService-Info.plist`)
- Plugins: `expo-dev-client`, RNFirebase app/auth/messaging plugins, and `expo-build-properties`

Important native-build setting used in this project:
- `expo-build-properties`: iOS `useFrameworks: "dynamic"` (RNFirebase v27 + SPM path failed with static linkage during `pod install`)
- Android `kotlinVersion: "2.3.0"` (fixed a Kotlin metadata mismatch when building RNFirebase Android modules)

In `eas.json`, create `development`, `staging`, `production` profiles and set `APP_VARIANT` in each profile’s `env`.

### 3) Add Firebase config files (native wiring)

Create Firebase app registrations for iOS/Android per environment and download:
- `google-services-dev.json` / `google-services-staging.json` / `google-services-prod.json` (Android)
- `GoogleService-Info-Dev.plist` / `GoogleService-Info-Staging.plist` / `GoogleService-Info-Prod.plist` (iOS)

Place them in `firebase/` locally and point `app.config.js` to them. For a public repo, **do not commit** these files (`firebase/` in `.gitignore`) and do not commit service-account keys.

Why native wiring is required: Firebase SDKs read platform config from native project files during native build. Installing npm packages alone does not configure the iOS/Android apps.

### 4) Prebuild/build as a dev client (disposable prebuild)

Do not run `expo prebuild --clean` in the main source repo. Use a disposable copy:

```bash
SRC="/path/to/TodoApp"
rm -rf /tmp/todoapp-dev
cp -R "$SRC" /tmp/todoapp-dev
cd /tmp/todoapp-dev
APP_VARIANT=development npx expo prebuild --clean
npx expo run:ios    # or npx expo run:android
```

After the dev client is installed, JS-only changes can be loaded from Metro (`npx expo start --dev-client` in the main repo).

### 5) Enable Firebase products

In Firebase Console:
- **Authentication → Sign-in method → Email/Password**: enable it.
- **Firestore Database**: create database (Native mode). Start in test mode only temporarily if needed, then publish locked rules.

### 6) Build auth (service + UI + auth gate)

Use RNFirebase modular API (v27) and keep Firebase calls in services:

- `src/services/authService.ts`
  - `subscribeToAuthChanges(onChange)` wraps `onAuthStateChanged(getAuth(), ...)`
  - `signIn(email, password)` wraps `signInWithEmailAndPassword`
  - `signUp(email, password)` wraps `createUserWithEmailAndPassword`
  - `signOutUser()` wraps `signOut`
- `src/components/SignInScreen.tsx` and `SignUpScreen.tsx` handle form state/validation and show Firebase errors.
- `src/navigation/RootNavigator.tsx` listens to auth state and routes:
  - loading → spinner
  - no user → Sign In / Sign Up
  - user → Home
- `App.tsx` stays thin and renders `RootNavigator`.

This makes auth state the source of truth (no manual “is logged in” flag).

### 7) Build per-user Firestore todos

`src/services/todoService.ts` owns Firestore access:
- Collection path: `collection(getFirestore(), 'users', uid, 'todos')`
- `subscribeToTodos(uid, ...)` uses `query(..., orderBy('createdAt', 'desc'))` + `onSnapshot`
- `addTodo` writes `title`, `completed: false`, `ownerUid`, `createdAt/updatedAt` server timestamps
- `toggleTodo` / `deleteTodo` update only docs under the current user’s path

`HomeScreen` calls the service; it does not call Firestore directly.

### 8) Lock down Firestore rules (worked example)

Publish this in Firestore Rules:

```rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/todos/{todoId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

How to prove it:
1. Create User A and add a todo. Note User A UID and todo document ID.
2. Create User B.
3. In Rules Playground, simulate `get` on `users/<USER_A_UID>/todos/<USER_A_TODO_ID>`.
4. Set Authenticated = ON, Firebase UID = `<USER_B_UID>`.
5. Run: result must be **Denied**.
6. Repeat with Firebase UID = `<USER_A_UID>`: result should be **Allowed**.

## Concepts worth explaining

### 1) How Firestore security rules actually evaluate
Firestore rules run on Firebase’s servers for every read/write request, not in your React Native UI. That means the app is not the real security boundary; the rule is. In this project, the rule matches `users/{userId}/todos/{todoId}` and checks two things: the request is authenticated (`request.auth != null`) and the signed-in UID matches the `userId` in the path (`request.auth.uid == userId`). If either condition fails, Firestore denies the request. This is why the Rules Playground proof matters: it tests the rule itself, independent of app code.

### 2) Why Firebase config files need native wiring (not just npm install)
`@react-native-firebase/*` packages include native iOS/Android code that integrates with the Firebase SDKs. Those SDKs need platform-specific config files (`GoogleService-Info.plist` for iOS, `google-services.json` for Android) and native build configuration (Gradle/Xcode/plugin wiring) so the app is registered with the correct Firebase project at build time. `npm install` only adds JS/native package code to `node_modules`; it does not inject the Firebase app credentials into the native projects. That’s why we had to place config files, configure `app.config.js` plugins, and rebuild/prebuild the dev client.

## What tripped me up

- **Node version mismatch:** Firebase packages warn for Node < 24.12.0; I had to switch to Node 24 LTS before installing/building reliably.
- **Public repo + Firebase config files:** the repo is public, so `firebase/` config files must not be committed. I kept them local and added `firebase/` to `.gitignore`.
- **iOS RNFirebase build failure (static frameworks):** prebuild failed with RNFirebase SPM + static linkage. Fix was `expo-build-properties` iOS `useFrameworks: "dynamic"`, then rerun disposable prebuild.
- **Android Kotlin metadata mismatch:** Android build failed with `firebase-auth` compiled with Kotlin metadata 2.4.0 while project Kotlin was 2.2.x. Fix was setting `expo-build-properties` Android `kotlinVersion: "2.3.0"`, then rerun disposable prebuild.
- **Firestore not created yet:** sign-up worked after enabling Email/Password auth, but adding a todo hung/stayed pending until Firestore Database was actually created in Firebase Console.
- **Disposable prebuild discipline:** I had to avoid running `prebuild --clean` in the main repo and rebuild from `/tmp` copies instead.

## Checkpoint evidence

- **Dev build runs on Android and iOS:** Android debug build completed (`BUILD SUCCESSFUL`) and Metro bundled on Android emulator (`Medium_Phone_API_37.0`); iOS dev build/Metro also ran in the same dev-client flow (iPhone simulator build from `/tmp/todoapp-dev` prebuild).
- **Auth works on both platforms:** Email/Password sign-up/sign-in/sign-out flow was tested on Android and iOS (both worked) after enabling Email/Password in Firebase Authentication. User could sign in and reach the Home screen.
- **Firestore write works:** after creating the Firestore database, adding a todo succeeded from the signed-in user.
- **Rules proof (user B cannot read user A’s data):** Firestore Rules Playground `get` simulation on `users/<USER_A_UID>/todos/<USER_A_TODO_ID>` with authenticated UID set to `<USER_B_UID>` returned **Simulated read denied**. Screenshot: `./rules-playground-denied.png`.
- **Cross-user app behavior:** signing in as a different user showed that the other user’s todo was not readable from that account (separate per-user path/query).

## What I'd do differently

- I would create/enable Firestore Database and Email/Password auth in Firebase Console before testing the app, to avoid confusing “it hangs / operation not allowed” errors.
- I would add a small debug note in the UI/logs for Firebase setup errors earlier (and keep a checklist for console setup steps).
- I would capture the “owner allowed” Rules Playground screenshot at the same time as the “other user denied” screenshot so the evidence pack is complete.
- I would keep a short `firebase/README.md` (without secrets) explaining the expected local config filenames for other developers using a public repo.
