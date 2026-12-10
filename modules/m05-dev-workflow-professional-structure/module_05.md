# M05 — Dev Workflow and Professional Structure

This module turns the working M04 `PersonalProfileApp` into a codebase a second engineer can join
without a tour. The app behavior stays the same, but the project gains a clear folder structure, a
storage service boundary, and TypeScript/ESLint/Prettier checks that catch mistakes early.

The checkpoint is practical: TypeScript and lint both pass, the app still runs on both platforms
after the folder move, and all persistence goes through the storage service.

## 1. Pick the right development loop

The default loop for this course is a **development build** (`expo-dev-client`), not Expo Go. Expo
Go is a fixed native runtime: it only contains the native modules bundled inside the Expo Go app.
Once a project depends on native modules outside that fixed set (or on a custom dev client), the JS
bundle expects native code that Expo Go cannot provide. In this project, the dev-client workflow and
native dependencies such as React Navigation's native screens/gesture handling make a matching
development build the safe default.

Inside that dev build, use the fastest loop that matches the change:

- **Fast Refresh** for JavaScript/TypeScript, React components, styles, and most app logic. It
  updates the running app and usually preserves component state.
- **Metro restart / app reload** when state or config gets confusing.
- **Native rebuild** when native code or native configuration changes: adding/updating a native
  dependency, changing app config/plugins that affect native projects, editing `ios/`/`android/`
  native files, or rebuilding the dev client.

React Native DevTools (the current replacement for the old Flipper workflow) is the place to inspect
logs, component behavior, and network requests during JS-level debugging.

## 2. Organize code by responsibility

M05 uses a standard top-level layout:

```text
assets/
src/
  components/
  navigation/
  services/
  utils/
```

Each folder has one job:

- `assets/` — static bundled files such as icons and splash images.
- `src/components/` — reusable UI components (and, in this strict M05 layout, the screen
  components).
- `src/navigation/` — navigators and route type definitions.
- `src/services/` — app services and integrations; persistence belongs here.
- `src/utils/` — pure helpers, validators, constants/tokens, and small type declarations.

For this project, the structure looks like this:

```text
assets/
src/
  components/
    EditProfileScreen.tsx
    Field.tsx
    ProfileScreen.tsx
    SettingsScreen.tsx
  navigation/
    RootNavigator.tsx
  services/
    storage/
      profileStorage.ts
      storageService.ts
      themeStorage.ts
    theme/
      ThemeContext.tsx
  utils/
    react-native-vector-icons.d.ts
    tokens.ts
    validation.ts
App.tsx
index.js
```

The point is not the folder names by themselves. The point is that a new engineer can predict where
to look: UI in `components`, route wiring in `navigation`, persistence in `services`, pure helpers in
`utils`.

## 3. Wrap AsyncStorage behind a storage service

Screens and contexts should not call AsyncStorage directly. A storage service gives the app one
persistence boundary.

The generic wrapper is the only module that imports AsyncStorage:

```ts
import AsyncStorage from '@react-native-async-storage/async-storage';

export const storageKeys = {
  profile: '@personalprofile/profile',
  theme: '@personalprofile/theme',
} as const;

export type StorageKey = (typeof storageKeys)[keyof typeof storageKeys];

async function getJSON<T>(key: StorageKey): Promise<T | null> {
  const raw = await AsyncStorage.getItem(key);
  if (raw === null) return null;
  try {
    return JSON.parse(raw) as T;
  } catch {
    return null;
  }
}

async function setJSON<T>(key: StorageKey, value: T): Promise<void> {
  await AsyncStorage.setItem(key, JSON.stringify(value));
}

async function getString(key: StorageKey): Promise<string | null> {
  return AsyncStorage.getItem(key);
}

async function setString(key: StorageKey, value: string): Promise<void> {
  await AsyncStorage.setItem(key, value);
}

async function remove(key: StorageKey): Promise<void> {
  await AsyncStorage.removeItem(key);
}

async function clearKeys(keys: StorageKey[]): Promise<void> {
  await AsyncStorage.multiRemove(keys);
}

export const storageService = { getJSON, setJSON, getString, setString, remove, clearKeys };
```

Domain modules sit on top of that wrapper:

```ts
export type Profile = { name: string; email: string; phone: string; bio: string };
export const emptyProfile: Profile = { name: '', email: '', phone: '', bio: '' };

export async function loadProfile(): Promise<Profile> {
  const data = await storageService.getJSON<Profile>(storageKeys.profile);
  if (!data || typeof data !== 'object') return emptyProfile;
  return { ...emptyProfile, ...data };
}
```

`profileStorage.ts` owns profile keys/defaults/shape handling. `themeStorage.ts` owns theme mode
loading and saving. `ThemeContext` and screens call these domain helpers, not AsyncStorage.

The boundary is easy to prove:

```bash
grep -R "@react-native-async-storage/async-storage" src App.tsx index.js
```

Only `src/services/storage/storageService.ts` should match.

## 4. Tighten TypeScript and linting

TypeScript and lint make the restructure safer. They catch broken imports, missing types, and
inconsistent code before the app reaches a device.

Install SDK-aligned tooling:

```bash
npx expo install typescript @types/react
npx expo install --dev eslint prettier eslint-config-expo eslint-config-prettier eslint-plugin-prettier
```

Keep TypeScript strict:

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": { "strict": true }
}
```

Convert app source files to `.ts`/`.tsx` in small batches, while keeping tool config files in the
format those tools expect. Add scripts so checks are easy to run:

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint": "expo lint",
    "format": "prettier --check ."
  }
}
```

Generated folders such as `ios/Pods` and build outputs should be excluded from Prettier checks with
`.prettierignore`.

## 5. Verify the restructure

A folder move is only done when behavior is unchanged.

Run the checks:

```bash
npx tsc --noEmit
npm run lint
grep -R "@react-native-async-storage/async-storage" src App.tsx index.js
```

Then run the app in the existing development build:

```bash
npx expo start --dev-client
```

For a JS/TS-only restructure, Fast Refresh or a normal reload is usually enough; no native rebuild
is required unless native dependencies or native config changed.

Confirm the M05 definition of done on both platforms: TypeScript/lint pass, the app runs after the
move, and every persistence path goes through the storage service. A quick manual pass should also
cover edit/save, restart persistence, theme toggle, clear-data, and navigation.

## 6. Constraints and open items

Keep these constraints in view:

- React Native 0.88, Expo SDK 58, React 19.3.0, Node 24 LTS.
- TypeScript from M01 in strict style; New Architecture always on.
- Xcode 26.4 or newer; Android `compileSdk 37` and `targetSdk 36`.
- `ios/` and `android/` stay committed. Expo-first workflow, with EAS Build throughout.
- Install SDK-aligned packages with `npx expo install`. EAS Update is out of scope.
- Use a development build for this project; Expo Go is not the default runtime.
- All persistence goes through the storage service, not direct AsyncStorage calls.

Migration context for this module: dropping Expo tooling later would mean owning more native/build
workflow directly; adding more Expo packages later is easiest when packages stay SDK-aligned and
native changes trigger a dev-client rebuild.

Open items to keep visible rather than silently settling: no trainer sign-off; both-platform
evidence should record exact device/simulator details; the optional `react-native init` comparison
is not required; ESLint may report a legacy-config notice depending on project setup; and cohort
items such as store accounts, real-device pool, Firebase ownership, end-to-end tool, and exact
point versions remain unresolved.

## Comprehension questions

1. Why is a development build the right default for this project, and when would Expo Go be the wrong runtime choice?
2. When you change a React Native project, how do you decide whether Fast Refresh is enough or a native rebuild is required?
3. How do the `components`, `navigation`, `services`, `utils`, and `assets` folders reduce confusion for the next engineer working on this app?
4. What does the storage service boundary buy you, and why should screens and contexts depend on domain storage helpers instead of AsyncStorage?
5. How do TypeScript, ESLint, and Prettier make a folder restructure safer without changing the app's user-facing behavior?

## Understanding Checklist

- [ ] I can explain why this project uses a development build by default and what limitation makes Expo Go unsuitable once native modules are involved.
- [ ] I can choose between Fast Refresh, reload, and a native rebuild based on whether a change is JS-only or native/config-related.
- [ ] I can describe where a new component, navigator, service, helper, or asset belongs in the M05 folder structure and why.
- [ ] I can explain the storage service interface and verify that only the wrapper imports AsyncStorage.
- [ ] I can run the TypeScript/lint checks and explain how they protect behavior during a restructure.
