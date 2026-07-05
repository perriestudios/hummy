# hummy

A DIY, iPod-style personal music player. ESP32-class microcontroller, a screen, physical buttons, and enough smarts to stream, store, and share music without a phone in the loop.

## Overview

hummy is a pocket-sized hardware music player with:
- Wi-Fi streaming from Spotify and YouTube Music
- Local recording and playback from onboard storage
- Bluetooth output to headphones/speakers
- "Party mode" — simultaneous output to multiple Bluetooth receivers
- Physical controls (volume, skip) and a customizable on-device display

This README specs out the intended feature set and flags the open engineering questions that need answers before each feature is locked in.

## Features

### Streaming (Wi-Fi)
- **Spotify** — Connect to Spotify and stream playback, likely via Spotify Connect so hummy shows up as a remote-controllable speaker/device.
- **YouTube Music** — No official streaming API exists (researched 2026-07-04; see below), so this is handled via Bluetooth-receiver mode instead of direct Wi-Fi integration: the phone's YouTube Music app plays normally and casts audio to hummy over Bluetooth, same as any Bluetooth speaker. See [Audio output](#audio-output).

### Local recording
- Record audio to onboard storage (e.g. via a built-in or attachable mic).
- Browse and play back saved recordings from the device menu.

### Audio output
- **Bluetooth source** — Pair and stream to headphones or speakers (A2DP source).
- **Bluetooth sink** — hummy can also act as a receiver, so any phone app (YouTube Music, podcasts, etc.) can cast audio to it like a normal Bluetooth speaker, without needing a device-side API integration.
- **Party/couple mode** — Output simultaneously to two or more Bluetooth sinks (e.g. two pairs of headphones, or headphones + speaker).

### Controls
- Volume up/down
- Skip forward/back
- (Additional buttons TBD — play/pause, menu/select, power)

### Display
- Customizable UI/theme
- Now-playing info, menu navigation, battery/connection status

## Hardware (draft)
- MCU: ESP32 or equivalent
- Screen: TBD (size/type not yet chosen)
- Buttons: volume, skip (±), plus TBD extras
- Storage: TBD (SD card vs. onboard flash) for recordings
- Enclosure: not yet decided (wood / 3D-printed / metal under consideration)

## Open questions / feasibility research

These need investigation before committing to the architecture:

- ~~**YouTube Music streaming**~~ — **Resolved 2026-07-04**: No official public streaming API exists, and the only way to pull actual audio (undocumented/innertube-style extraction) explicitly violates YouTube's [API Services ToS](https://developers.google.com/youtube/terms/api-services-terms-of-service) (risk: account/API termination; legally grey for a public repo). [ytmusicapi](https://github.com/sigma67/ytmusicapi) is metadata-only, not audio. Decision: no direct Wi-Fi integration with YouTube Music — instead, hummy supports Bluetooth-receiver (sink) mode so any phone app can cast to it like a normal Bluetooth speaker. Audio decoding itself is not a blocker — [ESP32-audioI2S](https://github.com/schreibfaul1/ESP32-audioI2S) already decodes AAC/Opus/MP3/FLAC from network streams on a multicore ESP32 with PSRAM.
- **Spotify integration approach**: Spotify Connect (acting as a remote speaker) vs. Web API playback control — different implementation paths and different licensing/quota considerations. Note: common ESP32 implementations use [librespot](https://github.com/librespot-org/librespot), a reverse-engineered (unofficial) Connect client — worth its own feasibility/ToS check before committing, same way YouTube Music was just checked.
- **Dual/multi Bluetooth output**: standard ESP32 A2DP source support is single-sink; simultaneous multi-device output ("party mode") is non-trivial and needs a proof of concept.
- **ESP32 variant**: classic Bluetooth (A2DP) requires an ESP32 variant with Classic BT support (e.g. original ESP32) — newer variants like the S3/C3 are BLE-only and won't work for this.
- **Recording input**: choice of mic (onboard vs. external module) and how it interacts with simultaneous playback.
- **Storage medium**: SD card (removable, cheap, larger capacity) vs. onboard/external flash (simpler, but capacity-limited) for recordings and any local caching.

## Status

Early planning / spec stage. No firmware written yet.

## License

TBD.
