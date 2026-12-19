---
title: FAQ
description: No picture, no sound, no keyboard — the usual suspects.
section: using
weight: 4
---

## No picture

- Use the firmware build for your output: `hdmi`, `vga` or `composite` in the file name.
- Try the slower build (`252` or `378` instead of `504`).
- On FRANK Oldskool, VGA needs JP3, JP4 and JP5 closed and the VGA resistor values (see its [guide](https://frank2350.com/hardware/frank-oldskool)).

## The keyboard does nothing

- On FRANK PGA, set USB MODE back to the hub after flashing.
- Some firmware read PS/2 only, others USB only: check the firmware's README.

## The firmware stops with "no game data"

The files are missing or in the wrong folder: see [The SD card](sd-card).
