---
title: Platinen
description: Welchen FRANK bauen, und die Platinencodes in den Firmware-Dateinamen.
---

Die aktuellen Platinen mit Anleitungen, Gerber-Dateien, Stücklisten und Schaltplänen stehen auf [frank2350.com/de-de/hardware](https://frank2350.com/de-de/hardware).

| Platine | Größe | Rechenkern | Gut für |
|---|---|---|---|
| [FRANK Next](https://frank2350.com/de-de/hardware/frank-next) | 99 × 54 mm, 4 Lagen | RP2350B + RP2350A | Zwei Prozessoren, WLAN und Bluetooth |
| [FRANK PGA](https://frank2350.com/de-de/hardware/frank-pga) | 100 × 95 mm, 2 Lagen | Pimoroni PGA2350 | Alle Ausgänge; von Hand gelötet |
| [FRANK Mini](https://frank2350.com/de-de/hardware/frank-mini) | 85,6 × 54 mm, 4 Lagen | RP2350A | Fast alles, so groß wie eine Scheckkarte |
| [FRANK Oldskool](https://frank2350.com/de-de/hardware/frank-oldskool) | 100 × 100 mm, 2 Lagen | Pimoroni PGA2350 | Zum Selberlöten: große Teile, viel Auswahl |
| [FRANK Nano](https://frank2350.com/de-de/hardware/frank-nano) | 42 × 35 mm, 4 Lagen | RP2350A | Das kleinste |
| [FRANK Z0](https://frank2350.com/de-de/hardware/frank-z0) | 65 × 30 mm, 4 Lagen | RP2350B | So groß wie ein Raspberry Pi Zero, mit Ton für Lautsprecher oder Kopfhörer |

## Was jede Platine hat

| | Next | PGA | Mini | Oldskool | Nano | Z0 |
|---|---|---|---|---|---|---|
| HDMI | ✓ | ✓ | ✓ | ✓ oder VGA | ✓ | Mini-HDMI |
| VGA | | ✓ | ✓ | ✓ oder HDMI | | |
| Composite (TV) | | ✓ | | | | |
| Ton | Codec: Lautsprecher, Kopfhörer | DAC, Line-Ausgang | DAC, Line-Ausgang | DAC, Line-Ausgang | HDMI | Codec: Lautsprecher, Kopfhörer |
| USB-Host | 3 × USB-A | 4 × USB-A | 2 × USB-A | 4 oder 1 × USB-A | USB-C | USB-C |
| PS/2 | | ✓ | ✓ | ✓ | | |
| NES-Pad | | | ✓ | DB9 | | |
| WLAN | RM2 (und Bluetooth) | ESP-01 | ESP-01S | ESP-01 | | |
| Uhr (RTC) | ✓ | ✓ | ✓ | | | |
| Kassetteneingang | ✓ | ✓ | ✓ | ✓ | | |
| PSRAM | 8 MB × 2 | 8 MB | 8 MB | 8 MB | 8 MB | 8 MB |

## Platinencodes

Firmware wird pro Pin-Belegung gebaut, und ihre Dateinamen tragen einen [frank-sdk](https://github.com/rh1tech/frank-sdk)-Platinencode, z. B. `m2_frank-blood_hdmi_504_1_06.uf2`.

| Code | Platine |
|---|---|
| `m2` | FRANK-M2-Belegung: FRANK PGA, FRANK Mini, FRANK Oldskool |
| `m1` | Murmulator-M1-Belegung |
| `nb`, `na` | FRANK Next Revision B, Revision A |
| `fn` | FRANK Nano |
| `fz` | FRANK Z0 |
| `z0` | Waveshare RP2350-PiZero |
| `af` | Adafruit Fruit Jam |
| `ol` | Olimex RP2350pc |
| `pc`, `op` | Olimex PICO-PC |
| `dv` | Pimoroni Pico DV Demo Base |

Ältere Namen nennen auch den Chip: `m2p2` ist M2 auf einem RP2350, `m1p1` ist M1 auf einem RP2040.

Der Rest des Namens nennt den Videoausgang (`hdmi`, `vga`, `composite`) und den Takt in MHz: `504` ist der schnelle Build, `252` oder `378` der sichere, wenn eine Platine oder ein PSRAM-Chip nicht mithält.
