---
title: FAQ
description: "Kein Bild, kein Ton, keine Tastatur, kein Laufwerk: die üblichen Ursachen und was hilft."
---

## Kein Bild

- Schau auf den Dateinamen: `hdmi`, `vga` oder `composite` muss zu deinem Ausgang passen.
- Halte beim Einschalten **Entf** (Del) auf der Tastatur gedrückt. Die meiste Firmware kehrt dann zum einfachen DVI-Bild zurück, das jeder Monitor zeigt.
- Nimm eine langsamere Datei: `378` oder `252` im Namen statt `504`. Nicht jeder Chip schafft 504 MHz.
- Auf FRANK Oldskool braucht VGA geschlossene JP3, JP4 und JP5 und die VGA-Widerstandswerte (siehe seine [Anleitung](https://frank2350.com/de-de/hardware/frank-oldskool)).

## Kein Ton

Bei den meisten Firmwares kommt der Ton anfangs aus dem Audioausgang der Platine, nicht aus dem HDMI-Kabel. Drücke **F12**, öffne die Toneinstellungen und wähle HDMI. FRANK Nano hat keinen eigenen Audioausgang, sein Ton läuft immer über HDMI.

## Die Tastatur tut nichts

- Auf FRANK PGA stellst du USB MODE nach dem Flashen zurück auf den Hub.
- Manche Firmware liest nur PS/2, andere nur USB: siehe die README der Firmware.

## Das Laufwerk RP2350 erscheint nicht

- Erst BOOT drücken, dann das Kabel anstecken, dann loslassen.
- Probiere ein anderes Kabel: Viele USB-C-Kabel können nur laden.
- Auf FRANK PGA stellst du USB MODE auf USB-C.

## Die Firmware hält mit „keine Spieldaten“ an

Die Dateien fehlen oder liegen im falschen Ordner: siehe [Die SD-Karte](sd-card).
