---
title: Loslegen
description: Was Sie brauchen, und die erste Firmware auf einer neuen Platine.
weight: 1
---

FRANK ist eine Familie quelloffener Platinen rund um den Raspberry Pi RP2350, auf denen Emulatoren von Spielkonsolen und Heimcomputern, native Spieleportierungen und FRANK OS laufen. Die Platinen und ihre Anleitungen stehen auf [frank2350.com](https://frank2350.com/de-de/hardware), die Firmware im [Katalog](https://frank2350.com/de-de/content/fw_consoles).

## Was Sie brauchen

1. **Eine Platine.** Bauen Sie sie aus den Gerber-Dateien und der Stückliste ihrer Seite, oder bestellen Sie sie bestückt. Welche passt: [Platinen](boards).
2. **Eine microSD-Karte** in FAT32. Die meisten Firmwares lesen ROMs, Disk-Images und Spieldaten von ihr: siehe [Die SD-Karte](sd-card).
3. **Einen Bildschirm** mit HDMI (jede Platine) oder VGA, wo die Platine es hat.
4. **Eine Tastatur oder ein Gamepad**: USB auf jeder Platine, PS/2 und ein DB9-NES-Pad auf den großen.

## Die erste Firmware

1. Laden Sie ein Release von der GitHub-Seite der Firmware. Nehmen Sie die `.uf2` mit dem Code Ihrer Platine im Namen (`m2` für FRANK PGA, Mini und Oldskool): siehe [Platinencodes](boards#platinencodes).
2. Flashen Sie sie: [Firmware flashen](flashing).
3. Legen Sie die Dateien, die sie braucht, auf die SD-Karte, stecken Sie die Karte ein und schalten Sie die Platine ein.

> [!NOTE]
> Neu bei FRANK? Flashen Sie zuerst **frank-kickstart**. Es ist ein Launcher: Kopieren Sie beliebig viele Firmwares auf die SD-Karte und wählen Sie eine im Menü, ohne Computer.
