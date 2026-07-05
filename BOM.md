# hummy — Bill of Materials

Parts list for the first build, based on the architecture decisions in [README.md](README.md). Researched 2026-07-04.

Status key: **Decided** (locked in by earlier spec work) · **Default** (a reasonable pick, easy to swap) · **Pending** (not yet chosen).

| Category | Component | Example part | Qty | Status | Notes |
|---|---|---|---|---|---|
| Compute | Raspberry Pi Zero 2 W | — | 1 | Decided | Quad-core Cortex-A53, 512MB RAM |
| Storage | High-endurance microSD card | SanDisk High Endurance, 64–128GB | 1 | Decided | Rated for continuous-write workloads (recordings); OS read-only root + overlayfs, recordings on a separate F2FS partition |
| Power | Battery/UPS module | [PiSugar2](https://github.com/PiSugar/PiSugar) for Pi Zero series | 1 | Default | Integrated LiPo + charge controller + boost + **safe low-battery shutdown signal** — directly addresses the SD-corruption-on-power-loss risk flagged in the storage research. Ships with ~1200mAh cell, smaller than the 18650 assumed in earlier battery-life estimates — expect roughly half the runtime (~2–2.5h active streaming) unless a higher-capacity variant is used. Check current PiSugar lineup for a bigger Zero-compatible cell if more runtime is wanted. |
| Power (alternative) | DIY: 18650 cell + holder + TP4056 charge/protection board + boost converter (3.7V→5V, 2A+) | e.g. MT3608 boost module | 1 set | Alternative | Higher capacity (~4–5h per the earlier estimate) and cheaper, but no built-in low-battery shutdown signal — you'd need to add that logic yourself to protect against SD corruption |
| Bluetooth | USB Bluetooth adapter | ASUS USB-BT400 (BCM20702A1 chipset) | 2 | Default | Onboard Bluetooth handles primary source/sink; one USB dongle per *additional* simultaneous "party mode" output (2 dongles → 2–3 total simultaneous outputs). BCM20702A1 is a chipset with known-good BlueZ/A2DP-source compatibility — verify whatever exact dongle you buy uses it, cheap dongles vary. |
| Bluetooth | USB hub HAT (Pi Zero form factor) | Zero4U 4-port USB hub HAT | 1 | Default | Needed since the Zero 2 W has only one USB OTG port; hosts both BT dongles with room to grow |
| Recording input | I2S MEMS microphone module | INMP441 breakout | 1 | Default | 3.3V, I2S digital output (no analog noise issues, no extra codec needed), ~1.4mA draw — negligible battery impact. Uses GPIO I2S pins, not the USB port. |
| Display | SPI TFT display | 2.2"–2.4" ILI9341, 240x320 SPI | 1 | Pending | Common, well-supported choice used in similar Pi Zero music player builds (e.g. PiPod) — final size/type still open, easy to swap before wiring is finalized |
| Controls | Tactile push buttons (6x6mm momentary) | generic | 5–6 | Pending | Volume ±, skip ±, play/pause, menu/select — exact button count/layout still open |
| Thermal | Self-adhesive heatsink for Pi Zero 2 W | generic | 1 | Default | Cheap insurance against thermal throttling once boxed into an enclosure with sustained BT/Wi-Fi streaming load |
| Assembly | Perfboard/protoboard, hookup wire, jumper wires, header pins | generic assortment | 1 kit | Default | For prototyping button/mic/display wiring before the enclosure is finalized |
| Assembly | M2/M2.5 standoffs & screws | generic assortment | 1 kit | Default | For mounting the board stack |
| Enclosure | Case material | wood / 3D-printed / metal | — | **Pending** | Not yet decided — see README's open questions. Note the PiSugar2 default nudges toward a slimmer form factor than the 18650 path would have. |

## Open before finalizing an order
- Exact display size/type (affects enclosure dimensions)
- Button layout/count (affects enclosure faceplate design)
- Battery path: PiSugar2 (safer, less runtime) vs. DIY 18650 (more runtime, more assembly, needs its own low-battery shutdown handling)
- Enclosure material and dimensions (depends on the above two)

## Not yet in this BOM
- Recording input requirements beyond the mic itself (e.g. a physical record button, mic placement/enclosure acoustics) — tracked as an open question in the README
- Any wired headphone jack — out of scope per the current spec (all audio output is Bluetooth-based)
