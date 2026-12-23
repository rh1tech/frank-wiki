---
title: FAQ
description: "No picture, no sound, no keyboard, no drive: the usual causes and what to try."
section: using
weight: 4
---

## No picture

- Check the file name: `hdmi`, `vga` or `composite` in it must match the output you use.
- Hold **Del** on the keyboard while you switch the board on. Most firmware then go back to a plain DVI picture, which every monitor shows.
- Try a slower file: `378` or `252` in the name instead of `504`. Not every chip runs at 504 MHz.
- On FRANK Oldskool, VGA needs JP3, JP4 and JP5 closed and the VGA resistor values (see its [guide](https://frank2350.com/hardware/frank-oldskool)).

## No sound

Most firmware start with the sound on the board's own output, not in the HDMI cable. Press **F12**, open the sound settings and choose HDMI. FRANK Nano has no output of its own, so its sound always goes over HDMI.

## The keyboard does nothing

- On FRANK PGA, set USB MODE back to the hub after flashing.
- Some firmware read PS/2 only, others USB only: check the firmware's README.

## The RP2350 drive does not appear

- Press BOOT first, then connect the cable, then let go.
- Try another cable: many USB-C cables only charge.
- On FRANK PGA, set USB MODE to USB-C.

## The firmware stops with "no game data"

The files are missing or in the wrong folder: see [The SD card](sd-card).
