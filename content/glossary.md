---
title: Glossary
description: RP2350, PSRAM, HSTX, PIO, BOOTSEL, UF2 and the other words of FRANK.
section: reference
weight: 1
---

| Word | What it means |
|---|---|
| RP2350 | Raspberry Pi's microcontroller every current FRANK board runs on: two Cortex-M33 cores at up to 504 MHz here. **RP2350A** has 30 GPIOs, **RP2350B** 48. |
| RP2040 | Its predecessor (the Pico's chip); older Murmulator boards. |
| PGA2350 | Pimoroni's module with an RP2350B, 16 MB flash and 8 MB PSRAM on a pin grid, used socketed on FRANK PGA and FRANK Oldskool. |
| PSRAM | 8 MB of extra RAM next to the chip; most emulators and game ports need it. |
| HSTX | The RP2350's high-speed serial output, which drives HDMI. |
| PIO | The RP2350's programmable I/O blocks: video, PS/2, PIO-USB, I2S. |
| PIO-USB | A USB host port made by PIO (FRANK Nano, FRANK Z0). |
| BOOTSEL | The boot ROM's USB drive mode, for flashing: hold BOOT while connecting USB. |
| UF2 | The firmware file format: copied to the BOOTSEL drive, or loaded by `picotool`. |
| M1, M2 | The Murmulator pinouts; M2 is the one FRANK PGA, Mini and Oldskool share. See [Board codes](boards#board-codes). |
| MURR | The SDK the firmware are built on (it was frank-sdk): see the [SDK](sdk). |
| Kickstart | [frank-kickstart](https://github.com/rh1tech/frank-kickstart), a launcher for firmware on the SD card. |
