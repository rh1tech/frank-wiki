---
title: Платки
description: Коя платка FRANK да сглобите и какво означават кодовете на платките в имената на фърмуера.
---

Актуалните платки с ръководствата, gerber файловете, списъците на елементите и схемите са на [frank2350.com/hardware](https://frank2350.com/bg-bg/hardware).

| Платка | Размер | Процесор | Подходяща за |
|---|---|---|---|
| [FRANK Next](https://frank2350.com/bg-bg/hardware/frank-next) | 99 × 54 mm, 4 слоя | RP2350B + RP2350A | Два процесора, WiFi и Bluetooth |
| [FRANK PGA](https://frank2350.com/bg-bg/hardware/frank-pga) | 100 × 95 mm, 2 слоя | Pimoroni PGA2350 | Всички изходи; запоява се на ръка |
| [FRANK Mini](https://frank2350.com/bg-bg/hardware/frank-mini) | 85,6 × 54 mm, 4 слоя | RP2350A | Почти всичко, колкото банкова карта |
| [FRANK Oldskool](https://frank2350.com/bg-bg/hardware/frank-oldskool) | 100 × 100 mm, 2 слоя | Pimoroni PGA2350 | За самостоятелно запояване: едри части, много възможности |
| [FRANK Nano](https://frank2350.com/bg-bg/hardware/frank-nano) | 42 × 35 mm, 4 слоя | RP2350A | Най-малкият |
| [FRANK Z0](https://frank2350.com/bg-bg/hardware/frank-z0) | 65 × 30 mm, 4 слоя | RP2350B | Колкото Raspberry Pi Zero, със звук за говорител или слушалки |

## Какво има на всяка платка

| | Next | PGA | Mini | Oldskool | Nano | Z0 |
|---|---|---|---|---|---|---|
| HDMI | ✓ | ✓ | ✓ | ✓ или VGA | ✓ | mini HDMI |
| VGA | | ✓ | ✓ | ✓ или HDMI | | |
| Композитен (TV) | | ✓ | | | | |
| Звук | кодек: високоговорител, слушалки | ЦАП, линеен изход | ЦАП, линеен изход | ЦАП, линеен изход | HDMI | кодек: високоговорител, слушалки |
| USB хост | 3 × USB-A | 4 × USB-A | 2 × USB-A | 4 или 1 × USB-A | USB-C | USB-C |
| PS/2 | | ✓ | ✓ | ✓ | | |
| NES геймпад | | | ✓ | DB9 | | |
| WiFi | RM2 (и Bluetooth) | ESP-01 | ESP-01S | ESP-01 | | |
| Часовник (RTC) | ✓ | ✓ | ✓ | | | |
| Касетъчен вход | ✓ | ✓ | ✓ | ✓ | | |
| PSRAM | 8 MB × 2 | 8 MB | 8 MB | 8 MB | 8 MB | 8 MB |

## Кодове на платките

Фърмуерът се компилира за дадено разпределение на изводите, а имената на файловете му съдържат код на платка от [frank-sdk](https://github.com/rh1tech/frank-sdk), напр. `m2_frank-blood_hdmi_504_1_06.uf2`.

| Код | Платка |
|---|---|
| `m2` | Разпределение FRANK M2: FRANK PGA, FRANK Mini, FRANK Oldskool |
| `m1` | Разпределение Murmulator M1 |
| `nb`, `na` | FRANK Next рев. B, рев. A |
| `fn` | FRANK Nano |
| `fz` | FRANK Z0 |
| `z0` | Waveshare RP2350-PiZero |
| `af` | Adafruit Fruit Jam |
| `ol` | Olimex RP2350pc |
| `pc`, `op` | Olimex PICO-PC |
| `dv` | Pimoroni Pico DV Demo Base |

По-старите имена добавят и чипа: `m2p2` е M2 с RP2350, `m1p1` е M1 с RP2040.

Останалата част от името показва видеоизхода (`hdmi`, `vga`, `composite`) и тактовата честота в MHz: `504` е бързата версия, `252` или `378` – безопасната, когато платката или чипът PSRAM не смогва.
