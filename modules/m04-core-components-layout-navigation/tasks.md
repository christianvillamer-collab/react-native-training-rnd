# M04 Tasks — Core Components, Layout and Navigation

Build production screens from core components, set up stack and tab navigation, and handle safe
areas, the keyboard, dark mode and basic accessibility.

> There is no solutions file for this stage. This checklist guides the work; it doesn't contain it.

## Setup

- [x] Read this stage's `brief.md` fully.
- [x] Confirm with your trainer: which React Navigation major this cohort pins (don't assume the
      brief's version is still current — it moves fast).
- [x] Confirm with your trainer: whether this cohort allows NativeWind in place of `StyleSheet` for
      this module (the default is `StyleSheet`; the checkpoint doesn't care which one you pick).
- [x] Research the core components you'll build with: `View`, `Text`, `Image`, `ScrollView`,
      `Pressable`, `TextInput`, `FlatList`.
- [x] Research Flexbox layout, `StyleSheet`, and how to keep a small set of consistent design
      tokens.
- [x] Research safe areas and window changes (resizable iPhone windows on iOS 27, foldables).
- [x] Research keyboard handling approaches on both platforms.
- [x] Research dark mode and dynamic text size support.
- [x] Research React Navigation's stack and tab navigators, typed params, and its native
      dependencies (`react-native-screens`, `react-native-gesture-handler`).
- [x] Research the API changes worth knowing: the Strict TypeScript API default, the removal of
      `InteractionManager`, and `ImageBackground`'s deprecation.

## Build

- [x] Set up stack and/or tab navigation across Profile, Edit Profile and Settings.
- [x] Build the Profile screen.
- [x] Build the Edit Profile screen with form validation for name length, email format and phone
      format.
- [x] Build the Settings screen: dark/light theme toggle, app version line, "clear all data"
      button.
- [x] Persist the profile data in AsyncStorage so it survives an app restart.
- [x] Handle safe areas and the keyboard correctly on both platforms.
- [x] Write a short accessibility checklist (labels, roles, dynamic type, a screen reader pass at
      minimum).
- [x] Run your three screens against the accessibility checklist and fix whatever it flags.

## Verify

- [x] Verify data survives an app restart.
- [x] Verify navigation works correctly on both platforms.
- [x] Verify the accessibility checklist passes and is written down in a form you can reuse in M09
      and the capstone.
- [x] Do a final self-review against every checkbox in `brief.md`'s Definition of done.

## Write-up

- [x] Write "What I built" in `write-up-template.md`.
- [x] Write "Why it's built this way (key decisions)": how you structured navigation and why, how
      you validated the edit form and why you trust the rules, and what's on your accessibility
      checklist and why those items specifically.
- [x] Write "How to build it (teach it to the next trainee)": a guide to building an accessible,
      navigable screen flow from core components, using one of your three screens as the worked
      example.
- [x] Write "Concepts worth explaining": pick 1-2 ideas (Flexbox layout, safe areas across device
      shapes, or what the Strict TypeScript API changes in how you write components) and explain
      each in your own words.
- [x] Write "What tripped me up": keyboard handling, safe-area edge cases, dark mode surprises,
      accessibility pass surprises.
- [x] Write "Checkpoint evidence": data surviving a restart, navigation working on both platforms,
      and the accessibility checklist passing.
- [x] Write "What I'd do differently."
- [ ] Author `module_04.md` (teaching material for the content library), once write-up-template.md
      is filled in and your build passes VALIDATE: draw the lesson from write-up-template.md's
      "How to build it," "Concepts worth explaining," and "Why it's built this way" sections (not
      its "What tripped me up" / "What I'd do differently" narrative). Close the file with exactly
      5 open-ended comprehension questions — one per distinct concept (reuse concepts if fewer than
      5 distinct ones exist — never pad with an unrelated question to hit the count), never yes/no,
      never containing the answer — and an Understanding Checklist with one self-assessable item
      per question.
