# hummy

A DIY, iPod-style personal music player. A small single-board Linux computer, a screen, physical buttons, and enough smarts to stream, store, and share music without a phone in the loop.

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
- **Spotify** — Connect to Spotify via [librespot](https://github.com/librespot-org/librespot), an open-source Spotify Connect client, so hummy shows up as a remote-controllable speaker/device. librespot is a reverse-engineered (unofficial) client, not an officially sanctioned SDK — its own ToS feasibility check is still an open question (see below).
- **YouTube Music** — No official streaming API exists (researched 2026-07-04; see below), so this is handled via Bluetooth-receiver mode instead of direct Wi-Fi integration: the phone's YouTube Music app plays normally and casts audio to hummy over Bluetooth, same as any Bluetooth speaker. See [Audio output](#audio-output).

### Local recording
- Record audio to onboard storage (e.g. via a built-in or attachable mic).
- Browse and play back saved recordings from the device menu.

### Audio output
- **Bluetooth source** — Pair and stream to headphones or speakers (A2DP source), via BlueZ (Linux's Bluetooth stack).
- **Bluetooth sink** — hummy can also act as a receiver, so any phone app (YouTube Music, podcasts, etc.) can cast audio to it like a normal Bluetooth speaker, without needing a device-side API integration.
- **Party/couple mode** — Output simultaneously to two or more Bluetooth sinks (e.g. two pairs of headphones, or headphones + speaker). BlueZ only supports one active A2DP sink connection per Bluetooth radio (protocol-level limitation, not fixable in software) — planned approach is one USB Bluetooth adapter per simultaneous output device, mixed via PulseAudio's `module-combine-sink`.

### Controls
- Volume up/down
- Skip forward/back
- (Additional buttons TBD — play/pause, menu/select, power)

### Display
- Customizable UI/theme
- Now-playing info, menu navigation, battery/connection status

## Hardware (draft)
- Board: Raspberry Pi Zero 2 W (quad-core Cortex-A53 @ 1GHz, 512MB RAM) — chosen over a bare ESP32 microcontroller (see [Architecture decision](#architecture-decision-linux-vs-microcontroller) below)
- OS: Raspberry Pi OS Lite to start (fastest to prototype on); Buildroot considered later if boot time/power need tightening
- Screen: TBD (size/type not yet chosen); SPI TFT is well-supported on this board
- Buttons: volume, skip (±), plus TBD extras; standard GPIO, avoiding pins reserved for SPI
- Storage: TBD (SD card vs. onboard flash) for recordings
- Bluetooth: onboard adapter for primary source/sink use; additional USB Bluetooth adapters needed for party mode (one per simultaneous output device)
- Enclosure: not yet decided (wood / 3D-printed / metal under consideration) — needs to fit a Pi Zero 2 W board plus battery, roughly iPod-classic-sized rather than nano-slim if using an 18650 cell

### Power / battery life
Researched 2026-07-04, comparing the Pi Zero 2 W + Linux path against a bare-ESP32 path:

| | Pi Zero 2 W + Linux | ESP32 (for comparison) |
|---|---|---|
| Idle draw | ~150–250 mA @ 5V (~0.75–1.25W) | lower, duty-cycled |
| Active streaming (Wi-Fi/BT + screen) | ~300–400 mA @ 5V (~1.5–2W) | ~150–250 mA @ 3.3V (~0.5–0.8W) |
| Runtime on 1x 18650 (2500mAh) during active use | ~4–5 hours | ~10–13 hours |

Running Linux on an application CPU costs roughly **2–3x battery life** versus a microcontroller, for the same battery volume — this is the real cost of getting official app compatibility (librespot, Bluetooth casting) and an easier party-mode implementation path. Mitigations: larger battery (2x 18650 in parallel roughly doubles runtime), and/or a Buildroot-tuned image later to shave idle draw (active-streaming draw is dominated by CPU+radio, not OS bloat, so gains there are limited).

An 18650 cell is 18mm × 65mm (roughly AA-sized but fatter/longer) — fits an iPod-classic-scale enclosure comfortably, but is likely too large for an iPod-nano-slim form factor. A slim LiPo pouch cell is the alternative if a thinner enclosure matters more than raw capacity/cost.

### Architecture decision: Linux vs. microcontroller
Originally scoped around a bare ESP32 microcontroller running custom firmware. Decided 2026-07-04 to use a Raspberry Pi Zero 2 W running a lightweight Linux instead, because:
- Official Spotify/YouTube Music apps (or their protocols, like librespot for Spotify Connect) run naturally on Linux, avoiding a custom device-side reimplementation.
- Bluetooth "party mode" has a real, well-supported path via USB adapters + PulseAudio on Linux, versus needing a from-scratch multi-connection hack on ESP32's Bluetooth stack.
- Trade-off accepted: notably worse battery life (~2–3x) and slower boot than a microcontroller, in exchange for the above.

A full Android build (even a stripped-down one) was also considered and ruled out — ESP32-class hardware can't run it at all, and even on SBC-class hardware, AOSP builds/BSP porting for a custom screen+buttons setup is a heavier lift than a stripped Linux distro for no added benefit over librespot + BlueZ.

## Open questions / feasibility research

These need investigation before committing to the architecture:

- ~~**YouTube Music streaming**~~ — **Resolved 2026-07-04**: No official public streaming API exists, and the only way to pull actual audio (undocumented/innertube-style extraction) explicitly violates YouTube's [API Services ToS](https://developers.google.com/youtube/terms/api-services-terms-of-service) (risk: account/API termination; legally grey for a public repo). [ytmusicapi](https://github.com/sigma67/ytmusicapi) is metadata-only, not audio. Decision: no direct Wi-Fi integration with YouTube Music — instead, hummy supports Bluetooth-receiver (sink) mode so any phone app can cast to it like a normal Bluetooth speaker.
- **Spotify integration approach — still open**: planning to use [librespot](https://github.com/librespot-org/librespot), a reverse-engineered (unofficial) Spotify Connect client — it has not yet had the same ToS/feasibility check that YouTube Music got. Needs doing before this is locked in.
- ~~**Dual/multi Bluetooth output**~~ — **Narrowed 2026-07-04**: confirmed this is a Bluetooth protocol-level limitation (one A2DP sink per radio), not specific to any one platform. On Linux, the path is one USB Bluetooth adapter per simultaneous output device + PulseAudio `module-combine-sink` to mix the stream — still needs a hands-on proof of concept, but the approach is now clear.
- ~~**ESP32 variant**~~ — moot: superseded by the move to Raspberry Pi Zero 2 W (see [Architecture decision](#architecture-decision-linux-vs-microcontroller)).
- **Recording input**: choice of mic (onboard vs. external module) and how it interacts with simultaneous playback.
- **Storage medium**: SD card (removable, cheap, larger capacity) vs. onboard/external flash (simpler, but capacity-limited) for recordings and any local caching.
- **Enclosure vs. battery choice**: 18650 (higher capacity, larger) vs. slim LiPo pouch cell (lower capacity, thinner) — depends on how slim the enclosure needs to be.

## Status

Early planning / spec stage. Architecture decided (Raspberry Pi Zero 2 W + Linux + librespot + BlueZ). No code written yet.

## License

TBD.
