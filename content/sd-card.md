---
title: The SD card
description: Where each firmware looks for its ROMs, disk images and game data.
section: start
weight: 5
---

Use a microSD card formatted as **FAT32**. Each firmware reads its own folder; the release page and the README of a firmware say exactly which files it needs. You need your own copies of commercial game data.

Some examples:

| Firmware | Folder | What goes there |
|---|---|---|
| frank-quake2 | `/quake2/baseq2/` | `pak0.pak`, `pak1.pak`, `pak2.pak` (patched to 3.20) |
| frank-war1 | `/war1/` | `DATA.WAR` from Warcraft: Orcs & Humans |
| athena | `/athena/` | `ATHENA2.BIN` and `EXPERTS.BIN` (the model, from the release) |

> [!WARNING]
> A firmware that cannot find its data says so on screen, with the path it looked for.
