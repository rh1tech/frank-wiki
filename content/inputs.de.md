---
title: Tastaturen, Mäuse und Gamepads
description: USB über den Hub, PS/2, NES-Pads an DB9, Xbox-Pads und die Belegung eines unbekannten Pads.
weight: 6
---

## USB

- Jede Platine hat einen USB-Host: über einen Hub auf FRANK Next (drei USB-A), FRANK PGA (vier), FRANK Mini (zwei) und FRANK Oldskool (vier, oder einer ohne Hub); auf einem eigenen USB-C-Port, betrieben von der PIO des RP2350 (PIO-USB), auf FRANK Nano und FRANK Z0.
- Tastaturen, Mäuse und Gamepads funktionieren, auch Geräte hinter einem eigenen Hub.
- **FRANK PGA:** Der Schalter USB MODE wählt den USB-C-Port (zum Flashen) oder den Hub (für Geräte). Stellen Sie ihn nach dem Flashen zurück auf den Hub.

## PS/2

FRANK PGA, FRANK Mini und FRANK Oldskool haben eine PS/2-Mini-DIN-Buchse. Auf FRANK PGA teilen sich Tastatur und Maus die eine Buchse: Für beide braucht es ein Y-Kabel.

## NES-Pads (DB9)

Die DB9-Buchse von FRANK Oldskool und der Gamepad-Port von FRANK Mini nehmen ein NES-Pad.

## Xbox- und andere USB-Pads

Pads für Xbox 360, Xbox One und die erste Xbox funktionieren über XInput. Jedes andere USB-Pad meldet seine Tasten auf eigene Art: [frank-gamepad](https://github.com/rh1tech/frank-gamepad) führt durch die zwölf SNES-artigen Tasten und schreibt die Belegung des Pads als `gamepad_VID_PID.txt` auf die SD-Karte, für die Firmware, die sie liest.

> [!NOTE]
> Manche Firmware liest nur USB, andere nur PS/2: Die README der Firmware sagt es.
