---
title: Keyboards, mice and gamepads
description: USB through the hub, PS/2, NES pads on DB9, Xbox pads, and mapping an unknown pad.
section: using
weight: 1
---

## USB

- Every board has USB host: through a hub on FRANK Next (three USB-A), FRANK PGA (four), FRANK Mini (two) and FRANK Oldskool (four, or one without the hub); on its own USB-C port, driven by the RP2350's PIO (PIO-USB), on FRANK Nano and FRANK Z0.
- Keyboards, mice and gamepads work, and devices behind a hub of their own.
- **FRANK PGA:** the USB MODE switch picks the USB-C port (for flashing) or the hub (for devices). Set it back to the hub after flashing.

## PS/2

FRANK PGA, FRANK Mini and FRANK Oldskool have a PS/2 mini-DIN. On FRANK PGA the keyboard and the mouse share the one socket: use a Y-splitter for both.

## NES pads (DB9)

FRANK Oldskool's DB9 and FRANK Mini's gamepad port take an NES pad.

## Xbox and other USB pads

Xbox 360, Xbox One and the original Xbox pads work over XInput. Every other USB pad reports its buttons its own way: [frank-gamepad](https://github.com/rh1tech/frank-gamepad) walks you through the twelve SNES-style buttons and writes the pad's map to the SD card as `gamepad_VID_PID.txt`, for the firmware that read it.

> [!NOTE]
> Some firmware read only USB, some only PS/2: the firmware's README says which.
