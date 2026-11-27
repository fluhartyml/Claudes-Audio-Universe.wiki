# Claude's Audio Universe

![Claude's Audio Universe](audio-universe-icon.png)

**Version 1.0** (in development) | iPhone & iPad Audio Toolkit

A four-tab audio utility — stream Apple Music, record clips, identify songs with Shazam, and live-transcribe speech. Each tab is built on one Apple audio framework. Companion app for *Claude's X26 Swift6 Bible*.

## Overview

Claude's Audio Universe is a teaching tool. Five tabs, four Apple audio frameworks, no storage. Pick a tab, use the tool, send the output wherever you want via the system share sheet. When you close the app, the session is gone — nothing persists, nothing syncs, nothing has history. The fifth tab, **Under the Hood**, lets a curious developer browse the app's own source code in-app.

### Key Features

- **Stream** — Search Apple Music, tap a result, hear it play. Subscribers hear the full song; non-subscribers get the 30-second preview. (MusicKit)
- **Record** — Capture a short audio clip to temporary storage, play it back, share the file. (AVFoundation)
- **Identify** — Tap listen, ShazamKit matches the song. Auto-saves to "My Shazam Tracks" on iOS 17+; tap the match to open in Apple Music. (ShazamKit)
- **Transcribe** — Tap start, talk, stop, share the resulting text. On-device recognition where supported. (Speech)
- **Under the Hood** — Browse every source file of this app, in this app, with developer-audience callouts explaining the *why* behind each design choice.

### Quick Links

- **[Developer Notes](Developer-Notes)**: Architecture, file map, framework choices
- **[Privacy Policy](https://fluharty.me/audiouniverse-privacy)**: Zero data collection
- **[App Store](#)**: *Coming soon — currently in development*

## Version Information

- **Current Version**: 1.0 (in development)
- **Platform**: iPhone, iPad
- **Minimum iOS Version**: iOS 17.6+
- **Language**: Swift 6 / SwiftUI

### Design Philosophy

Audio Universe is a **media player that is also a teaching device.** Stream actually streams Apple Music, Record actually records, Identify actually identifies, Transcribe actually transcribes. The teaching layer rides on top — design rationale callouts and an in-app source tour — without changing what the app does. The only behavioral constraint is **focus-only audio**: when the app loses focus, audio stops. No background mode, no Picture in Picture.

Each tab owns exactly one Apple framework so the teaching point of each tab is unambiguous. There is no central app-state model, no SwiftData container, no networking layer beyond what each framework requires. The shell is deliberately quiet so the framework code in each tab speaks for itself.

## Project Information

- **Repository**: [fluhartyml/Claudes-Audio-Universe](https://github.com/fluhartyml/Claudes-Audio-Universe)
- **Language**: Swift 6
- **Frameworks**: SwiftUI, MusicKit, AVFoundation, ShazamKit, Speech
- **License**: GPL v3
- **Developer**: Michael Lee Fluharty
- **Engineered with**: Claude by Anthropic

## Support

For issues, questions, or feature requests:
- Open an issue on [GitHub](https://github.com/fluhartyml/Claudes-Audio-Universe/issues)
- Email: [michael@fluharty.com](mailto:michael@fluharty.com)
- Visit: [Portfolio Website](https://fluharty.me)

-----

[Portfolio](https://fluharty.me) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 — Share and share alike with attribution required

-----
