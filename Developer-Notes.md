# Developer Notes — Claude's Audio Universe

> Synced from DeveloperNotes.swift — this page mirrors the in-project developer notes.

---

## Claude's Audio Universe — Developer Notes

- **Version:** 1.0 (in development)
- **Developer:** Michael Lee Fluharty
- **Engineered with:** Claude by Anthropic
- **License:** GPL v3
- **Created:** 2026-04-23

---

## Current Status (APR 25 2026)

Pre-release scaffold. Wireframe wired with TabView shell + 5 placeholder tabs + (i)→About flow + Send Feedback / Wiki / Privacy / Portfolio links.

Not yet built:
- Real Stream / Record / Identify / Transcribe implementations
- Under the Hood feature view (currently placeholder)
- Info.plist usage descriptions
- fluharty.me/audiouniverse-privacy page
- App Services portal enablement (ShazamKit, possibly MusicKit)
- App Store screenshots + submission

---

## Mission

Claude's Audio Universe is a four-tab audio utility: Apple Music playback, voice recording, song identification, and live speech-to-text. Each tab is a single-session tool — nothing is stored, nothing syncs, nothing has history. Users send output to other apps (Notes, Files, Messages, Mail) via the system share sheet when they want to keep something.

A media player that is also a teaching device. Focus-only audio: when the app loses focus, audio stops.

---

## Architecture

SwiftUI + four Apple audio frameworks. No SwiftData, no CloudKit, no custom networking. Each tab owns exactly one kit.

| File | Purpose |
|------|---------|
| `Claudes_Audio_UniverseApp.swift` | App entry; one WindowGroup hosting ContentView |
| `ContentView.swift` | TabView root with four feature tabs plus Under the Hood |
| `AppShell.swift` | NavigationStack + (i) info-button toolbar wrapper used by every tab |
| `PlaceholderTab.swift` | Shared scaffold body until real implementations replace it |
| `StreamView.swift` | MusicKit. Search, play, and share an Apple Music track |
| `RecordView.swift` | AVFoundation. Record a clip to temp storage, play it back, share the file |
| `IdentifyView.swift` | ShazamKit. Listen for a song, report the match, share song info |
| `TranscribeView.swift` | Speech. Live microphone transcription; share the text |
| `AboutView.swift` | Standard about page: icon, version, credit, Send Feedback, Wiki, Privacy, Portfolio |
| `UnderTheHoodView.swift` | Lists every source file in-app for curious developers |
| `FeedbackView.swift` | Mail composer for Bug Report / Feature Request |
| `DeveloperNotes.swift` | This file. Mirrors to wiki Developer-Notes.md |

---

## Tabs

Four feature tabs plus Under the Hood. Each feature tab is self-contained and session-only — closing the tab or quitting the app discards the in-progress state.

1. **Stream** — pick an Apple Music song, hear it play. Subscribers hear the full track via `ApplicationMusicPlayer`; non-subscribers get the 30-second preview via `AVPlayer` streaming the `previewAssets` URL. Play/pause only, no scrub. Tap a different result → replaces what's playing.
2. **Record** — capture a short clip to temp storage, play it back, share the file. AAC `.m4a` output.
3. **Identify** — tap listen, ShazamKit matches the song. The match auto-adds to the user's "My Shazam Tracks" library (iOS 17+), and tapping the match opens it in Apple Music / iTunes Store via `SHMediaItem.appleMusicURL`.
4. **Transcribe** — tap start, talk, stop, share the resulting text. On-device recognition where supported.
5. **Under the Hood** — browse every source file of this app inside the app, with developer-audience callouts explaining the design choices.

---

## Kits

- **MusicKit** — `ApplicationMusicPlayer`, `MusicCatalogSearchRequest`, `MusicSubscription`
- **AVFoundation** — `AVAudioRecorder`, `AVAudioPlayer`, `AVAudioSession(.playAndRecord)` for Record; `AVPlayer` for non-subscriber Stream previews
- **ShazamKit** — `SHManagedSession` (iOS 15+); `SHLibrary.default.addItems()` (iOS 17+) for auto-save to "My Shazam Tracks"
- **Speech** — `SFSpeechRecognizer`, `SFSpeechAudioBufferRecognitionRequest`

---

## Info.plist Keys

- `NSMicrophoneUsageDescription` — required by Record, Identify, Transcribe
- `NSSpeechRecognitionUsageDescription` — required by Transcribe
- `NSAppleMusicUsageDescription` — required by Stream (MusicKit)

## Entitlements

App sandbox + network client. **No** CloudKit, **no** push, **no** iCloud, **no** Background Modes (the app is a teaching tool — focus loss stops everything).

---

## Share Sheet Output

The app never stores user-generated content. Each output tab handles its output differently:

- **Stream** — no output. Pure listening. User is hearing, not producing.
- **Record** — share sheet with the temp `.m4a` file.
- **Identify** — no share sheet. Two automatic behaviors on a match: (1) the song is added to "My Shazam Tracks" via `SHLibrary.default.addItems()` on iOS 17+; (2) tapping the matched row opens the song in Apple Music / iTunes Store via `SHMediaItem.appleMusicURL`. iOS 15-16 users still get the tap-to-store flow, just not the auto-save.
- **Transcribe** — share sheet with the transcribed text as a plain string.

Share sheet targets are all system-standard (AirDrop, Messages, Mail, Notes, Save to Files, Voice Memos for audio, etc.). The user chooses where the output lives.

---

## Under the Hood (Phase 1 / Phase 2)

The Under the Hood tab is the in-app source-tour for curious developers. Each Swift file in the project carries a doc-comment block (`── Under the Hood ──`) with the design rationale for that file written for an audience that already codes in Xcode.

- **Phase 1 (planned):** UnderTheHoodView surfaces a list of source files; tapping a file shows the file's full source plus its callout block
- **Phase 2 (deferred):** inline Lexicon popup — tap any Swift keyword in the rendered source for a definition pulled from *Claude's X26 Swift6 Bible* Lexicon (Pages render the headword + definition + Swift example + related + sources, omitting the Rosetta Stone section which stays book-exclusive)

---

## Version History

- **v1.0** — Initial release, in development as of 2026-04-25.
