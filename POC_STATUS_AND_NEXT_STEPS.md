# POC status and next steps

Updated after the audio-library decision.
Status key: ✅ confirmed by you · ❓ written or built but **not tested** · ⛔ not started.

## 1. Decision

Move the POC audio to **`expo-audio`** (playback, playlist, loop, lock
screen, background playback, recording, background recording) and test
everything (Part K of `BUILD_AND_TEST.md`). If it does not pass, plan free
alternatives. The paid `@rntp/player` v5 is excluded.

## 2. Where the code lives

| | Windows machine | Mac |
|---|---|---|
| Path | `C:\Users\rajai\source\sua-bhajnavali-app-rn` | `/Users/mitulrajai/sua-bhajnavali-rn-poc/poc-sua-bhajnvali-rn` |
| Expo SDK | 51 (original POC) | **57** (upgraded for Xcode 27) |
| Used for | Android build and tests | iOS build and tests |

The git merge of the two machines' work is **completed**. Check after
merging: `npm install --legacy-peer-deps` has been run, and
`git grep -n -e "<<<<<<<" -e ">>>>>>>" -- src android ios app.json package.json`
prints nothing.

## 3. Results so far (with the previous libraries)

These results used `react-native-track-player` v4 and
`react-native-audio-recorder-player`. They are being replaced, so treat
them as a baseline, not as the final state.

| Feature | Android (SDK 51) | iPhone (SDK 57) |
|---|---|---|
| App builds, installs, opens | ✅ | ✅ (connects to Metro) |
| Download, play, loop | ✅ | ❓ |
| Foreground recording to a playable file | ✅ | ❓ |
| Background and locked-screen recording | ❓ Android notification did not appear | ✅ reported working |
| Play the recording inside the app (new `App.tsx`) | ❓ | ❓ |
| Standalone Release build, no dev server | ❓ | ❓ |

Known Android issue with the old stack: the "Recording in progress"
notification did not appear. Causes to check are in Part J2. With
`expo-audio` this is covered by test T11.

## 4. Decisions and facts established

- **Why change:** Expo SDK 55+ forces the New Architecture.
  Track-player v4 is frozen. The recorder library is deprecated by its
  author.
- **Licences:** track-player v5 needs a paid licence for production apps
  even if free of ads and income (its terms allow free use only for private,
  non-professional use). `react-native-nitro-sound` is MIT.
- **`expo-audio` (SDK 57 docs):** playlist API with `loop` modes, lock-screen
  controls, background playback and recording, and a recording foreground
  service added by its config plugin. Unverified: lock-screen controls on a
  playlist, Android playback past 3 minutes, Android background recording on
  your phones.
- **Android config plugin** (`plugins/`): written, untested on a real
  prebuild, **on hold** unless the Kotlin service is kept.
- **Free fallback if `expo-audio` fails:** track-player v4 for playback and
  `react-native-nitro-sound` for recording (K6).
- Free Apple ID builds expire after 7 days.
- Android OEM battery killing (Samsung, Xiaomi) can only be judged on a
  real phone of that brand.
- Library list: see handover #3

## 5. Not started

- Streaming: RTMP push, HLS playback, media server.
- Playlist and stream-without-download features in the real app.
- Push notifications (lowest priority).
- Video (deferred).
- Migration of the real Angular/Capacitor app. Blocked until the component
  and file structure is shared.

## 6. Next steps, in order

1. **Run the `expo-audio` test plan** (Part K, tests T1 to T15) on one
   Android phone and the iPhone. Run T6 and T7 first. Record results in
   the K4 table.
2. **Apply the decision rule (K5).** Adopt `expo-audio`, use the
   single-player queue (option B), or fall back (K6).
3. **Clean up** after a pass: remove the old libraries, the Kotlin
   service, the plugin and stale docs.
4. **Streaming POC:** a small RTMP-in, HLS-out media server, a React Native
   publisher that works on the New Architecture (not yet chosen, needs
   research; `expo-audio`'s `useAudioStream` gives raw microphone audio), and
   a listener playing the HLS URL.
5. **Real migration:** share the component and file structure of the
   existing app, sort it into logic that ports, UI to rewrite and native
   plugins that need replacements, and port the language and transliteration
   logic first.
