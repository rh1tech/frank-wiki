---
title: Eine Platine bauen
description: Die Platinen bestellen, von Hand löten oder bestücken lassen, und das erste Einschalten.
weight: 3
---

Die Seite jeder Platine auf [frank2350.com](https://frank2350.com/de-de/hardware) hat ihre Gerber-Dateien, die Stückliste, die Schaltpläne und einen Bestückungsplan. Diese Seite sagt, was sie gemeinsam haben.

## Die Platinen bestellen

- Laden Sie die Gerber-`.zip` von der Seite der Platine bei einem Leiterplattenhersteller hoch. Sie folgen den Standardregeln von JLCPCB.
- **Zweilagige Platinen** (FRANK PGA, FRANK Oldskool): Die Standardoptionen passen.
- **Vierlagige Platinen** (FRANK Next, FRANK Mini, FRANK Nano, FRANK Z0): Wählen Sie den impedanzkontrollierten Lagenaufbau, den die Anleitung der Platine nennt (FRANK Z0: JLC04161H-2116), für die HDMI-Paare.

## Von Hand oder bestückt

| Platine | Aufbau |
|---|---|
| FRANK PGA | Von Hand: zwei Lagen, 0805-Teile, der RP2350B auf einem gesockelten Pimoroni-PGA2350-Modul |
| FRANK Oldskool | Von Hand: zwei Lagen, jedes passive Bauteil passt als 0805, 1206 oder bedrahtet |
| FRANK Mini, FRANK Nano, FRANK Z0, FRANK Next | Vom Leiterplattenhersteller bestückt: ein RP2350 im QFN-Gehäuse, 0402-Teile; die großen bedrahteten Anschlüsse lassen sich danach von Hand einlöten |

## Die Reihenfolge

1. Zuerst die kleinsten Teile und die ICs: Regler, USB-Hub und -Multiplexer, Pegelwandler, der DAC.
2. Dann die passiven Bauteile, dann die Anschlüsse; die hohen (VGA, DB9, gestapeltes USB, Audiobuchsen) zuletzt.
3. Prüfen Sie die Platine mit dem Bestückungsplan: Dioden, gepolte Kondensatoren, Pin 1 der ICs.

## Das erste Einschalten

1. Bevor Sie das Rechenmodul (PGA2350) einsetzen oder einen Bildschirm anschließen, versorgen Sie die Platine über USB und messen die Testpunkte **3,3 V** und **5 V**.
2. Setzen Sie das Modul ein und achten Sie auf Pin 1.
3. Flashen Sie eine Firmware ([Firmware flashen](flashing)). [frank-test](https://github.com/rh1tech/frank-test) ist eine gute erste: Sie erkennt, auf welcher Platine sie läuft, und testet, was die Platine hat.

> [!WARNING]
> Ein linearer 3,3-V-Regler (AMS1117 auf FRANK Oldskool) wird warm. Wird er heiß, suchen Sie einen Kurzschluss auf der 3,3-V-Schiene, bevor Sie weitermachen.
