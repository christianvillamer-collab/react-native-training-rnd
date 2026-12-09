# M04 Write-Up — Core Components, Layout and Navigation

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

Built the M04 Personal Profile App flow on top of the M03 `PersonalProfileApp` (Expo SDK 58 / RN
0.88.1, committed `ios/` and `android/`).

- **Navigation (React Navigation 7.x):** a bottom-tab root with two tabs — **Profile** and
  **Settings**. The Profile tab contains a native stack (`ProfileHome` → `EditProfile`).
- **Profile screen:** avatar image, saved name/bio/email/phone, and an **Edit profile** button.
- **Edit Profile screen:** controlled `TextInput` fields for name, email, phone, and bio; inline
  validation; Save and Cancel actions.
- **Settings screen:** dark/light theme toggle, app version line (`1.0.0` from `expo-constants`),
  and a **Clear all data** button with confirmation.
- **Persistence:** profile saved to AsyncStorage key `@personalprofile/profile`; theme saved to
  `@personalprofile/theme`. Profile reloads on focus; theme loads on app start.
- **Theming/tokens:** small `StyleSheet` token file (`src/theme/tokens.js`) with light/dark color
  sets and spacing/radii/type sizes; `ThemeContext` provides colors/mode/toggle.
- **Accessibility checklist:** `PersonalProfileApp/docs/accessibility-checklist.md` (reused later in
  M09/capstone).

Project files added in `PersonalProfileApp`:

```text
App.js
src/context/ThemeContext.js
src/navigation/RootNavigator.js
src/screens/ProfileScreen.js
src/screens/EditProfileScreen.js
src/screens/SettingsScreen.js
src/storage/profileStorage.js
src/theme/tokens.js
docs/accessibility-checklist.md
```

Dependencies added (SDK-aligned with `npx expo install`):

```text
@react-navigation/native
@react-navigation/native-stack
@react-navigation/bottom-tabs
react-native-screens
react-native-gesture-handler
expo-constants
```

## Why it's built this way (key decisions)

- **Navigation structure (tabs + stack):** I used a bottom tab navigator for the two top-level areas
  (Profile, Settings) and a native stack inside the Profile tab for `ProfileHome` → `EditProfile`.
  Tabs make the two main destinations always visible and exercise tab navigation; the stack gives
  the natural push/pop flow for editing and back behavior (header back, Android hardware back, iOS
  swipe back). This also keeps route responsibilities clear: profile viewing/editing is one flow,
  app settings is another.
- **Form validation rules:** Name must be 2–50 trimmed characters (rejects empty/too-short input but
  allows normal names). Email must match a simple practical pattern (`local@domain.tld`) and be <=
  254 chars — enough for UX validation without pretending to fully validate every RFC case. Phone is
  normalized by removing spaces/dashes/parentheses/dots, then must be optional `+` followed by 7–15
  digits. I validated on blur and on Save, then revalidated changed fields after they were touched;
  this avoids noisy errors on every keystroke while still blocking invalid saves. Save trims values
  before persisting.
- **Accessibility checklist:** The checklist covers names/roles, icon-only labels, tap targets
  (48/min height), form labels + keyboard/autocomplete + announced errors, switch state, headings,
  dynamic type, light/dark contrast, no color-only meaning, a screen-reader pass, focus/order/modal
  behavior, and image labels. These were chosen because they catch the most common RN failures for
  this screen set: unlabeled controls, unusable small targets, form errors only shown by color,
  broken large-text layout, and invisible state changes.
- **Theme/state placement:** Theme is stored in Context (`ThemeContext`) because the course rule is
  Context for theme/auth session. Profile data is local persisted screen data loaded/saved through a
  small storage module (`profileStorage.js`), which also makes the M05 “storage service” refactor
  straightforward.
- **StyleSheet, not NativeWind:** NativeWind would add Babel/Metro config and another dependency to
  track on SDK upgrades. With no trainer approval available, I kept the default `StyleSheet` path.

## How to build it (teach it to the next trainee)

Worked example: the **Edit Profile** screen (`src/screens/EditProfileScreen.js`).

### 1. Rebuild the Dev client after adding navigation native deps

`react-native-screens` and `react-native-gesture-handler` include native code. The old M03 dev
client does not include them, so install deps and rebuild.

```bash
cd /Users/ve250412/Desktop/React-native-training/PersonalProfileApp
npx expo install @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs react-native-screens react-native-gesture-handler
npx expo install expo-constants
npx expo-doctor
```

Because this course keeps `ios/` and `android/` committed, EAS/local native builds use native folder
values. Build a dev client from a disposable copy (do not run `prebuild --clean` in the working
repo):

```bash
SRC="$PWD"
rm -rf /tmp/pp-m04-dev
cp -R "$SRC" /tmp/pp-m04-dev
cd /tmp/pp-m04-dev
APP_VARIANT=development npx expo prebuild --clean
```

Verify identity and restore M02 font links in the disposable copy:

```bash
grep -n "applicationId\|versionCode\|versionName" android/app/build.gradle
grep -n "app_name" android/app/src/main/res/values/strings.xml
# restore android/app/build.gradle fonts.gradle apply line
# restore ios/*/Info.plist UIAppFonts Ionicons.ttf
```

Build/install the Dev client (local toolchain works when EAS free quota is exhausted):

```bash
npx expo run:android
npx expo run:ios
```

### 2. Wire the root

`App.js` puts providers in the right order:

```js
import 'react-native-gesture-handler';
import { GestureHandlerRootView } from 'react-native-gesture-handler';
import { SafeAreaProvider } from 'react-native-safe-area-context';

export default function App() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <SafeAreaProvider>
        <ThemeProvider>
          <AppContent />
        </ThemeProvider>
      </SafeAreaProvider>
    </GestureHandlerRootView>
  );
}
```

`RootNavigator.js` owns `NavigationContainer` and the tabs+stack. The Profile tab hides its tab
header and uses a native stack header.

### 3. Build the Edit Profile screen

The screen receives the current profile through route params:

```js
const initial = route.params?.profile ?? { name: '', email: '', phone: '', bio: '' };
const [form, setForm] = useState(initial);
const [errors, setErrors] = useState({});
```

Validation is plain JavaScript so the rules are easy to inspect:

```js
function validate(profile) {
  const errors = {};
  const name = profile.name.trim();
  const email = profile.email.trim();
  const phone = profile.phone.trim();

  if (name.length < 2 || name.length > 50) errors.name = 'Name must be 2-50 characters.';
  const emailOk = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email) && email.length <= 254;
  if (!emailOk) errors.email = 'Enter a valid email address.';
  const digits = phone.replace(/[\s\-().]/g, '');
  if (!/^\+?\d{7,15}$/.test(digits)) errors.phone = 'Enter a valid phone number (7-15 digits).';
  return errors;
}
```

The form validates on blur and on save:

```js
async function onSave() {
  const nextErrors = validate(form);
  setErrors(nextErrors);
  setTouched({ name: true, email: true, phone: true, bio: true });
  if (Object.keys(nextErrors).length > 0) return;
  await saveProfile({ ...form, name: form.name.trim(), email: form.email.trim(), phone: form.phone.trim(), bio: form.bio.trim() });
  navigation.goBack();
}
```

Keyboard/safe-area handling uses:

```js
<SafeAreaView style={{ flex: 1 }} edges={['left', 'right', 'bottom']}>
  <KeyboardAvoidingView behavior={Platform.OS === 'ios' ? 'padding' : undefined}>
    <ScrollView keyboardShouldPersistTaps="handled">...</ScrollView>
  </KeyboardAvoidingView>
</SafeAreaView>
```

Android already uses `windowSoftInputMode="adjustResize"`, so the keyboard avoid behavior is only
applied on iOS to avoid double movement.

### 4. Persist and reload

`profileStorage.js` keeps AsyncStorage calls in one place:

```js
export const PROFILE_KEY = '@personalprofile/profile';
export async function saveProfile(profile) {
  await AsyncStorage.setItem(PROFILE_KEY, JSON.stringify(profile));
}
export async function loadProfile() { /* JSON.parse with fallback */ }
```

`ProfileScreen` reloads on focus with `useFocusEffect`, so after Save + `goBack()` the profile
reflects stored data. Restarting the app confirms persistence.

### 5. Run and verify

```bash
cd /Users/ve250412/Desktop/React-native-training/PersonalProfileApp
npx expo start --dev-client
# press i / a
```

If Android Dev client cannot reach Metro, run:

```bash
adb reverse tcp:8081 tcp:8081
```

## Concepts worth explaining

### 1. Safe areas and keyboard handling are layout problems, not just visual polish

Safe areas and keyboard space are both “insets” that steal usable screen space. The fix is to make
layout aware of them instead of hard-coding padding. `SafeAreaProvider` gives the app one source of
safe-area measurements; screens use `SafeAreaView` (or insets) so content stays below notches/status
bars/home indicators. For forms, `KeyboardAvoidingView` moves/shrinks content when the keyboard
appears, and `ScrollView` with `keyboardShouldPersistTaps="handled"` lets the user tap Save without
the keyboard swallowing the touch. The important detail is platform difference: iOS often needs
padding behavior, while Android is already configured with `adjustResize`, so adding the same
keyboard avoidance there can double-shift the UI.

### 2. What an accessibility checklist is really checking

The checklist is not a separate “a11y feature”; it is a way to verify that the UI exposes meaning
through semantics, not just appearance. A sighted user can infer that a pencil icon means edit, but
a screen reader needs `accessibilityLabel` and `accessibilityRole`. A visible red error helps, but
text and `accessibilityLiveRegion` make it understandable without color. A Switch looks obvious, but
assistive tech needs its state. Dynamic type and contrast checks prove the layout still works when
users change system settings you don’t control. Passing the checklist means the same screen works by
touch, sight, large text, dark mode, and screen reader.

## What tripped me up

- **Old dev client after adding native deps:** after installing React Navigation/native deps, the
  previously installed Dev client could not load the new native modules. The fix was to rebuild a
  Dev client (disposable copy + prebuild for correct Dev identity, then local `expo run:*` because
  EAS free Android quota was exhausted).
- **Android emulator couldn’t reach Metro:** iOS worked, but Android Dev client could not fetch
  `http://localhost:8081` because emulator localhost is the emulator itself. Fix: `adb reverse
  tcp:8081 tcp:8081` (or use `http://10.0.2.2:8081`).
- **EAS quota / workflow constraint:** the M03/M04 course rule prefers EAS Build, but the free plan
  hit the Android build limit. Local `expo run:ios/android` from a disposable prebuilt copy was used
  to keep moving; this is an environment constraint to record, not a change to the app identity
  model.
- **Clear-data state vs storage:** clearing AsyncStorage removes persisted values, but in-memory
  theme state would remain unless reset. The Settings clear action resets theme state after clearing
  keys.

## Checkpoint evidence

- **Data survives restart:** edited profile fields (name/email/phone/bio), saved, force-closed the
  app, reopened it — saved profile data was still present on both Android and iOS.
- **Navigation works on both platforms:** bottom tabs (Profile/Settings) switch correctly; Profile →
  Edit Profile pushes; back works via header back, Android hardware back, and iOS swipe back.
- **Validation/keyboard:** invalid name/email/phone showed inline errors and blocked Save; corrected
  values saved successfully. Keyboard did not block access to Save.
- **Dark mode/version:** dark/light toggle worked in Settings; version line showed `1.0.0`.
- **Accessibility:** accessibility checklist written at
  `PersonalProfileApp/docs/accessibility-checklist.md`. Manual pass reported: VoiceOver/screen
  reader checks worked, dynamic type worked, dark mode worked on both platforms. (Record
  device/emulator details in the checklist test record before final trainer review.)

## What I'd do differently

- Commit the M04 skeleton in smaller checkpoints (navigation skeleton, then persistence, then a11y)
  so each DoD claim maps to a specific commit.
- Add a small automated smoke test for the validation function before wiring the UI, since the
  rules are easy to unit test and easy to regress.
- Move AsyncStorage calls behind a `storageService` interface during M04 (instead of waiting for M05)
  to avoid touching screens again during the restructure.
