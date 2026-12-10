# M05 Write-Up — Dev Workflow and Professional Structure

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.
>
> Drafted from the actual M05 work; review and adjust to your own voice before final review.

## What I built

Restructured the M04 `PersonalProfileApp` (Expo SDK 58 / RN 0.88.1, dev-client workflow) into a
standard folder layout and tightened the project tooling.

- **Folder layout (strict M05 view):**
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
- **Storage service:** `src/services/storage/storageService.ts` is the only module that imports
  `@react-native-async-storage/async-storage`. Domain helpers (`profileStorage.ts`,
  `themeStorage.ts`) handle keys/defaults/shape checks.
- **TypeScript/lint:** strict TS (`expo/tsconfig.base`, `strict: true`), ESLint/Prettier packages
  installed, scripts added (`typecheck`, `lint`, `format`), `.prettierignore` added to exclude
  generated/native build folders.
- **Behavior preserved:** app runs the same after restructure (profile edit/save, theme toggle,
  persistence, clear data, navigation).

## Why it's built this way (key decisions)

- **Storage service interface:** I used a small generic AsyncStorage wrapper plus domain-specific
  helpers.
  - `storageService` exposes `getJSON`, `setJSON`, `getString`, `setString`, `remove`, `clearKeys`.
  - `profileStorage` owns the `Profile` type, `emptyProfile`, and `loadProfile`/`saveProfile`/
    `clearProfile`/`clearAllData`.
  - `themeStorage` owns `ThemeMode` and `loadThemeMode`/`saveThemeMode`/`clearThemeMode`.
  This keeps the raw storage API in one place, gives one place to change keys or swap storage later,
  and prevents screens/context from knowing AsyncStorage details. Domain helpers return safe
  defaults (e.g. `emptyProfile`) so UI code doesn’t need to handle missing JSON.
- **Folder structure:** I used the brief’s required folders (`components`, `navigation`, `services`,
  `utils`, `assets`) as the top-level `src` view. Screens were placed in `components/` to keep the
  strict 5-folder view; navigation stays isolated; persistence lives in `services/storage`; pure
  validation/tokens/types live in `utils/`. Next time I would consider a dedicated `screens/` folder
  if the team prefers screen/component separation, but for M05 the required structure is satisfied.

## How to build it (teach it to the next trainee)

Worked example: wrapping AsyncStorage behind a clean storage service.

1. **Install TypeScript (SDK-aligned) and enable strict mode.**
   ```bash
   cd PersonalProfileApp
   npx expo install typescript @types/react
   ```
   `tsconfig.json`:
   ```json
   {
     "extends": "expo/tsconfig.base",
     "compilerOptions": { "strict": true }
   }
   ```

2. **Create the only AsyncStorage wrapper.**
   `src/services/storage/storageService.ts`:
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
     try { return JSON.parse(raw) as T; } catch { return null; }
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
   async function remove(key: StorageKey): Promise<void> { await AsyncStorage.removeItem(key); }
   async function clearKeys(keys: StorageKey[]): Promise<void> { await AsyncStorage.multiRemove(keys); }

   export const storageService = { getJSON, setJSON, getString, setString, remove, clearKeys };
   ```

3. **Add domain storage modules.**
   `profileStorage.ts` defines `Profile`/`emptyProfile` and uses `storageService.getJSON/setJSON/remove`.
   `themeStorage.ts` defines `ThemeMode` and uses `getString/setString/remove` (theme is stored as a
   plain string value).

4. **Replace direct AsyncStorage usage.**
   - `ThemeContext` loads/saves theme via `themeStorage` (no AsyncStorage import).
   - `SettingsScreen` clears data via `clearAllData()` and resets theme via `setTheme('light')`.
   - Screens load/save profile via `profileStorage`.

5. **Prove the boundary.**
   ```bash
   grep -R "@react-native-async-storage/async-storage" src App.tsx index.js
   ```
   Only `src/services/storage/storageService.ts` should match.

6. **Convert source files to TS/TSX and fix types.**
   Rename app source files (`.js` -> `.ts`/`.tsx`), keep tool config files as JS when appropriate.
   Run:
   ```bash
   npx tsc --noEmit
   ```

7. **Set up lint/format scripts and run checks.**
   ```bash
   npx expo install --dev eslint prettier eslint-config-expo eslint-config-prettier eslint-plugin-prettier
   npm run lint
   npm run typecheck
   ```

8. **Run the app (no native rebuild needed for JS/TS-only restructure).**
   ```bash
   npx expo start --dev-client
   ```
   Open the existing Dev client on iOS and Android.

## Concepts worth explaining

- **Fast Refresh vs native rebuild:** Fast Refresh updates JS/React code in the running app and
  usually keeps component state. It is right for UI, logic, and TypeScript refactors like this
  module. A native rebuild is needed when native code or native configuration changes — for example
  adding a native module, changing app config/plugins that affect native projects, or rebuilding a
  dev client. M05 was mostly JS/TS restructuring, so restarting Metro/dev client was enough.
- **Why Expo Go couldn’t run this app:** Expo Go is a fixed runtime that only contains the native
  modules bundled into Expo Go. This project uses a development build and native modules such as
  `react-native-screens` / gesture handler / dev-client setup. The JS bundle expects native code
  that Expo Go may not provide, so the app must run in a matching dev build.

## What tripped me up

- `npx tsc --noEmit` only type-checks; it does not rename/convert files. After renaming `.js` files
  to `.ts/.tsx`, strict TS surfaced missing types (`ThemeContext` value typed as `null`, screen
  props, form error maps, icon types).
- A duplicate `profileStorage.js` remained next to `profileStorage.ts` during the move; removing the
  `.js` copy avoided confusion.
- `ThemeContext` still imported AsyncStorage directly at first, which violated the M05 rule; moving
  theme persistence into `themeStorage` fixed the boundary.
- Prettier reported many `ios/Pods` files before adding `.prettierignore`.

## Checkpoint evidence

TypeScript and lint pass:

```text
ve250412@STI-09PVGX-WFH PersonalProfileApp % npx tsc --noEmit
ve250412@STI-09PVGX-WFH PersonalProfileApp % npm run lint

> personalprofileapp@1.0.0 lint
> expo lint

Using legacy ESLint config. Consider upgrading to flat config.
```

Storage boundary check:

```text
ve250412@STI-09PVGX-WFH PersonalProfileApp % grep -R "@react-native-async-storage/async-storage" src App.tsx index.js
src/services/storage/storageService.ts:import AsyncStorage from '@react-native-async-storage/async-storage';
```

App runtime: app runs after the restructure with `npx expo start --dev-client` (no app errors
reported). Confirmed on the development build used for this stage; verify both iOS and Android before
trainer review and record device/simulator details.

## What I'd do differently

- Move files in smaller commits (folder move, TS conversion, storage boundary, lint fixes) so
  breakage is easier to isolate.
- Decide the screen/component folder rule up front (strict 5-folder view vs keeping `screens/`) to
  avoid a second restructure.
- Add a small unit test for `validateProfile` before/while extracting it to `utils/`.
- If doing the optional take-home: compare the Expo dev-client workflow to a plain
  `react-native init` app by copying `src/` across and noting which native/tooling setup Expo
  manages for you.
