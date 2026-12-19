---
title: Die SD-Karte
description: Wo jede Firmware ihre ROMs, Disk-Images und Spieldaten sucht.
weight: 5
---

Verwenden Sie eine microSD-Karte in **FAT32**. Jede Firmware liest ihren eigenen Ordner; welche Dateien sie braucht, steht genau auf der Release-Seite und in der README der Firmware. Daten kommerzieller Spiele brauchen Sie in eigener Kopie.

Einige Beispiele:

| Firmware | Ordner | Was hineingehört |
|---|---|---|
| frank-quake2 | `/quake2/baseq2/` | `pak0.pak`, `pak1.pak`, `pak2.pak` (auf 3.20 gepatcht) |
| frank-war1 | `/war1/` | `DATA.WAR` aus Warcraft: Orcs & Humans |
| athena | `/athena/` | `ATHENA2.BIN` und `EXPERTS.BIN` (das Modell aus dem Release) |

> [!WARNING]
> Eine Firmware, die ihre Daten nicht findet, sagt es auf dem Bildschirm, mit dem Pfad, an dem sie gesucht hat.
