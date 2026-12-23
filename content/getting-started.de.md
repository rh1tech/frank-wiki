---
title: Loslegen
description: Was du brauchst, und die erste Firmware auf einer neuen Platine.
---

FRANK ist eine Familie offener Platinen rund um den Raspberry Pi RP2350. Auf ihnen laufen Konsolen, Heimcomputer, Spiele und FRANK OS. Die Platinen und ihre Anleitungen stehen auf [frank2350.com](https://frank2350.com/de-de/hardware), die Firmware im [Katalog](https://frank2350.com/de-de/content/fw_consoles).

## Was du brauchst

1. **Eine Platine.** Baue sie aus den Gerber-Dateien und der Stückliste ihrer Seite, oder bestelle sie bestückt. Welche passt: [Platinen](boards).
2. **Eine microSD-Karte** in FAT32. Die meisten Firmwares lesen ROMs, Disk-Images und Spieldaten von ihr: siehe [Die SD-Karte](sd-card).
3. **Einen Bildschirm** mit HDMI (jede Platine) oder VGA, wo die Platine es hat.
4. **Eine Tastatur oder ein Gamepad**: USB auf jeder Platine, PS/2 auf PGA, Oldskool und Mini, NES-Pads auf Oldskool und Mini.

## Die erste Firmware

1. Lade ein Release von der GitHub-Seite der Firmware. Nimm die `.uf2` mit dem Code deiner Platine im Namen (`m2` für FRANK PGA, Mini und Oldskool): siehe [Platinencodes](boards#platinencodes).
2. Flashe sie: [Firmware flashen](flashing).
3. Lege die Dateien, die sie braucht, auf die SD-Karte, stecke die Karte ein und schalte die Platine ein.

> [!NOTE]
> Neu bei FRANK? Flashe zuerst **frank-kickstart**. Es ist ein Launcher: Kopiere beliebig viele Firmwares auf die SD-Karte und wähle eine im Menü, ohne Computer.
