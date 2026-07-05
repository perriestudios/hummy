# hummy

A DIY, iPod-style personal music player. A small single-board Linux computer, a screen, physical buttons, and enough smarts to stream, store, and share music without a phone in the loop.

## Overview

hummy is a pocket-sized hardware music player with:
- Wi-Fi streaming from Spotify and YouTube Music
- Local recording and playback from onboard storage
- Bluetooth output to headphones/speakers
- "Party mode" — simultaneous output to multiple Bluetooth receivers
- Physical controls (volume, skip) and a customizable on-device display

This README specs out the intended feature set and flags the open engineering questions that need answers before each feature is locked in. See [BOM.md](BOM.md) for the hardware parts list.

## Concept sketch

Concept drawing of the physical device, for the eventual custom CM4 carrier PCB build (see [Architecture decision](#architecture-decision-linux-vs-microcontroller) and [PCB approach](#pcb-approach)). Not a fabrication drawing — button layout, display size, and enclosure material are all still open (see [Open questions](#open-questions--feasibility-research)), and the first prototype plan is an off-the-shelf Pi Zero 2 W, not this CM4 path.

<p>
  <img src="docs/concept-front.svg" alt="Front view concept: screen, menu button, transport controls, volume rocker" width="45%" />
  <img src="docs/concept-back.svg" alt="Back view concept: CM4 carrier PCB, battery cell, mic, antenna, USB-C and audio jack" width="45%" />
</p>

## Features

### Streaming (Wi-Fi)
- **Spotify** — Two paths supported side by side, not one as a fallback for the other:
  - **librespot** ([Spotify Connect](https://github.com/librespot-org/librespot)) — hummy shows up as a remote-controllable speaker/device. Requires **Spotify Premium** (librespot's maintainers deliberately don't support Free accounts — no ads/skip-limit handling). Reverse-engineered/unofficial client; tolerated by Spotify for personal use so far, but not contractually guaranteed (see below).
  - **Bluetooth sink** — works with Spotify Free or Premium, since it never touches Spotify's API: the phone's Spotify app just plays normally and casts audio to hummy over Bluetooth. See [Audio output](#audio-output).
  - Keeping both means: Premium users get the nicer Connect experience (device shows up directly in the Spotify app as a remote); Free users, or anyone if librespot ever breaks, still get full functionality via Bluetooth.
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
- Storage: high-endurance microSD card (e.g. SanDisk High Endurance, 64–128GB) — see [Storage](#storage) below for why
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

### Storage
Researched 2026-07-04. The Raspberry Pi Zero 2 W has no eMMC — a microSD slot is the only boot/primary storage option, so "SD vs. onboard flash" isn't actually a choice on this board. The real questions were reliability and endurance:

- **Corruption risk**: ext4 (the default Pi root filesystem) can corrupt on sudden power loss, which matters here since hummy is battery-powered and could lose power mid-write if the battery dies rather than shutting down cleanly. Mitigation: mount the OS root **read-only with a RAM overlay** (overlayfs) so normal operation never writes to the card — eliminates OS corruption risk entirely. Recordings/local state can't live on the overlay (it resets on reboot), so they go on a **separate writable partition**, formatted **F2FS** (flash-friendly, more power-loss-resilient than ext4) rather than ext4.
- **Write endurance**: local recording is a continuous-write workload, similar to a dashcam loop, which consumer microSD cards aren't built for. "High Endurance" cards exist for exactly this (SanDisk High Endurance: ~120,000 hours rated continuous write; Samsung PRO Endurance: ~43,800 hours) for barely more cost than a standard card.
- **USB storage**: possible via the Zero 2 W's single USB OTG port, but that port is already earmarked for party-mode USB Bluetooth adapters — adding storage there means a hub, more power draw (worsening the already-tight battery numbers), and shared USB 2.0 bandwidth. Given microSD capacities go up to 1TB and recordings are cheap on space (~6GB for 100 hours of voice recording at 128kbps), there's no capacity reason to bother.

**Decision**: single high-endurance microSD card (64–128GB is plenty), OS on read-only root + overlayfs, recordings/local state on a separate F2FS partition on the same card. No USB storage.

### Architecture decision: Linux vs. microcontroller
Originally scoped around a bare ESP32 microcontroller running custom firmware. Decided 2026-07-04 to use a Raspberry Pi Zero 2 W running a lightweight Linux instead, because:
- Official Spotify/YouTube Music apps (or their protocols, like librespot for Spotify Connect) run naturally on Linux, avoiding a custom device-side reimplementation.
- Bluetooth "party mode" has a real, well-supported path via USB adapters + PulseAudio on Linux, versus needing a from-scratch multi-connection hack on ESP32's Bluetooth stack.
- Trade-off accepted: notably worse battery life (~2–3x) and slower boot than a microcontroller, in exchange for the above.

A full Android build (even a stripped-down one) was also considered and ruled out — ESP32-class hardware can't run it at all, and even on SBC-class hardware, AOSP builds/BSP porting for a custom screen+buttons setup is a heavier lift than a stripped Linux distro for no added benefit over librespot + BlueZ.

## Open questions / feasibility research

These need investigation before committing to the architecture:

- ~~**YouTube Music streaming**~~ — **Resolved 2026-07-04**: No official public streaming API exists, and the only way to pull actual audio (undocumented/innertube-style extraction) explicitly violates YouTube's [API Services ToS](https://developers.google.com/youtube/terms/api-services-terms-of-service) (risk: account/API termination; legally grey for a public repo). [ytmusicapi](https://github.com/sigma67/ytmusicapi) is metadata-only, not audio. Decision: no direct Wi-Fi integration with YouTube Music — instead, hummy supports Bluetooth-receiver (sink) mode so any phone app can cast to it like a normal Bluetooth speaker.
- ~~**Spotify integration approach**~~ — **Resolved 2026-07-04**: [librespot](https://github.com/librespot-org/librespot) is a reverse-engineered (unofficial) Spotify Connect client. Spotify's Developer Terms technically prohibit reverse-engineering, but librespot has been openly tolerated (not blocked) for years and powers a large hobbyist ecosystem (raspotify, go-librespot, etc.) — a materially softer risk than the YouTube Music case, which had explicit account/API termination language. Caveats: Premium-only (no Free-tier support, by maintainer choice), and Spotify has broken librespot before by changing internals (e.g. the `get_access_token` endpoint), so it's not a guaranteed-stable foundation. The official sanctioned path (Spotify Connect via the Embedded SDK) exists but is closed to individuals — companies-only partner program requiring a signed license/distribution agreement and hardware certification. Decision: support **both** librespot (for Premium users, nicer Connect UX) and Bluetooth sink (universal, Free or Premium, and a safety net if librespot breaks) rather than picking one.
- ~~**Dual/multi Bluetooth output**~~ — **Narrowed 2026-07-04**: confirmed this is a Bluetooth protocol-level limitation (one A2DP sink per radio), not specific to any one platform. On Linux, the path is one USB Bluetooth adapter per simultaneous output device + PulseAudio `module-combine-sink` to mix the stream — still needs a hands-on proof of concept, but the approach is now clear.
- ~~**ESP32 variant**~~ — moot: superseded by the move to Raspberry Pi Zero 2 W (see [Architecture decision](#architecture-decision-linux-vs-microcontroller)).
- **Recording input**: choice of mic (onboard vs. external module) and how it interacts with simultaneous playback.
- ~~**Storage medium**~~ — **Resolved 2026-07-04**: see [Storage](#storage). High-endurance microSD, read-only root + overlayfs, separate F2FS partition for recordings. No onboard-flash option exists on the Pi Zero 2 W, and no capacity reason to add USB storage.
- **Enclosure vs. battery choice**: 18650 (higher capacity, larger) vs. slim LiPo pouch cell (lower capacity, thinner) — depends on how slim the enclosure needs to be.
- **PCB approach**: a custom PCB is planned eventually, and if/when built it'll be a **carrier/HAT for the Pi Zero 2 W** (keeping the Zero 2 W as a complete module) rather than a fully custom board around a Compute Module — the latter was scoped out (fine-pitch Hirose connectors, 4-layer controlled-impedance stackup, designing in an SD interface, ~3A power budget, antenna certification constraints) and explicitly set aside for now. Deferred until after prototyping.

## Status

Architecture decided (Raspberry Pi Zero 2 W + Linux + librespot + BlueZ). First BOM drafted — see [BOM.md](BOM.md). Building the first prototype with off-the-shelf modules per that BOM before considering a custom PCB. No code written yet.

## License

TBD.
