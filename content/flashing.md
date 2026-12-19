---
title: Flashing firmware
description: UF2 files, BOOTSEL, picotool and the Kickstart launcher.
section: start
weight: 4
---

FRANK firmware is a `.uf2` file. There are three ways to put it on a board.

## Drag and drop

1. Hold the **BOOT** button (RP BOOT on FRANK PGA) and connect the board's USB-C port to a computer, then release the button.
2. A drive called `RP2350` appears. Copy the `.uf2` file to it.
3. The board restarts into the new firmware by itself.

On **FRANK PGA**, set the USB MODE switch to USB-C for flashing and back to the hub afterwards, so that USB keyboards and pads work.

## picotool

With the board in BOOTSEL as above:

```sh
picotool load -v -x frank-nes.uf2
```

`-v` verifies what was written, `-x` starts it.

## frank-kickstart

[frank-kickstart](https://github.com/rh1tech/frank-kickstart) is a launcher that stays in flash: put firmware files on the SD card and pick one from its menu. It writes the chosen firmware and starts it; to come back, restart into Kickstart.
