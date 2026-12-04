# M03 Tasks — iOS and Android Project Basics

Get comfortable enough with the native project files to set app identity for three environments —
using EAS Build profiles instead of hand-editing Xcode schemes or Gradle flavors.

> There is no solutions file for this stage. This checklist guides the work; it doesn't contain it.

## Setup

- [x] Read this stage's `brief.md` fully.
- [x] Research app identity basics: bundle ID/application ID, app name, version number vs. build
      number, app icon and splash screen, and how `app.config.js` sets each one.
- [x] Research EAS build profiles (`eas.json`): what `development`, `preview` and `production`
      profiles are for, and how each can carry its own app identity.
- [x] Research custom URL schemes.
- [x] Research Android `minSdk`/`compileSdk`/`targetSdk` at a glance, and why store rules push
      `targetSdk` up every year.

## Build

- [x] Configure `app.config.js` to vary app name, icon, and bundle ID/application ID by
      environment.
- [x] Set up `development`, `preview` and `production` profiles in `eas.json`, mapped to Dev,
      Staging and Prod.
- [x] Run `eas build` for each profile and install all three on one device or simulator.
- [x] Confirm all three identities show up correctly and don't collide.
- [x] Run `npx expo prebuild` once and skim the generated `ios/`/`android/` folders to find where
      the bundle ID and version number actually live.

## Verify

- [x] Verify three EAS build profiles exist and each builds successfully.
- [x] Verify all three installs sit on one device/simulator at once with distinct names and icons.
- [x] Verify you can point to where the bundle ID and version number end up in the native folders.
- [x] Do a final self-review against every checkbox in `brief.md`'s Definition of done.

## Write-up

- [x] Write "What I built" in `write-up-template.md`.
- [x] Write "Why it's built this way (key decisions)": how you structured `app.config.js` to vary
      identity by environment, what you put in `eas.json` versus `app.config.js`, and what you
      found when you skimmed the native folders.
- [x] Write "How to build it (teach it to the next trainee)": a guide to standing up
      Dev/Staging/Prod as EAS build profiles that install side by side, using your own
      `app.config.js`/`eas.json` as the worked example.
- [x] Write "Concepts worth explaining": pick 1-2 ideas (what an EAS build profile actually
      controls, or why native folders still need to be committed even though EAS does the
      building) and explain each in your own words.
- [x] Write "What tripped me up": identity collisions between profiles, confusion about where
      `app.config.js` vs. `eas.json` settings apply.
- [x] Write "Checkpoint evidence": all three builds installed side by side with distinct names and
      icons.
- [x] Write "What I'd do differently."
- [x] Author `module_03.md` (teaching material for the content library), once write-up-template.md
      is filled in and your build passes VALIDATE: draw the lesson from write-up-template.md's
      "How to build it," "Concepts worth explaining," and "Why it's built this way" sections (not
      its "What tripped me up" / "What I'd do differently" narrative). Close the file with exactly
      5 open-ended comprehension questions — one per distinct concept (reuse concepts if fewer than
      5 distinct ones exist — never pad with an unrelated question to hit the count), never yes/no,
      never containing the answer — and an Understanding Checklist with one self-assessable item
      per question.
