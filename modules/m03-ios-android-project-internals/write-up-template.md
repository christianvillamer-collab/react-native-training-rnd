# M03 Write-Up — iOS and Android Project Basics

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

`PersonalProfileApp` now has three EAS build profiles that produce three installable identities from
one dynamic config:

| Profile | Name | iOS bundle ID | Android application ID | Scheme | Icon |
| --- | --- | --- | --- | --- | --- |
| `development` | `PersonalProfile Dev` | `org.name.PersonalProfileApp.dev` | `com.personalprofileapp.dev` | `personalprofile-dev` | green `D` |
| `preview` | `PersonalProfile Staging` | `org.name.PersonalProfileApp.staging` | `com.personalprofileapp.staging` | `personalprofile-staging` | blue `S` |
| `production` | `PersonalProfile` | `org.name.PersonalProfileApp` | `com.personalprofileapp` | `personalprofile` | dark `P` |

Identity lives in `app.config.js`, which reads `APP_VARIANT`; `eas.json` supplies that variable per
profile and controls how each binary is built. Three 1024×1024 PNG icons were generated locally with
Pillow (`assets/icon-dev.png`, `assets/icon-staging.png`, `assets/icon-prod.png`) so each variant is
visually distinct.

Each profile exercises the same five per-variant identity fields — `name`, `icon`, `scheme`,
`ios.bundleIdentifier` and `android.package` — plus the shared `version: "1.0.0"`. The splash screen
was **not** customised in this run: `app.config.js` has no splash configuration and
`expo-splash-screen` is not installed, so all three variants used Expo's default splash. That is
recorded as an open item rather than presented as done; adding it means installing
`expo-splash-screen` and rebuilding each variant.

All three Android APKs are installed side by side on one emulator
(`Medium_Phone_API_37.0`): `com.personalprofileapp.dev`, `com.personalprofileapp.staging` and
`com.personalprofileapp`. The launcher shows `PersonalProfile Dev` (green D),
`PersonalProfile Staging` (blue S) and `PersonalProfile` (dark P). A screenshot was captured as
checkpoint evidence (kept outside the repo, not committed).

The `development` profile was also built for the iOS Simulator and installed on an iPhone 18 Pro
simulator (iOS 27.2); `xcrun simctl get_app_container booted org.name.PersonalProfileApp.dev app`
returned the installed bundle path, confirming the Dev bundle ID.

The important discovery: because `ios/` and `android/` are committed, EAS Build **ignores** the
bundle ID and application ID in `app.config.js` and uses the native values instead. To get three
simultaneous identities, each variant was built from a disposable copy of the project whose native
folders were regenerated with `APP_VARIANT=… npx expo prebuild --clean`, then the M02 font links were
restored in that copy. The working app and its committed native folders were never modified by the
copy workflow.

EAS login on the free tier was confirmed in M02; account details are deliberately not recorded here
or in the teaching material.

## Why it's built this way (key decisions)

- **One dynamic config, three identities.** `app.config.js` defines
  `IS_DEV`/`IS_STAGING` booleans from `process.env.APP_VARIANT` and five small helpers
  (`getName`, `getBundleId`, `getAndroidPackage`, `getScheme`, `getIcon`). Every identity field then
  calls the matching helper. Production is the fallback branch when `APP_VARIANT` is unset, which
  matches the `production` profile's `env.APP_VARIANT: "production"`.
- **`app.config.js` versus `eas.json`.** Identity (name, icon, scheme, bundle ID, application ID)
  belongs in `app.config.js`. Build mechanics belong in `eas.json`: `distribution`, `developmentClient`,
  `android.buildType`, `ios.simulator`, and the `env.APP_VARIANT` that selects which identity branch
  the config evaluates. Keeping the split this way means one config file produces all three
  identities and the profiles only decide how each one is built.
- **The EAS project ID was added by hand.** `eas config` created the remote project but could not
  write into a dynamic config file, so `extra.eas.projectId` was added manually in `app.config.js`.
  The project is owned by the team account and is the one used for every build below. A duplicate
  project was created during the account prompt sequence under a personal account; it is unused and
  recorded as an open item, not deleted.
- **The committed-native-folder precedence rule — the big decision.** EAS printed this on every
  build:

  > `Specified value for "android.package" in app.config.js is ignored because an android directory`
  > `was detected in the project. EAS Build will use the value found in the native code.`

  The same warning appears for `ios.bundleIdentifier`. Expo's app-variants guide confirms the fix
  for projects that want app config to win is Continuous Native Generation (gitignore the native
  folders) or hand-written Gradle flavors/Xcode schemes. This course keeps `ios/` and `android/`
  committed and reserves flavors/schemes for capstone depth, so neither option applies. The chosen
  compromise is a disposable copy per variant: regenerate the native folders with the right
  `APP_VARIANT`, let EAS build from that copy, and leave the working app untouched.
- **Why not run `expo prebuild --clean` in the working app.** It deletes and regenerates `ios/` and
  `android/`, which would wipe M02's manual `fonts.gradle` line and `UIAppFonts` entry, and it leaves
  the repo holding whichever variant was generated last. A single working tree can only hold one
  native identity, so it cannot produce three side-by-side installs.
- **Production was made installable for this checkpoint.** The `production` profile uses
  `distribution: "internal"` and `android.buildType: "apk"` so the Prod build can be installed on the
  emulator for the side-by-side proof. A store-oriented production build (AAB, store signing) is a
  later decision and is flagged as an open item.
- **Version number versus build number.** `version` in `app.config.js` is the user-facing version
  (`1.0.0`) and lands in Android `versionName` and iOS `CFBundleShortVersionString`. The build number
  is the monotonic counter used for uploads and is stored separately: Android `versionCode` and iOS
  `CFBundleVersion`, both `1` on the first builds. `eas.json` sets `"appVersionSource": "remote"`, so
  EAS owns that counter; the first build of each platform logged that it initialised the counter to
  `1`.
- **Android SDK levels at a glance.** The course pins `compileSdk 37` / `targetSdk 36`, with
  `minSdk 24` inherited from the RN 0.88 / Expo defaults. `minSdk` is the oldest Android version that
  can install the app; `compileSdk` is the API level the code compiles against; `targetSdk` is the
  behaviour contract the app opts into. Google Play raises its required `targetSdk` every year, which
  is why `targetSdk` has to move even when the app's own features do not change. Confirm the
  installed values with
  `adb shell dumpsys package com.personalprofileapp | grep -iE "minSdk|targetSdk"`.
- **Where identity actually lives in the native folders.**
  - Android: `android/app/build.gradle` → `applicationId`, `versionCode`, `versionName`;
    `android/app/src/main/res/values/strings.xml` → `app_name`.
  - iOS: `ios/<AppName>/Info.plist` → `CFBundleDisplayName`, and `CFBundleIdentifier` points at
    `$(PRODUCT_BUNDLE_IDENTIFIER)`. The real bundle ID is in
    `ios/<AppName>.xcodeproj/project.pbxproj` as `PRODUCT_BUNDLE_IDENTIFIER`. The version lives in
    `Info.plist` as `CFBundleShortVersionString` (`1.0.0`) and `CFBundleVersion` (`1`), with
    `MARKETING_VERSION` (`1.0`) and `CURRENT_PROJECT_VERSION` (`1`) in `project.pbxproj`.
  - The generated `Info.plist` also carries the URL schemes (`personalprofile`,
    `org.name.PersonalProfileApp`, and the dev-client scheme `exp+personalprofileapp`), which is why
    each variant needs its own `scheme` value.

## How to build it (teach it to the next trainee)

Worked example: Dev/Staging/Prod as EAS build profiles that install side by side.

1. **Prerequisites.** Finish M02 first (the app must already have its native folders committed and
   the Ionicons font linked). Sign in to EAS on the free tier and install the development client:

   ```bash
   eas login
   npx expo install expo-dev-client
   ```

   Without `expo-dev-client`, the `development` build warns that it is not a real dev client.

2. **Create the three icons.** From the project root:

   ```bash
   python3 - <<'PY'
   from pathlib import Path
   from PIL import Image, ImageDraw, ImageFont

   font = ImageFont.truetype('/System/Library/Fonts/Supplemental/Arial Bold.ttf', 520)
   variants = [
       ('icon-dev.png', '#2e7d32', 'D'),
       ('icon-staging.png', '#1565c0', 'S'),
       ('icon-prod.png', '#212121', 'P'),
   ]
   out = Path('assets')
   out.mkdir(exist_ok=True)
   for filename, color, label in variants:
       img = Image.new('RGB', (1024, 1024), color)
       draw = ImageDraw.Draw(img)
       box = draw.textbbox((0, 0), label, font=font)
       w, h = box[2] - box[0], box[3] - box[1]
       draw.text(((1024 - w) / 2 - box[0], (1024 - h) / 2 - box[1]),
                 label, fill='white', font=font)
       img.save(out / filename)
       print(out / filename)
   PY
   ```

3. **Write the dynamic config.** Replace `app.json` with `app.config.js`:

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
       ios: {
         bundleIdentifier: getBundleId(),
       },
       android: {
         package: getAndroidPackage(),
       },
     },
   };
   ```

   EAS CLI cannot write the project ID into a dynamic config, so `extra.eas.projectId` is set by
   hand after the first `eas config` run.

   **About `scheme`.** A custom URL scheme is the prefix the OS uses to route a link back into the
   app (for example `personalprofile-dev://profile`). Each variant needs its own scheme so a deep
   link opens the intended build instead of whichever copy the OS picks; `prebuild` writes it into
   the iOS `Info.plist` URL types and the Android intent filters. The same files also carry the
   bundle ID as a scheme and the dev-client scheme (`exp+personalprofileapp`). Without a scheme,
   `Linking` and OAuth redirects have no way back into the app.

4. **Write `eas.json`.** Map the profiles to Dev/Staging/Prod:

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

   `profiles` only decide *how* the binary is built. The identity switch is the `env.APP_VARIANT`
   value, which `app.config.js` reads locally and on the build server.

   **Optional: set the splash screen.** This run used Expo's default splash. To add one, install the
   splash package and register its config plugin inside the `expo` object in `app.config.js` (SDK 58
   uses the plugin rather than the legacy top-level `splash` key):

   ```bash
   npx expo install expo-splash-screen
   ```

   ```js
   plugins: [
     [
       'expo-splash-screen',
       {
         image: './assets/splash-icon.png',
         resizeMode: 'contain',
         backgroundColor: '#212121',
       },
     ],
   ],
   ```

   Add a square PNG at `assets/splash-icon.png` and rebuild each variant. The splash is part of app
   identity, so it needs the same per-variant treatment; it was **not** exercised in this run and is
   recorded as an open item.

5. **Verify each variant resolves before building.** From the project root:

   ```bash
   APP_VARIANT=development npx expo config --type public
   APP_VARIANT=staging      npx expo config --type public
   npx expo config --type public
   ```

   Each output should show the matching `name`, `icon`, `scheme`, `ios.bundleIdentifier` and
   `android.package`. If the iOS bundle ID or Android package is wrong here, fix the config before
   spending a build.

6. **Link the project once.**

   ```bash
   eas config --platform android --profile development
   ```

   If the CLI offers to create a project, accept one account and keep it. It will print a project ID;
   put that value into `extra.eas.projectId` in `app.config.js`. Re-run the command and confirm it
   resolves the config instead of creating another project. Avoid repeating the prompt under a
   different account — this run created a duplicate project that had to be flagged.

7. **Build each variant from a disposable copy.** This is the part the brief's "not hand-editing
   native folders" rule forces, because the committed native folders otherwise win over
   `app.config.js`. For each variant:

   ```bash
   # Dev
   rm -rf /tmp/pp-m03-dev
   cp -R "$PWD" /tmp/pp-m03-dev
   cd /tmp/pp-m03-dev
   APP_VARIANT=development npx expo prebuild --clean
   ```

   Verify the generated native identity before building:

   ```bash
   grep -n "applicationId\|versionCode\|versionName" android/app/build.gradle
   grep -n "app_name" android/app/src/main/res/values/strings.xml
   ```

   Expected for Dev: `com.personalprofileapp.dev`, `versionName "1.0.0"`, `PersonalProfile Dev`.
   For Staging use `APP_VARIANT=staging`; for Prod omit `APP_VARIANT` (production is the fallback).

8. **Restore M02's font links in the copy.** `prebuild` regenerates the native project and drops the
   manual font registration. On Android:

   ```bash
   python3 - <<'PY'
   from pathlib import Path
   p = Path('android/app/build.gradle')
   s = p.read_text()
   line = 'apply from: "../../node_modules/react-native-vector-icons/fonts.gradle"'
   if line not in s:
       s = s.replace('apply plugin: "com.facebook.react"\n',
                     'apply plugin: "com.facebook.react"\n' + line + '\n', 1)
       p.write_text(s)
       print('font link added')
   else:
       print('font link already present')
   PY
   ```

   On iOS add `UIAppFonts` back to the generated `Info.plist` (the vector-icons pod already bundles
   the `.ttf` files, so normally only the plist entry is missing):

   ```bash
   python3 - <<'PY'
   from pathlib import Path
   p = Path('ios/<AppName>/Info.plist')  # e.g. PersonalProfileDev/Info.plist
   s = p.read_text()
   if 'UIAppFonts' not in s:
       block = '\t<key>UIAppFonts</key>\n\t<array>\n\t\t<string>Ionicons.ttf</string>\n\t</array>\n'
       s = s.replace('</dict>\n</plist>', block + '</dict>\n</plist>', 1)
       p.write_text(s)
       print('UIAppFonts added')
   else:
       print('UIAppFonts already present')
   PY
   ```

9. **Build from the copy.** The copy's native code already carries the right identity, so the EAS
   warning about ignored `app.config.js` values is harmless:

   ```bash
   eas build --platform android --profile development   # Dev
   eas build --platform android --profile preview       # Staging
   eas build --platform android --profile production    # Prod
   ```

   For an iOS Simulator dev build, use the dev copy and:

   ```bash
   eas build --platform ios --profile development
   ```

   `ios.simulator: true` means no Apple Developer account is needed.

10. **Install and verify side by side.** Accept the CLI's "install on emulator/simulator" prompt, or
    open the build URL and scan the QR code. Then:

    ```bash
    adb shell pm list packages | grep personalprofile
    # com.personalprofileapp.dev
    # com.personalprofileapp.staging
    # com.personalprofileapp
    ```

    On iOS:

    ```bash
    xcrun simctl get_app_container booted org.name.PersonalProfileApp.dev app
    ```

    Confirm the launcher names and icons visually, and keep a screenshot of all three together.

11. **Skim the generated native folders** (already done in each copy):

    ```bash
    grep -n "applicationId\|versionCode\|versionName" android/app/build.gradle
    grep -n "app_name" android/app/src/main/res/values/strings.xml
    grep -rn --include=Info.plist --exclude-dir=Pods \
      "CFBundleIdentifier\|CFBundleShortVersionString\|CFBundleVersion" ios
    grep -rn --include=project.pbxproj --exclude-dir=Pods \
      "PRODUCT_BUNDLE_IDENTIFIER\|MARKETING_VERSION\|CURRENT_PROJECT_VERSION" ios
    ```

    To confirm the SDK levels of the installed build (use the variant's application ID as the
    package name):

    ```bash
    adb shell dumpsys package com.personalprofileapp | grep -iE "minSdk|targetSdk"
    ```

    Delete the disposable copies when finished; they are not part of the repo.

## Concepts worth explaining

**1. What an EAS build profile actually controls**

A build profile is a named block in `eas.json` selected with `eas build --profile <name>`. It decides
*how* the binary is produced: internal versus store distribution, development client or plain build,
Android APK versus AAB, iOS simulator versus device, signing credentials, and the `env` values the
build sees. It does not describe the app's identity; `app.config.js` does that. The bridge between
them is `env.APP_VARIANT`. When the build server evaluates `app.config.js` with
`APP_VARIANT=development`, the same config yields `PersonalProfile Dev`, the `.dev` IDs and the green
icon; with `APP_VARIANT=staging`, it yields the Staging identity. That is why three profiles can be
driven by one config file and one command pattern per variant.

**2. Why the native folders still need to be committed even though EAS builds**

EAS does not invent the native project from nothing. It uploads the project, and Gradle/Xcode compile
the `android/` and `ios/` folders that are present. Those folders contain the real application ID,
bundle ID, icons, fonts, SDK levels and manual native edits — including M02's `fonts.gradle` line and
`UIAppFonts` entry. Keeping them committed makes the build reproducible and preserves work that is not
expressible in `app.config.js`. The trade-off is precedence: when native folders exist, the native
values beat the config values, which is exactly what blocked the first Dev build. The practical rule
is: commit the native folders, but remember that identity changes must either go through Continuous
Native Generation (gitignored native folders) or be regenerated per variant — not assumed to flow
from `app.config.js`.

## What tripped me up

- **The first Dev build was not Dev.** EAS warned that `android.package` in `app.config.js` was
  ignored because `android/` exists, so the APK carried `com.personalprofileapp`. The emulator still
  had the M02 build of that package signed with a different keystore, so installation failed with
  `INSTALL_FAILED_UPDATE_INCOMPATIBLE`. Uninstalling the old app would only have hidden the bigger
  problem: all three profiles would still share one package and could not sit side by side.
- **The fix was not a config tweak.** Because the course keeps native folders committed, the only
  way to get three identities without hand-editing Gradle/Xcode was a disposable copy per variant
  with `APP_VARIANT=… npx expo prebuild --clean`, restoring the font links in the copy. That is an
  assistant-created workflow for this cohort, not something the brief spells out, and it is flagged
  here rather than presented as the intended default.
- **`expo-dev-client` was missing.** The first `development` build warned that it was not a real dev
  client; `npx expo install expo-dev-client` fixed it before the successful builds.
- **Dynamic config blocked automatic project linking.** `eas config` could not write the project ID
  into `app.config.js`, and the retry under a second account created a duplicate EAS project. The
  team-account project is the one used; the personal-account duplicate is an open item.
- **A transient download failure looked like a build failure.** The first Staging build completed,
  but the APK download hit `network timeout`. Re-running the build downloaded and installed it; the
  build itself was fine.
- **iOS version fields disagree.** `Info.plist` has `CFBundleShortVersionString = 1.0.0`, while
  `project.pbxproj` has `MARKETING_VERSION = 1.0`. The effective user-facing value is the plist's
  `1.0.0`, which matches Android's `versionName`, but the two files are not in sync.
- **A misleading log line.** The Prod build printed `Resolved "preview" environment` even though it
  loaded the `production` profile's `APP_VARIANT=production` and used the production keystore. The
  installed package and `app_name` confirmed Prod; the line is cosmetic.
- **Dependency audit noise.** `npx expo install expo-dev-client` reported 4 vulnerabilities (3
  moderate, 1 critical). They were not auto-fixed because `npm audit fix --force` can break the
  pinned SDK 58 / RN 0.88 stack; the finding is recorded for the program owner.

## Checkpoint evidence

- **Three profiles build successfully.**
  - Dev Android: build `a2f88ccd-475d-427c-90da-9c55b998f4d1`.
  - Dev iOS Simulator: build `e630b8c7-4ff8-4488-b81f-05882b6eeffa`; installed on iPhone 18 Pro
    (iOS 27.2).
  - Staging Android: build `f25dece6-9192-403d-818f-9f5cf1d51732` (built; artifact download timed
    out) and `09420b88-1236-426d-ba37-0a87a6d15bf2` (installed).
  - Prod Android: build `eaf40e0a-c6ba-4bef-a83f-e8c694b31523`.
- **Three Android installs side by side.** `adb shell pm list packages | grep personalprofile`
  returned:
  ```
  package:com.personalprofileapp.staging
  package:com.personalprofileapp
  package:com.personalprofileapp.dev
  ```
  Launcher showed `PersonalProfile Dev` (green D), `PersonalProfile Staging` (blue S) and
  `PersonalProfile` (dark P). Screenshot captured as proof (kept outside the repo).
- **iOS install verified.** `xcrun simctl get_app_container booted org.name.PersonalProfileApp.dev app`
  returned an installed app-container path on the booted simulator.
- **Native-folder locations.** Android identity is in `android/app/build.gradle`
  (`applicationId 'com.personalprofileapp'`, `versionCode 1`, `versionName "1.0.0"`) and
  `android/app/src/main/res/values/strings.xml` (`app_name` = `PersonalProfile`). iOS identity is in
  `ios/PersonalProfile/Info.plist` (`CFBundleDisplayName`, `CFBundleIdentifier` →
  `$(PRODUCT_BUNDLE_IDENTIFIER)`, `CFBundleShortVersionString = 1.0.0`, `CFBundleVersion = 1`) and
  `ios/PersonalProfile.xcodeproj/project.pbxproj` (`PRODUCT_BUNDLE_IDENTIFIER =
  org.name.PersonalProfileApp`, `MARKETING_VERSION = 1.0`, `CURRENT_PROJECT_VERSION = 1`).
- **Brief scope coverage.** Where each `brief.md` / `tasks.md` item is answered:

  | Item | Covered in |
  | --- | --- |
  | Name, icon, bundle ID / application ID | “What I built” table |
  | Version number vs build number | “Why it's built this way” |
  | Splash screen | “What I built” + the optional splash step; **not exercised**, open item |
  | Custom URL schemes | “How to build it” (`About scheme`) |
  | `minSdk` / `compileSdk` / `targetSdk` | “Why it's built this way” + the `dumpsys` command |
  | Three profiles build and install side by side | This section |
  | Native-folder locations | This section |

- **Open items.** The personal-account duplicate EAS project is unused and needs a decision; the
  `production` profile is internal/APK for this proof rather than store-oriented; the splash screen
  was left at Expo's default; iOS device install needs an Apple Developer account and was not
  attempted (Simulator only); the npm audit findings
  await a program-owner decision; and there is no trainer available to sign off the checkpoint.

## What I'd do differently

- Decide the EAS account and project once, before the first `eas config`, so the CLI never offers to
  create a second project. Record the project ID at that point.
- Read the app-variants documentation *before* the first build and note the committed-native-folder
  precedence rule. The `INSTALL_FAILED_UPDATE_INCOMPATIBLE` failure was predictable from that one
  section and cost a full build cycle.
- Prefer a single documented variant workflow from the start (CNG or a disposable-copy script)
  rather than discovering it in the middle of the checkpoint, so the write-up can present it as the
  plan instead of a workaround.
- Capture build IDs, package lists and the side-by-side screenshot as each variant finishes, instead
  of reconstructing them from terminal history afterwards.
- Separate “does it build?” from “is it the right identity?” in the checklist. The first build proved
  the former and quietly failed the latter.
- Treat dependency-audit findings as their own decision log, not as noise from an unrelated install
  command.
