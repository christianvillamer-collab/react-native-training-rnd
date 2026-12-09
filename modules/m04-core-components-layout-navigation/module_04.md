# M04 — Core Components, Layout and Navigation

This module turns the M03 `PersonalProfileApp` into a small but real screen flow: Profile, Edit
Profile, and Settings. The work is not only drawing UI. It connects core components, navigation,
layout constraints, theme state, persistence, and accessibility into one app that behaves correctly
on both platforms.

The checkpoint is practical: data survives an app restart, navigation works on both platforms, and
the accessibility checklist passes and is written down for reuse.

## 1. Choose a navigation structure that matches the job

Navigation should reflect the user’s mental model. In this stage, Profile and Settings are two
top-level destinations, so they belong in a bottom tab navigator. Editing the profile is a focused
task inside the Profile flow, so it belongs on a native stack pushed from the Profile tab.

```text
RootTabs
├── ProfileTab (native stack)
│   ├── ProfileHome
│   └── EditProfile
└── Settings
```

This shape exercises both navigators required by the brief. The tab bar keeps top-level areas
visible, while the stack gives the expected push/pop flow for editing: header back, Android
hardware back, and iOS swipe-back gesture.

The native stack depends on native modules. Install SDK-aligned packages with `npx expo install`:

```bash
npx expo install @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs
npx expo install react-native-screens react-native-gesture-handler react-native-safe-area-context
```

`react-native-screens` provides native screen primitives used by the native stack. `react-native-
gesture-handler` supports native gestures. Because these are native dependencies, a development
build that was created before they were added must be rebuilt.

The root provider order matters:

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

`GestureHandlerRootView` wraps the app so gestures work reliably. `SafeAreaProvider` publishes inset
measurements. `ThemeProvider` exposes theme state to screens and navigation. `NavigationContainer`
owns the navigator tree.

Route params should stay serializable. Passing the current profile to `EditProfile` is a simple way
to prefill the form:

```js
navigation.navigate('EditProfile', { profile });
```

Keep param shapes stable so they can be typed cleanly when TypeScript is tightened in M05.

## 2. Build screens with core components and small design tokens

The M04 screens use the core React Native building blocks: `View` for layout, `Text` for content,
`Image` for the avatar, `ScrollView` for screen content, `Pressable` for actions, and `TextInput`
for the edit form. `FlatList` is the right choice for long or dynamic lists because it virtualizes
rows; avoid nesting a `FlatList` inside a `ScrollView` unless there is a deliberate reason and the
list is fully constrained.

Layout is Flexbox-first. React Native defaults to `flexDirection: 'column'`, so most screens are
built by composing columns and rows, spacing with gaps/padding, and allowing content to grow or
shrink. Prefer flexible layout rules over fixed coordinates so the same screen survives font-size
changes, small phones, and larger devices.

A small `StyleSheet` token file keeps the UI consistent:

```js
export const spacing = { xs: 4, sm: 8, md: 12, lg: 16, xl: 24, xxl: 32 };
export const lightColors = { background: '#FFFFFF', text: '#111827', primary: '#2563EB' };
export const darkColors = { background: '#111827', text: '#F9FAFB', primary: '#60A5FA' };
```

Tokens are not a design system. They are a small shared vocabulary for values that would otherwise
be repeated as magic numbers. `StyleSheet.create` keeps styles colocated and readable.

NativeWind is an optional alternative for utility-class styling, but it adds Babel/Metro config and
another dependency to track across Expo SDK upgrades. The default for this course is `StyleSheet`.

## 3. Handle safe areas, keyboard, and device changes

Safe areas and the keyboard are layout constraints. They reduce the space available for content, so
the layout must respond to them instead of assuming a fixed screen rectangle.

`SafeAreaProvider` should exist once at the root. Each screen can then use `SafeAreaView` or
`useSafeAreaInsets` to keep content away from notches, status bars, and home indicators:

```js
<SafeAreaView style={{ flex: 1 }} edges={['left', 'right', 'bottom']}>
  <ScrollView contentContainerStyle={styles.content}>...</ScrollView>
</SafeAreaView>
```

The `edges` choice matters. A native stack header already handles top spacing, so adding top safe-
area padding again can create a visible gap.

Keyboard handling follows the same idea. The input needs to remain visible while the keyboard is
open:

```js
<KeyboardAvoidingView
  style={{ flex: 1 }}
  behavior={Platform.OS === 'ios' ? 'padding' : undefined}
  keyboardVerticalOffset={Platform.OS === 'ios' ? 88 : 0}>
  <ScrollView keyboardShouldPersistTaps="handled">...</ScrollView>
</KeyboardAvoidingView>
```

On iOS, `padding` is commonly needed. On Android, this project already uses
`android:windowSoftInputMode="adjustResize"`, so adding the same adjustment again can shift content
twice. `keyboardShouldPersistTaps="handled"` lets a tap on Save work while the keyboard is open.

Resizable iPhone windows and foldables make fixed-width assumptions fragile. Use flexible rows,
wrapping where appropriate, scrollable content, and measurements from safe areas rather than
hard-coded device dimensions.

## 4. Make theme, forms, and persistence predictable

Theme belongs in Context. A `ThemeContext` can start from `useColorScheme()`, then load a saved
user preference from AsyncStorage:

```js
const THEME_KEY = '@personalprofile/theme';
const saved = await AsyncStorage.getItem(THEME_KEY);
if (saved === 'dark' || saved === 'light') setMode(saved);
```

The context exposes the current mode, colors, and a toggle. Navigation also needs the matching
React Navigation theme so headers, tab bars, and screen backgrounds stay consistent.

The edit form should be controlled. Keep field values in state, validate on blur and on Save, and
show inline errors near the field:

```js
if (name.length < 2 || name.length > 50) errors.name = 'Name must be 2-50 characters.';
const emailOk = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email) && email.length <= 254;
const phoneOk = /^\+?\d{7,15}$/.test(phone.replace(/[\s\-().]/g, ''));
```

These rules are intentionally practical. They reject obviously bad input and give clear feedback
without claiming full RFC email validation or every international phone format. Trim values before
saving so persisted data is clean.

Persist profile data in AsyncStorage with an explicit key:

```js
export const PROFILE_KEY = '@personalprofile/profile';
await AsyncStorage.setItem(PROFILE_KEY, JSON.stringify(profile));
```

Load with a safe fallback:

```js
const raw = await AsyncStorage.getItem(PROFILE_KEY);
return raw ? JSON.parse(raw) : emptyProfile;
```

`ProfileScreen` should reload when it regains focus so returning from Edit Profile shows the saved
values. A restart test confirms that the data is really persisted, not just held in React state.

For app version display, read the configured version (for example with `expo-constants`) rather than
hard-coding a string that can drift from the app config.

## 5. Verify with an accessibility checklist

An accessibility checklist checks whether the UI exposes meaning through semantics, not only through
appearance. A sighted user may understand an icon, color, or layout by context; assistive technology
needs explicit labels, roles, state, and readable structure.

The minimum checklist for this stage covers:

- accessible name and role for every interactive control;
- labels/hints for icon-only controls;
- tap targets around 44x44 iOS / 48x48 Android, or `hitSlop`;
- visible form labels, correct keyboard/autocomplete, and announced errors;
- exposed switch/toggle state;
- headings where they help navigation;
- dynamic type at large sizes without clipping or overlap;
- readable contrast in light and dark mode;
- no color-only meaning;
- a VoiceOver/TalkBack screen-reader pass;
- sensible focus/order and alert behavior;
- image labels, or decorative images hidden from assistive tech.

Examples from this screen set:

```js
<Pressable accessibilityRole="button" accessibilityLabel="Save profile" onPress={onSave}>
  <Text>Save</Text>
</Pressable>

<TextInput accessibilityLabel="Email" keyboardType="email-address" autoComplete="email" />
<Text accessibilityLiveRegion="polite">{error}</Text>
<Switch accessibilityLabel="Dark mode" accessibilityRole="switch" value={isDark} />
```

Write the checklist down and record results. It is reused in M09 and the capstone, so it should be
specific enough to run again.

## 6. Verify the checkpoint

After adding React Navigation native dependencies, rebuild the development client. In this course's
committed-native-folder workflow, keep `ios/` and `android/` committed and use the normal Expo/EAS
development build path for the cohort; if a local rebuild is used, run it from a disposable prebuilt
copy so variant identity and manual native wiring remain controlled.

Start Metro against the development client:

```bash
npx expo start --dev-client
```

Verify the M04 definition of done:

- Save a profile, force-close the app, reopen it, and confirm the data is still present.
- Switch tabs, push Profile → Edit Profile, go back, and confirm Android hardware back / iOS back
  gesture behavior.
- Toggle dark mode and confirm the UI updates; test large text.
- Enter invalid name/email/phone values and confirm Save is blocked with clear errors.
- Run the written accessibility checklist on both platforms.

## 7. Constraints and open items

Keep these constraints in view:

- React Native 0.88, Expo SDK 58, React 19.3.0, Node 24 LTS.
- TypeScript from M01 in strict style; New Architecture always on.
- Xcode 26.4 or newer; Android `compileSdk 37` and `targetSdk 36`.
- `ios/` and `android/` stay committed. Expo-first builds, with EAS Build throughout.
- Install SDK-aligned libraries with `npx expo install`. EAS Update is out of scope.
- React Navigation is the current stable major for the cohort (7.x at the time of this module);
  record exact installed versions.
- `StyleSheet` is the default. NativeWind is optional only if the cohort approves it.
- Theme belongs in Context; server data belongs in TanStack Query in later modules. M04 profile data
  is local persisted state.
- `InteractionManager` is removed and `ImageBackground` is deprecated.

Open items to keep visible rather than silently settling: no trainer sign-off; NativeWind not
approved; TypeScript/lint/Prettier and the storage-service refactor are M05 work; exact
screen-reader evidence capture details; foldable/resizable-iPhone test availability; EAS free-tier
quota limits; and cohort-wide items such as store accounts, real-device pool, Firebase ownership,
end-to-end tool, and exact point versions.

## Comprehension questions

1. Why does a tabs-plus-stack structure fit the Profile, Edit Profile, and Settings flow, and what do the root providers and React Navigation native dependencies make possible?
2. When a form screen has a notch, a software keyboard, and different device shapes, how would you decide which layout tools to use so content stays visible and usable on both iOS and Android?
3. How would you design dark mode and dynamic text support so the app respects system settings but still keeps a predictable user preference?
4. What makes the Edit Profile flow trustworthy as persisted data: which validation rules run, when they run, and how does the saved profile get back onto the screen after editing or restarting?
5. What does an accessibility checklist tell you that a quick visual check does not, and how would you use it to evaluate the three M04 screens?

## Understanding Checklist

- [ ] I can explain why M04 uses tabs for top-level destinations and a native stack for the edit flow, including the role of `GestureHandlerRootView`, `SafeAreaProvider`, and React Navigation native dependencies.
- [ ] I can describe how safe areas, keyboard avoidance, scroll behavior, and flexible layout keep a form usable across iOS, Android, and changing device shapes.
- [ ] I can explain how theme state, system appearance, and dynamic text settings should work together without hard-coding device-specific assumptions.
- [ ] I can walk through the Edit Profile validation, save, reload, and restart path and explain why it prevents bad or temporary-only data.
- [ ] I can use the M04 accessibility checklist to judge labels, roles, state, keyboard/form behavior, dynamic type, contrast, and screen-reader behavior on all three screens.
