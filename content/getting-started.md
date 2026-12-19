---
title: Getting started
description: What you need, and the first firmware on a new board.
section: start
weight: 1
---

FRANK is a family of open-source boards around the Raspberry Pi RP2350 that run emulators of game consoles and home computers, native game ports and FRANK OS. The boards and their guides are on [frank2350.com](https://frank2350.com/hardware); the firmware is in the [catalogue](https://frank2350.com/content/fw_consoles).

## What you need

1. **A board.** Build one from the gerbers and the BOM on its page, or get one assembled. See [Boards](boards) for which one fits.
2. **A microSD card**, FAT32. Most firmware read their ROMs, disk images and game data from it: see [The SD card](sd-card).
3. **A display** with HDMI (every board), or VGA where the board has it.
4. **A keyboard or a gamepad**: USB on every board, PS/2 and a DB9 NES pad on the full-size ones.

## The first firmware

1. Download a release from the firmware's GitHub page. Pick the `.uf2` with your board's code in its name (`m2` for FRANK PGA, Mini and Oldskool): see [Board codes](boards#board-codes).
2. Flash it: [Flashing firmware](flashing).
3. Put the files it needs on the SD card, insert the card, and power the board.

> [!NOTE]
> New to FRANK? Flash **frank-kickstart** first. It is a launcher: copy any number of firmware to the SD card and pick one from a menu, without a computer.
