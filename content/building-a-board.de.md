---
title: Eine Platine bauen
description: Die Platinen bestellen, von Hand löten oder bestücken lassen, und das erste Einschalten.
---

Die Seite jeder Platine auf [frank2350.com](https://frank2350.com/de-de/hardware) hat ihre Gerber-Dateien, die Stückliste, die Schaltpläne und einen Bestückungsplan. Diese Seite sagt, was sie gemeinsam haben.

Zu jeder Platine gibt es außerdem eine bebilderte Bauanleitung: welches Teil wohin kommt, in welcher Reihenfolge, und was du unterwegs misst. Noch nie gelötet? Fang mit [Richtig löten](https://frank2350.com/de-de/hardware/soldering) an.

## Die Platinen bestellen

- Lade die Gerber-`.zip` von der Seite der Platine bei einem Leiterplattenhersteller hoch. Sie folgen den Standardregeln von JLCPCB.
- **Zweilagige Platinen** (FRANK PGA, FRANK Oldskool): Die Standardoptionen passen.
- **Vierlagige Platinen** (FRANK Next, FRANK Mini, FRANK Nano, FRANK Z0): Wähle den impedanzkontrollierten Lagenaufbau, den die Anleitung der Platine nennt (FRANK Z0: JLC04161H-2116), für die HDMI-Paare.

## Von Hand oder bestückt

| Platine | Aufbau |
|---|---|
| FRANK PGA | Von Hand: zwei Lagen, 0805-Teile, der RP2350B auf einem gesockelten Pimoroni-PGA2350-Modul |
| FRANK Oldskool | Von Hand: zwei Lagen, jedes passive Bauteil passt als 0805, 1206 oder bedrahtet |
| FRANK Mini, FRANK Nano, FRANK Z0, FRANK Next | Vom Leiterplattenhersteller bestückt: ein RP2350 im QFN-Gehäuse, 0402-Teile; die großen bedrahteten Anschlüsse lassen sich danach von Hand einlöten |

## Das erste Einschalten

1. Bevor du das Rechenmodul (PGA2350) einsetzt oder einen Bildschirm anschließt, versorge die Platine über USB und miss die Testpunkte **3,3 V** und **5 V**.
2. Setze das Modul ein und achte auf Pin 1.
3. Flashe eine Firmware ([Firmware flashen](flashing)). [frank-test](https://github.com/rh1tech/frank-test) ist eine gute erste: Sie erkennt, auf welcher Platine sie läuft, und testet, was die Platine hat.

> [!WARNING]
> Ein linearer 3,3-V-Regler (AMS1117 auf FRANK Oldskool) wird warm. Wird er heiß, suche einen Kurzschluss auf der 3,3-V-Schiene, bevor du weitermachst.
