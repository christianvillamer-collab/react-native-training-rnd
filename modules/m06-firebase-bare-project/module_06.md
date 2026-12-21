# M06 — Firebase on a Bare Project

This module connects a new bare React Native app (`TodoApp`) to Firebase, adds email/password
authentication, stores to-dos in Firestore, and protects that data with per-user security rules.

The checkpoint is evidence-based: auth works on both platforms, and a rules test shows that one
signed-in user cannot read another user's data.

## 1. Use a development build for React Native Firebase

React Native Firebase modules (`app`, `auth`, `firestore`, `messaging`) include native code. They
are installed with npm, but they also require native iOS/Android configuration and a matching
development build. Expo Go is not the right runtime for this kind of native integration.

The project setup in this module uses:

- A new Expo app (Expo SDK 58 / React Native 0.88) with `expo-dev-client`.
- Dev/Staging/Prod variants in `app.config.js`, selected by `APP_VARIANT`.
- Matching EAS build profiles in `eas.json`.
- A disposable prebuild copy for native builds (`expo prebuild --clean` run outside the main repo),
  then `expo run:ios` / `expo run:android`.

For JS-only changes after the dev client is installed, start Metro from the main repo and reload the
app. Rebuild only when native code or native configuration changes.

## 2. Wire Firebase config files into native builds

Firebase config files connect the native app to the correct Firebase project/app:

- Android: `google-services.json`
- iOS: `GoogleService-Info.plist`

In this module, each environment has its own config file and `app.config.js` selects the right one
based on `APP_VARIANT`. The RNFirebase app/auth/messaging plugins and build properties are also
declared in `app.config.js` so prebuild can generate the native wiring.

Example shape:

```js
const getBundleId = () => {
  if (IS_DEV) return 'com.cvillamer13.todoapp.dev';
  if (IS_STAGING) return 'com.cvillamer13.todoapp.staging';
  return 'com.cvillamer13.todoapp';
};

ios: {
  bundleIdentifier: getBundleId(),
  googleServicesFile: getGoogleServiceInfoPlist(),
},
android: {
  package: getBundleId(),
  googleServicesFile: getGoogleServicesFile(),
},
plugins: [
  'expo-dev-client',
  '@react-native-firebase/app',
  '@react-native-firebase/auth',
  '@react-native-firebase/messaging',
  ['expo-build-properties', { ios: { useFrameworks: 'dynamic' }, android: { kotlinVersion: '2.3.0' } }],
]
```

The config files are required for the native Firebase SDKs, but they should not be committed to a
public repo. Keep them local (for example in a gitignored `firebase/` folder) and provide
environment-specific copies outside source control.

## 3. Make auth state the source of truth

The auth flow uses Firebase Auth email/password:

- Sign up: `createUserWithEmailAndPassword(getAuth(), email, password)`
- Sign in: `signInWithEmailAndPassword(getAuth(), email, password)`
- Sign out: `signOut(getAuth())`

Instead of manually tracking "logged in" in local state, the app subscribes to Firebase auth state:

```ts
useEffect(() => {
  const unsubscribe = onAuthStateChanged(getAuth(), (nextUser) => {
    setUser(nextUser);
    setInitializing(false);
  });

  return unsubscribe;
}, []);
```

The navigator uses that state to decide what to render:

- initializing -> loading indicator
- no user -> Sign In / Sign Up screens
- user -> Home screen

This keeps routing aligned with Firebase's real session state, including app startup and sign-out.

The implementation keeps Firebase calls behind a service (`src/services/authService.ts`) so screens
handle UI and error display, while the service owns auth SDK calls.

## 4. Model todos per user in Firestore

The to-do data is stored under the signed-in user's path:

```text
users/{uid}/todos/{todoId}
  title: string
  completed: boolean
  ownerUid: string
  createdAt: serverTimestamp()
  updatedAt: serverTimestamp()
```

This shape makes ownership visible in the path. The app subscribes only to the current user's
collection:

```ts
const todosCollection = (uid: string) =>
  collection(getFirestore(), 'users', uid, 'todos');

const q = query(todosCollection(uid), orderBy('createdAt', 'desc'));
return onSnapshot(q, ...);
```

Writes also stay inside that same user path (`addDoc`, `updateDoc`, `deleteDoc`). Keeping Firestore
calls in `src/services/todoService.ts` gives the UI one place to change when the data model evolves.

## 5. Lock data down with Firestore rules

Firestore security rules are evaluated by Firebase on every read/write request. The UI can help the
user do the right thing, but the rule is the actual access boundary.

The locked rule for this module:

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

This rule allows access only when there is an authenticated user and that user's UID matches the
`userId` segment in the path. It denies reads/writes to other users' todo documents and denies
everything outside the per-user todos path.

## 6. Prove the rule, not just the screen

A screen that only shows the current user's todos is not enough proof. The real check is whether
Firestore rejects a request for another user's path.

The proof used in this module:

1. Create User A and add a todo. Note User A's UID and the todo document ID.
2. Create User B.
3. In Firebase Console -> Firestore Database -> Rules -> Rules Playground, run a `get` simulation.
4. Set location to `users/<USER_A_UID>/todos/<USER_A_TODO_ID>`.
5. Set Authenticated to ON and Firebase UID to `<USER_B_UID>`.
6. Run the simulation. Expected result: **Simulated read denied**.

As a control, run the same path with Firebase UID set to `<USER_A_UID>`. Expected result:
**Simulated read allowed**.

This gives direct evidence that the rule blocks cross-user reads.

## Comprehension questions

1. Why does a React Native Firebase feature require a development build and native config files, not
   just an npm package install?
2. How does using `onAuthStateChanged` as the source of truth change the way the app decides whether
   to show auth screens or the home screen?
3. How does the `users/{uid}/todos/{todoId}` data model make per-user access rules easier to write
   and reason about?
4. When Firestore evaluates the rule `request.auth != null && request.auth.uid == userId`, what is
   it checking, and what happens when the condition is not met?
5. Why is a Rules Playground denied-read test stronger evidence than only observing that User B's
   app screen does not show User A's todos?

## Understanding Checklist

- [ ] I can explain which parts of Firebase setup happen in JavaScript, which happen in native
      config/build files, and why a rebuild is needed for native changes.
- [ ] I can explain how the app uses Firebase auth state to route between sign-in/sign-up and the
      signed-in home screen.
- [ ] I can describe the todo Firestore path/fields and explain why that structure fits per-user
      data ownership.
- [ ] I can read the Firestore rule in this module and explain which requests it allows and denies.
- [ ] I can describe a two-account or Rules Playground test that proves one user cannot read another
      user's todo data.
