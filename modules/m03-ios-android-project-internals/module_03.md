# M03 — iOS and Android Project Basics

This module gives `PersonalProfileApp` three installable environments — Dev, Staging and Prod —
without hand-editing Xcode schemes or Gradle product flavors. The identity for each environment is
defined in `app.config.js`, selected by an `APP_VARIANT` value in `eas.json`, and applied to the
native projects through Expo's generation workflow.

The checkpoint is practical: three EAS build profiles build successfully, all three installs sit on
one device or simulator with distinct names and icons, and you can point to where the bundle ID and
version number live in the generated native folders.

## 1. Model app identity as config, not manual native edits

App identity is the set of fields the OS and app stores use to distinguish one install from another:
app name, icon, bundle ID / application ID, custom URL scheme, and version fields. In this stage,
those fields live in `app.config.js`, not in Xcode or Android Studio.

A small dynamic config reads `process.env.APP_VARIANT` and returns the right identity:

```js
const IS_DEV = process.env.APP_VARIANT === 'development';
const IS_STAGING = process.env.APP_VARIANT === 'staging';

function getName() {
  if (IS_DEV) return 'PersonalProfile Dev';
  if (IS_STAGING) return 'PersonalProfile Staging';
  return 'PersonalProfile';
}

function getBundleId() {
  if (IS_DEV) return 'org.name.PersonalProfileApp.dev';
  if (IS_STAGING) return 'org.name.PersonalProfileApp.staging';
  return 'org.name.PersonalProfileApp';
}

function getAndroidPackage() {
  if (IS_DEV) return 'com.personalprofileapp.dev';
  if (IS_STAGING) return 'com.personalprofileapp.staging';
  return 'com.personalprofileapp';
}

function getScheme() {
  if (IS_DEV) return 'personalprofile-dev';
  if (IS_STAGING) return 'personalprofile-staging';
  return 'personalprofile';
}

function getIcon() {
  if (IS_DEV) return './assets/icon-dev.png';
  if (IS_STAGING) return './assets/icon-staging.png';
  return './assets/icon-prod.png';
}

export default {
  expo: {
    name: getName(),
    slug: 'PersonalProfileApp',
    version: '1.0.0',
    icon: getIcon(),
    scheme: getScheme(),
    extra: {
      eas: {
        projectId: '<your-eas-project-id>',
      },
    },
    ios: { bundleIdentifier: getBundleId() },
    android: { package: getAndroidPackage() },
  },
};
```

The split matters. `app.config.js` owns identity: name, icon, scheme, bundle ID, application ID and
version. `eas.json` owns build mechanics: distribution, development-client mode, Android build type,
iOS simulator/device target, and the `env` value that selects which identity branch the config
evaluates. Keeping that split clear makes it obvious where to change “what the app is” versus “how
this binary is built”.

Because the config is dynamic, the EAS CLI cannot always write project metadata into it
automatically. After `eas config` creates or resolves the project, add the returned project ID to
`extra.eas.projectId` by hand.

## 2. What an EAS build profile controls

An EAS build profile is a named block in `eas.json` selected with `eas build --profile <name>`. It
controls how a binary is produced, not the app's identity.

```json
{
  "cli": {
    "version": ">= 18.0.0",
    "appVersionSource": "remote"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "env": { "APP_VARIANT": "development" },
      "ios": { "simulator": true },
      "android": { "buildType": "apk" }
    },
    "preview": {
      "distribution": "internal",
      "env": { "APP_VARIANT": "staging" },
      "android": { "buildType": "apk" }
    },
    "production": {
      "distribution": "internal",
      "env": { "APP_VARIANT": "production" },
      "android": { "buildType": "apk" }
    }
  }
}
```

The `env.APP_VARIANT` value is the bridge. When a profile runs with `APP_VARIANT=development`,
`app.config.js` evaluates the Dev branch and produces the Dev name, IDs, icon and scheme. The same
config file can therefore drive three environments, while each profile decides distribution,
development-client behaviour, platform build type, and environment variables.

For a checkpoint where the goal is to install all three builds, `distribution: "internal"` and
Android `buildType: "apk"` make the outputs easy to install. A store-oriented production profile may
use different distribution and build settings later; that is a release decision, not a reason to
change the identity model.

## 3. Apply config to committed native folders

This course keeps `ios/` and `android/` committed. That makes native changes visible and
reproducible, but it also creates an important precedence rule: when native folders are present, EAS
Build uses the values found in native code for fields such as Android `package` and iOS
`bundleIdentifier`.

The warning is expected:

```text
Specified value for "android.package" in app.config.js is ignored because an android directory
was detected in the project. EAS Build will use the value found in the native code.
```

The config is still the source of truth, but it has to be applied to native files before the build.
`npx expo prebuild` is Expo's generation step: it reads app config and writes native project files.
Running `APP_VARIANT=staging npx expo prebuild --clean` in the working repo is risky because it
regenerates committed `ios/` and `android/`, can wipe manual native wiring such as font registration,
and leaves the repo holding only one variant's native identity.

A safe cohort workflow for committed native folders is to build each variant from a disposable copy:

```bash
cp -R <project-root> /tmp/pp-m03-staging
cd /tmp/pp-m03-staging
APP_VARIANT=staging npx expo prebuild --clean
```

Before building, verify the generated identity:

```bash
grep -n "applicationId\|versionCode\|versionName" android/app/build.gradle
grep -n "app_name" android/app/src/main/res/values/strings.xml
```

Because `prebuild --clean` regenerates native projects, restore any manual native wiring that the
course depends on. For this app, that means re-adding the Android vector-icons font script and the
iOS `UIAppFonts` entry in the disposable copy before building.

The alternative is Continuous Native Generation, where `ios/` and `android/` are gitignored and EAS
regenerates them from config during the build. CNG fits the “config wins directly” mental model, but
it is a different workflow from this course's committed-native-folder rule. Hand-editing Xcode
schemes or Gradle flavors is also possible in native-heavy projects, but it is outside M03's scope.

## 4. Find identity and version in the native projects

A light skim of the generated native folders answers a useful question: where does config end up?

On Android, check two files:

```bash
grep -n "applicationId\|versionCode\|versionName" android/app/build.gradle
grep -n "app_name" android/app/src/main/res/values/strings.xml
```

- `android/app/build.gradle` contains `applicationId`, `versionCode` and `versionName`.
- `android/app/src/main/res/values/strings.xml` contains `app_name`, which is the launcher name.

On iOS, check `Info.plist` and the Xcode project:

```bash
grep -rn --include=Info.plist --exclude-dir=Pods \
  "CFBundleDisplayName\|CFBundleIdentifier\|CFBundleShortVersionString\|CFBundleVersion" ios
grep -rn --include=project.pbxproj --exclude-dir=Pods \
  "PRODUCT_BUNDLE_IDENTIFIER\|MARKETING_VERSION\|CURRENT_PROJECT_VERSION" ios
```

- `Info.plist` holds `CFBundleDisplayName`, `CFBundleShortVersionString` and `CFBundleVersion`.
- `CFBundleIdentifier` in `Info.plist` often points to `$(PRODUCT_BUNDLE_IDENTIFIER)`, so the actual
  bundle ID is resolved from `project.pbxproj`.
- `project.pbxproj` holds `PRODUCT_BUNDLE_IDENTIFIER`, `MARKETING_VERSION` and
  `CURRENT_PROJECT_VERSION`.

The version/build-number split is worth keeping precise. The version number is user-facing:
`version` in app config becomes Android `versionName` and iOS `CFBundleShortVersionString`. The
build number is a monotonic upload/install counter: Android `versionCode` and iOS `CFBundleVersion`.
In `eas.json`, `"appVersionSource": "remote"` lets EAS manage the remote build-number counter.

## 5. Identity details at a glance

Custom URL schemes are part of identity. A scheme is the prefix the OS uses to route a deep link
back into an app, such as `personalprofile-dev://profile`. Each variant needs its own scheme so an
OS link targets the intended install rather than colliding with another variant. The generated iOS
`Info.plist` also carries the bundle ID as a URL scheme and, for dev-client builds, an
`exp+...` scheme.

The splash screen is also identity surface. In this stage it can remain at the Expo default; adding
a custom splash means installing `expo-splash-screen`, configuring its plugin in `app.config.js`,
and rebuilding the affected variants. Treat it as part of the same per-environment identity review.

Android SDK levels are worth a quick read, not a deep dive. `minSdk` is the oldest Android version
that can install the app, `compileSdk` is the API level the code compiles against, and `targetSdk`
declares the Android behaviour contract the app opts into. Store policies raise required `targetSdk`
regularly, so it moves even when app features do not. For this course baseline, keep
`compileSdk 37` / `targetSdk 36` in view and use `minSdk` from the pinned RN/Expo defaults.

## 6. Verify the checkpoint

Before building, confirm the config resolves as expected:

```bash
APP_VARIANT=development npx expo config --type public
APP_VARIANT=staging      npx expo config --type public
npx expo config --type public
```

Build each profile with the intended variant identity applied:

```bash
eas build --platform android --profile development
eas build --platform android --profile preview
eas build --platform android --profile production
```

For iOS Simulator builds, use the iOS build command for the profile that has
`ios.simulator: true`.

After installing, verify the apps coexist:

```bash
adb shell pm list packages | grep personalprofile
xcrun simctl listapps booted | grep -B1 -A8 "org.name.PersonalProfileApp"
```

A passing checkpoint shows three distinct Android packages and/or three distinct iOS bundle IDs,
with matching names and icons. The native-folder skim should let you point to the exact files that
hold `applicationId`/bundle identifier and version/build-number fields.

## 7. Constraints and open items

Keep these constraints in view:

- React Native 0.88, Expo SDK 58, React 19.3.0, Node 24 LTS.
- TypeScript from M01 in strict style; New Architecture always on.
- Xcode 26.4 or newer; Android `compileSdk 37` and `targetSdk 36`.
- `ios/` and `android/` stay committed. Expo-first builds, with EAS Build throughout.
- Install SDK-aligned libraries with `npx expo install`. EAS Update is out of scope.
- M03 uses EAS build profiles and app config for identity. Hand-editing Xcode schemes or Gradle
  product flavors is out of scope for this stage.

Open items to keep visible rather than silently settling: Apple Developer account and iOS physical-
device install path; whether production remains an internal proof build or becomes store-oriented;
duplicate EAS project ownership/cleanup; splash-screen implementation; npm audit remediation
decision; and cohort-wide items such as store accounts, real-device pool, Firebase ownership/billing
alerts, end-to-end tool, and exact point versions.

## Comprehension questions

1. How would you explain the split between `app.config.js` and `eas.json` when setting up Dev, Staging and Prod, and what role does `APP_VARIANT` play in connecting them?
2. What does an EAS build profile control, and what kinds of app changes should not be solved by editing the build profile alone?
3. When `ios/` and `android/` are committed, how does that affect where EAS gets identity values from, and what workflow would you use to apply a variant-specific config safely?
4. If someone asked you where the app name, bundle/application ID, version number and build number live on Android and iOS, how would you locate them and explain why some values appear in more than one file?
5. Why do custom URL schemes, Android SDK levels, splash configuration and version/build numbers deserve attention when defining environments, even though they are not all changed in the same file?

## Understanding Checklist

- [ ] I can describe which identity fields belong in `app.config.js`, which build settings belong in `eas.json`, and how `APP_VARIANT` selects the active environment.
- [ ] I can explain what an EAS build profile controls and distinguish build mechanics from app identity.
- [ ] I can explain the committed-native-folder precedence rule and describe a safe way to generate variant-specific native projects without hand-editing schemes or flavors.
- [ ] I can locate app name, bundle/application ID, version number and build number in the relevant Android and iOS files, including indirect values such as `$(PRODUCT_BUNDLE_IDENTIFIER)`.
- [ ] I can explain why schemes, Android SDK levels, splash configuration and version/build numbers matter when preparing environment-specific builds.
