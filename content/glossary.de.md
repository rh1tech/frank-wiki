---
title: Glossar
description: RP2350, PSRAM, HSTX, PIO, BOOTSEL, UF2 und die anderen Wörter von FRANK.
weight: 10
---

| Wort | Bedeutung |
|---|---|
| RP2350 | Der Mikrocontroller von Raspberry Pi, auf dem alle aktuellen FRANK-Platinen laufen: zwei Cortex-M33-Kerne, hier bis 504 MHz. **RP2350A** hat 30 GPIOs, **RP2350B** 48. |
| RP2040 | Sein Vorgänger (der Chip des Pico); ältere Murmulator-Platinen. |
| PGA2350 | Das Modul von Pimoroni mit einem RP2350B, 16 MB Flash und 8 MB PSRAM auf einem Pin-Raster, gesockelt auf FRANK PGA und FRANK Oldskool. |
| PSRAM | 8 MB zusätzlicher RAM neben dem Chip; die meisten Emulatoren und Spieleportierungen brauchen ihn. |
| HSTX | Der schnelle serielle Ausgang des RP2350, der HDMI treibt. |
| PIO | Die programmierbaren I/O-Blöcke des RP2350: Video, PS/2, PIO-USB, I2S. |
| PIO-USB | Ein USB-Host-Port aus PIO (FRANK Nano, FRANK Z0). |
| BOOTSEL | Der USB-Laufwerksmodus des Boot-ROMs zum Flashen: BOOT gedrückt halten, während USB angeschlossen wird. |
| UF2 | Das Format der Firmware-Datei: auf das BOOTSEL-Laufwerk kopiert oder mit `picotool` geladen. |
| M1, M2 | Die Murmulator-Pinbelegungen; M2 teilen FRANK PGA, Mini und Oldskool. Siehe [Platinencodes](boards#platinencodes). |
| MURR | Das SDK, mit dem die Firmware gebaut wird (früher frank-sdk): siehe [SDK](sdk). |
| Kickstart | [frank-kickstart](https://github.com/rh1tech/frank-kickstart), ein Launcher für Firmware auf der SD-Karte. |
