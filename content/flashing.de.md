---
title: Firmware flashen
description: UF2-Dateien, BOOTSEL, picotool und der Kickstart-Launcher.
---

FRANK-Firmware ist eine `.uf2`-Datei. Es gibt drei Wege, sie auf eine Platine zu bringen.

## Per Drag & Drop

1. Halte die Taste **BOOT** (RP BOOT auf FRANK PGA) gedrückt, verbinde den USB-C-Port der Platine mit einem Computer und lass die Taste los.
2. Ein Laufwerk `RP2350` erscheint. Kopiere die `.uf2`-Datei darauf.
3. Die Platine startet von selbst mit der neuen Firmware neu.

Auf **FRANK PGA** stellst du USB MODE zum Flashen auf USB-C und danach zurück auf den Hub, damit USB-Tastaturen und Gamepads funktionieren.

## picotool

Mit der Platine in BOOTSEL wie oben:

```sh
picotool load -v -x frank-nes.uf2
```

`-v` prüft das Geschriebene, `-x` startet es.

## frank-kickstart

[frank-kickstart](https://github.com/rh1tech/frank-kickstart) ist ein Launcher, der im Flash bleibt: Lege Firmware-Dateien auf die SD-Karte und wähle eine im Menü. Er schreibt die gewählte Firmware und startet sie; zurück geht es mit einem Neustart in Kickstart.
