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
- **YouTube Music** — Stream audio from YouTube Music over Wi-Fi.

### Local recording
- Record audio to onboard storage (e.g. via a built-in or attachable mic).
- Browse and play back saved recordings from the device menu.

### Audio output
- **Bluetooth** — Pair and stream to headphones or speakers (A2DP source).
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

- **YouTube Music streaming**: no official public streaming API exists for this. Needs research into what's actually feasible/legal (vs. Spotify, which has official Connect/Web APIs).
- **Spotify integration approach**: Spotify Connect (acting as a remote speaker) vs. Web API playback control — different implementation paths and different licensing/quota considerations.
- **Dual/multi Bluetooth output**: standard ESP32 A2DP source support is single-sink; simultaneous multi-device output ("party mode") is non-trivial and needs a proof of concept.
- **ESP32 variant**: classic Bluetooth (A2DP) requires an ESP32 variant with Classic BT support (e.g. original ESP32) — newer variants like the S3/C3 are BLE-only and won't work for this.
- **Recording input**: choice of mic (onboard vs. external module) and how it interacts with simultaneous playback.
- **Storage medium**: SD card (removable, cheap, larger capacity) vs. onboard/external flash (simpler, but capacity-limited) for recordings and any local caching.

## Status

Early planning / spec stage. No firmware written yet.

## License

TBD.
