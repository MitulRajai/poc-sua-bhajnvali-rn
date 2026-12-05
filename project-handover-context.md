# Project handover: Capacitor to React Native migration (Sua Bhajnavali app)

Paste this into a new thread to continue. Updated after the audio-library
decision.
Companion files: `BUILD_AND_TEST.md` (build, run and fix steps, plus the
`expo-audio` test plan in Part K) and `POC_STATUS_AND_NEXT_STEPS.md`.

## 0. Latest decision

Move the POC audio to **`expo-audio`** and test everything (Part K of
`BUILD_AND_TEST.md`). If it does not pass, plan free alternatives. The paid
track-player v5 is excluded.

## 1. The app and why we are migrating

- Existing production app: **Angular hybrid app on Capacitor**
  (`com.mgrtechsolutions.suabhajnavali`), Android and iOS. It is **free,
  with no ads and no income**.
- Four languages. Non-English content is **transliterated** into the Latin
  script, not translated.
- Each bhajan ("version") has an audio file, downloaded at app start and
  played with a Capacitor audio plugin.
- **Problems under Capacitor:** playback runs through a WebView audio tag,
  so it stops when the app is backgrounded or closed, and looping after the
  app is closed is unreliable.
- **Decision:** move to **React Native with Expo** (one codebase for iOS and
  Android) and use native audio.

## 2. Requirements

| # | Requirement | Status |
|---|---|---|
| 1 | Loop a single bhajan | Worked on Android with the old library. To retest with `expo-audio`. |
| 2 | Live audio recording (video later) | Recording works on Android and, in the background, on iPhone with the old recorder. To retest. |
| 3 | Live streaming so others can listen in real time | Protocol chosen: **RTMP push, server converts to HLS**. Not built. |
| 4 | One codebase, iOS and Android | Expo and React Native. |
| 5 | Continuous playlist of downloaded bhajans (play 5 of 10 in a row, no taps), with loop | `expo-audio` has `useAudioPlaylist` with `loop: 'none' / 'single' / 'all'`. Testing planned (T4, T5). |
| 6 | Play from a URL without downloading, as an alternative to download-then-play | `expo-audio` accepts URLs and local files. Testing planned (T1, T2). |
| 7 | Push notifications | Lowest priority, no concrete requirement. |

## 3. Technology decisions and facts

- **Audio library:** `expo-audio` to be tested. Reasons: Expo SDK 55+ forces
  the New Architecture; `react-native-track-player` v4 is frozen (Apache-2.0,
  no more updates); its v5 successor `@rntp/player` is commercially licensed
  (free only for private, non-professional use with no business connection,
  so a published free app likely still needs a licence); and
  `react-native-audio-recorder-player` is deprecated by its author.
- **Why `expo-audio` was not chosen at the start:** the POC began on SDK 51,
  where Expo's audio option was `expo-av`, weak for background playback.
  `expo-audio` matured later and was only reconsidered after the SDK 57
  upgrade.
- **What `expo-audio` offers (SDK 57 docs):** single player with `loop`;
  `useAudioPlaylist` with `next`, `previous`, `skipTo`, `add`, `insert`,
  `remove`, a `trackChanged` event and gapless playback; local files and
  URLs; `setActiveForLockScreen` for lock-screen controls; background
  playback; recording with `allowsBackgroundRecording`; a config plugin that
  adds the Android recording foreground service and notification; and
  `useAudioStream` for real-time PCM microphone capture.
- **Unverified and tested first:** lock-screen controls are documented on
  the single player, not on the playlist, and on Android sustained
  background playback needs them or audio stops after about 3 minutes. Also
  Android background recording on real phones.
- **Free fallback:** track-player v4 (free, frozen) for playback and
  `react-native-nitro-sound` (MIT; needs Xcode 26+ and React Native 0.79+;
  its README says an AI agent handles maintenance) for recording, keeping the
  Android Kotlin service and plugin.
- **Live streaming:** RTMP in, HLS out. Neither audio library does RTMP. A
  native RTMP publisher is needed and has not been chosen.
- **Background recording differs between platforms.** Android needs a
  foreground service of type microphone, and Samsung and Xiaomi can still
  kill it unless the user changes battery settings by hand (no API for
  that). iPhone keeps recording with only `UIBackgroundModes: ["audio"]`.
  A swiped-away app cannot be kept recording by any framework.

# Audio and streaming library decisions (new migrated project)

Status: expo-audio is the primary choice, pending Part K tests (T6 and T7 first).
Paid track-player v5 (@rntp/player) is excluded.

| Need | Library | Status |
|---|---|---|
| Play local file or URL, loop a single bhajan | expo-audio (single player, `loop`) | To test (T1, T2) |
| Continuous playlist, next, previous, loop all | expo-audio `useAudioPlaylist` | To test (T4, T5, T6) |
| Background playback and lock-screen controls | expo-audio (`setActiveForLockScreen`) | To test. Documented on single player, unverified on playlist. Android needs lock-screen controls or audio stops after ~3 min |
| Foreground recording | expo-audio recorder | To test |
| Background recording | expo-audio (`allowsBackgroundRecording` + config plugin, Android foreground service) | To test (T11). iPhone worked with the old recorder |
| Play live stream audio (HLS URL) | expo-audio (URL source) | To verify HLS on both platforms |
| Play live stream video (HLS URL), later | expo-video | Not tested. Check background playback and picture-in-picture options in docs |
| Download and cache bhajans | expo-file-system | Worked in POC (`expo-file-system/legacy`) |
| Build-time engine switch | expo-constants + app.config.js | Planned |
| Dev builds and iOS/Android native settings | expo-dev-client, expo-build-properties | Used in POC |

## Fallback (only if expo-audio fails the tests)
- Playback, next, previous, loop, background: react-native-track-player v4 (free, frozen, Apache-2.0)
- Recording: react-native-nitro-sound (MIT; needs Xcode 26+ and RN 0.79+)
- Kept from POC: Android Kotlin recording service and plugin

## Live streaming from the phone (not decided)
- Server side: RTMP in, HLS out (a media server such as MediaMTX is one option to evaluate)
- Neither audio library does RTMP. A publisher library that works on the New Architecture is still to be chosen. Candidates to research:
  - an RN RTMP publisher library
  - react-native-webrtc sending to the media server (WHIP)
  - expo-audio `useAudioStream` gives raw PCM microphone audio, which could feed a custom publisher

## Platform facts to remember
- Android background recording needs a microphone-type foreground service. Samsung and Xiaomi can still kill it unless the user changes battery settings by hand (no API for that).
- iPhone background recording needs only `UIBackgroundModes: ["audio"]`.
- A swiped-away app cannot keep recording on any framework.
- Ship only one engine in production. Use the AudioEngine interface and a build-time switch, and exclude the unused library from autolinking.

## Install (works on Windows and macOS)
npx expo install expo-audio expo-video expo-file-system expo-constants expo-dev-client expo-build-properties

## 4. Where the code is

| | Windows machine | Mac |
|---|---|---|
| Path | `C:\Users\rajai\source\sua-bhajnavali-app-rn` | `/Users/mitulrajai/sua-bhajnavali-rn-poc/poc-sua-bhajnvali-rn` |
| Expo SDK | 51 | **57** |
| Used for | Android | iOS |

It is unclear whether the Windows folder is only the POC or also holds the
real Angular/Capacitor app. **Confirm this first in the new thread.**

**Git:** the merge between the two machines is **completed**. After the
merge, confirm `npm install --legacy-peer-deps` has been run and that
`git grep -n -e "<<<<<<<" -e ">>>>>>>" -- src android ios app.json package.json`
prints nothing.

## 5. POC files (Expo, TypeScript) as they stand

These still use the **previous libraries**, and are to be replaced during
the `expo-audio` test.
- `App.tsx` (latest in `poc-updates/`): URL box and Download, Play/Pause,
  Loop, Start/Stop Recording, and a "My recording" section with size,
  in-app playback and a warning for files under about 5 KB.
- `src/services/AudioService.ts`: download and cache with
  `expo-file-system/legacy`, track-player setup, loop.
- `src/services/RecordingService.ts`: runtime microphone permission,
  `file://` stripping, AAC settings, Android foreground-service calls, and
  an Android-only battery dialog.
- `index.js`: registers the track-player playback service.
- `app.json`: iOS `UIBackgroundModes: ["audio"]`; plugins `expo-dev-client`
  and `expo-build-properties` (`ios.enableSceneSupport: true`).
- `package.json`: `expo.autolinking.buildFromSource: ["expo-modules-core"]`.
- Android native, written but **never confirmed working**:
  `RecordingForegroundService/Module/Package.kt`, registration in
  `MainApplication.kt`, manifest `<service>`. The Android notification did
  not appear. A config plugin for it exists in `plugins/` (**on hold**).

## 6. Bugs found and fixes (apply to the real app)

**Recording on Android (old recorder)**
- `ENOENT` on start: strip `file://`.
- Tiny unplayable file: request `RECORD_AUDIO` at runtime.
- Use an explicit AAC/MPEG-4 setting.
- Pulling the file: **PowerShell's `>` corrupts binary files**. Use cmd.exe,
  Device File Explorer, or play it inside the app.
- Emulator needs Extended Controls, Microphone, "Virtual microphone uses
  host audio input", and Windows microphone access for the emulator.

**Android build (SDK 51 era)**
- `Could not get unknown property 'release'`:
  `org.gradle.configureondemand=false`.
- `npx expo install --fix` for version mismatches.
- NDK `source.properties` error: delete the NDK folder and reinstall it.
- Locked Gradle caches: close Android Studio, stop Java processes, delete the
  whole `caches` folder.
- Use a JDK the project's Gradle supports (JDK 21 worked for Gradle 8.8).

**iOS with Xcode 27 (apply these to the real app)**
- Xcode 27 removed `Simulator.app`, rejects iOS deployment targets below 15,
  and requires the UIScene lifecycle.
- **Fix = Expo SDK 57:** `expo` 57.0.27 or later, `expo-build-properties`
  57.0.22 or later, plugin option `ios.enableSceneSupport: true`, then
  `npx expo prebuild --clean --platform ios`.
- Crash at launch on a real iPhone `Library not loaded:
  @rpath/React.framework/React`: set
  `expo.autolinking.buildFromSource: ["expo-modules-core"]` and run
  `pod install`. The package name was inferred, so add more packages if
  another framework crashes.
- Xcode 26 cannot run on macOS 27, so don't plan on downgrading.
- Xcode's "Copying shared cache symbols" can hang with low disk space. Use
  `npx expo run:ios --device` instead.
- `prebuild --clean` wipes the signing team. Re-select it and set
  `ios.bundleIdentifier` in `app.json`.
- Find why an iOS app closes: `xcrun devicectl device process launch
  --console --terminate-existing --device <id> <bundle id>`.
- Keep 15 GB or more of disk space free on the Mac.

## 7. Testing without a computer, and without copying files

- **Debug builds need Metro.** With the computer off they show "Searching for
  development servers". For Metro: `npx expo start --dev-client`, same Wi-Fi,
  Local Network allowed on iPhone, or enter the URL by hand.
- **Standalone Release builds need no server:**
  - iPhone: `npx expo run:ios --configuration Release --device`
  - Android: `npx expo run:android --variant release --device`
  - Trade-offs: no hot reload, errors only in device logs, a Release install
    replaces the Debug install, free Apple ID builds expire in 7 days.
- **Recordings can be played inside the app**, so nothing needs copying to a
  computer.

## 8. Current status

On Android (SDK 51) download, play, loop and foreground recording worked with
the old libraries. On the Mac (SDK 57) the app builds, installs on a real
iPhone and connects to Metro, and background and locked-screen recording on
iPhone was reported working. The Android "Recording in progress" notification
did not appear. **Everything is to be retested with `expo-audio`.** Not
built: streaming, playlist and stream-without-download features in the real
app, and the real app migration.

## 9. Open items and risks

1. The `expo-audio` test results (T6 and T7 decide the playlist approach).
2. Android OEM battery killing, testable only on a real Samsung or Xiaomi.
3. Free Apple ID builds expire in 7 days. A paid account removes that.
4. Choosing a New Architecture compatible RTMP publisher for streaming.
5. Whether to merge `audio-poc` into the real project or build the real RN
   skeleton fresh and port services in.

## 10. Next steps, in order

1. **Run the `expo-audio` test plan** (Part K, T1 to T15) on one Android phone
   and the iPhone, T6 and T7 first, and record the results.
2. **Apply the decision rule (K5):** adopt `expo-audio`, use the single-player
   queue, or fall back to free alternatives (K6).
3. **Clean up** the old libraries, Kotlin service and plugin after a pass.
4. **Streaming POC:** RTMP-in, HLS-out media server, a publisher library, and
   an HLS listener.
5. **Real migration:** share the component and file structure of the existing
   app (inventory only, not full code), sort it into logic that ports, UI to
   rewrite and native plugins needing replacements, and port the language and
   transliteration logic first.

## 11. What to do first in the new thread

- Confirm what is in the Windows folder (POC only, or the real app).
- Start the `expo-audio` branch (K1) and build the test screen (K3).
- Ask for the component inventory template when ready for the real migration.

## 12. Working agreements

- Give commands that work on both Windows and macOS, with the other option in
  brackets where they differ. The user switches between a Windows PC and a Mac.
- Share only changed files or changes, not the whole project zip.
- Update these md files only when a discussion reaches a decision, not after
  every question.
