---
title: Bild und Ton
description: HDMI, DVI, VGA und Composite-TV, und wohin der Ton geht.
---

## Bild

| Ausgang | Wie | Platinen |
|---|---|---|
| HDMI | Der HSTX des RP2350 an GPIO12–19 | FRANK Next, FRANK PGA, FRANK Mini, FRANK Oldskool, FRANK Nano, FRANK Z0 |
| HDMI | PIO, auf Platinen, deren HDMI-Pins HSTX nicht erreicht | Murmulator M1, Waveshare RP2350-PiZero |
| VGA | Ein Widerstands-DAC an denselben Pins wie HDMI | FRANK PGA, FRANK Mini, FRANK Oldskool |
| Composite (TV) | Ein Pin, GPIO30 auf FRANK PGA | FRANK PGA |

- HDMI und VGA teilen sich GPIO12–19: Ein Firmware-Build treibt einen davon. Nimm die `.uf2` mit `hdmi`, `vga` oder `composite` im Namen.
- HDMI überträgt auch Ton, aber manche alten Monitore kommen mit diesen Zusatzdaten nicht zurecht. Die meiste Firmware sendet deshalb ein einfaches **DVI**-Bild, bis du HDMI als Tonausgang wählst (**F12**).
- Composite braucht den 504-MHz-Build.
- FRANK Oldskool hat entweder HDMI oder VGA bestückt: Für VGA schließt du JP3, JP4 und JP5 und bestückst die VGA-Widerstandswerte ([seine Anleitung](https://frank2350.com/de-de/hardware/frank-oldskool)).

## Ton

| Weg | Platinen |
|---|---|
| Über HDMI | Jede Platine mit HDMI |
| TLV320DAC3100-Codec: Lautsprecher und Kopfhörer | FRANK Next, FRANK Z0 |
| I2S-DAC (TDA1387T, oder TDA1545A auf Oldskool) und ein Line-Ausgang mit LM358 | FRANK PGA, FRANK Mini, FRANK Oldskool |
| PWM | Murmulator-Platinen und andere ohne DAC |

Die meisten Firmwares haben ein Einstellungsmenü, in dem der Tonausgang gewählt wird (HDMI, I2S, PWM).
