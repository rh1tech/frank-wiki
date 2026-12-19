---
title: Firmware flashen
description: UF2-Dateien, BOOTSEL, picotool und der Kickstart-Launcher.
weight: 3
---

FRANK-Firmware ist eine `.uf2`-Datei. Es gibt drei Wege, sie auf eine Platine zu bringen.

## Per Drag & Drop

1. Halten Sie die Taste **BOOT** (RP BOOT auf FRANK PGA) gedrückt, verbinden Sie den USB-C-Port der Platine mit einem Computer und lassen Sie die Taste los.
2. Ein Laufwerk `RP2350` erscheint. Kopieren Sie die `.uf2`-Datei darauf.
3. Die Platine startet von selbst mit der neuen Firmware neu.

Auf **FRANK PGA** stellen Sie USB MODE zum Flashen auf USB-C und danach zurück auf den Hub, damit USB-Tastaturen und Gamepads funktionieren.

## picotool

Mit der Platine in BOOTSEL wie oben:

```sh
picotool load -v -x frank-nes.uf2
```

`-v` prüft das Geschriebene, `-x` startet es.

## frank-kickstart

[frank-kickstart](https://github.com/rh1tech/frank-kickstart) ist ein Launcher, der im Flash bleibt: Legen Sie Firmware-Dateien auf die SD-Karte und wählen Sie eine im Menü. Er schreibt die gewählte Firmware und startet sie; zurück geht es mit einem Neustart in Kickstart.
