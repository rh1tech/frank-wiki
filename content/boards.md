---
title: Boards
description: Which FRANK to build, and the board codes in firmware file names.
section: start
weight: 2
---

The current boards, with their guides, gerbers, BOMs and schematics, are on [frank2350.com/hardware](https://frank2350.com/hardware).

| Board | Size | Compute | Good for |
|---|---|---|---|
| [FRANK Next](https://frank2350.com/hardware/frank-next) | 99 × 54 mm, 4 layers | RP2350B + RP2350A | Two processors, WiFi and Bluetooth |
| [FRANK PGA](https://frank2350.com/hardware/frank-pga) | 100 × 95 mm, 2 layers | Pimoroni PGA2350 | Every output; you solder it by hand |
| [FRANK Mini](https://frank2350.com/hardware/frank-mini) | 85.6 × 54 mm, 4 layers | RP2350A | Nearly everything, in the size of a bank card |
| [FRANK Oldskool](https://frank2350.com/hardware/frank-oldskool) | 100 × 100 mm, 2 layers | Pimoroni PGA2350 | Your first soldering project: big parts, many choices |
| [FRANK Nano](https://frank2350.com/hardware/frank-nano) | 42 × 35 mm, 4 layers | RP2350A | The smallest |
| [FRANK Z0](https://frank2350.com/hardware/frank-z0) | 65 × 30 mm, 4 layers | RP2350B | Raspberry Pi Zero size, with sound for a speaker or headphones |

## What each board has

| | Next | PGA | Mini | Oldskool | Nano | Z0 |
|---|---|---|---|---|---|---|
| HDMI | ✓ | ✓ | ✓ | ✓ or VGA | ✓ | mini HDMI |
| VGA | | ✓ | ✓ | ✓ or HDMI | | |
| Composite (TV) | | ✓ | | | | |
| Sound | codec: speaker, headphones | DAC, line out | DAC, line out | DAC, line out | HDMI | codec: speaker, headphones |
| USB host | 3 × USB-A | 4 × USB-A | 2 × USB-A | 4 or 1 × USB-A | USB-C | USB-C |
| PS/2 | | ✓ | ✓ | ✓ | | |
| NES pad | | | ✓ | DB9 | | |
| WiFi | RM2 (and Bluetooth) | ESP-01 | ESP-01S | ESP-01 | | |
| Clock (RTC) | ✓ | ✓ | ✓ | | | |
| Tape input | ✓ | ✓ | ✓ | ✓ | | |
| PSRAM | 8 MB × 2 | 8 MB | 8 MB | 8 MB | 8 MB | 8 MB |

## Board codes

Firmware is built per pinout, and its file names carry a [frank-sdk](https://github.com/rh1tech/frank-sdk) board code, e.g. `m2_frank-blood_hdmi_504_1_06.uf2`.

| Code | Board |
|---|---|
| `m2` | FRANK M2 pinout: FRANK PGA, FRANK Mini, FRANK Oldskool |
| `m1` | Murmulator M1 pinout |
| `nb`, `na` | FRANK Next rev B, rev A |
| `fn` | FRANK Nano |
| `fz` | FRANK Z0 |
| `z0` | Waveshare RP2350-PiZero |
| `af` | Adafruit Fruit Jam |
| `ol` | Olimex RP2350pc |
| `pc`, `op` | Olimex PICO-PC |
| `dv` | Pimoroni Pico DV Demo Base |

Older names add the chip: `m2p2` is M2 on an RP2350, `m1p1` is M1 on an RP2040.

The rest of the name says the video output (`hdmi`, `vga`, `composite`) and the clock in MHz: `504` is the fast build, `252` or `378` the safe one when a board or a PSRAM chip does not keep up.
