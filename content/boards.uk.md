---
title: Плати
description: Який FRANK зібрати і що означають коди плат в іменах прошивок.
---

Актуальні плати з посібниками, гербер-файлами, BOM і схемами — на [frank2350.com/uk-ua/hardware](https://frank2350.com/uk-ua/hardware).

| Плата | Розмір | Обчислювач | Для чого |
|---|---|---|---|
| [FRANK Next](https://frank2350.com/uk-ua/hardware/frank-next) | 99 × 54 мм, 4 шари | RP2350B + RP2350A | Два процесори, WiFi і Bluetooth |
| [FRANK PGA](https://frank2350.com/uk-ua/hardware/frank-pga) | 100 × 95 мм, 2 шари | Pimoroni PGA2350 | Усі виходи; паяється вручну |
| [FRANK Mini](https://frank2350.com/uk-ua/hardware/frank-mini) | 85,6 × 54 мм, 4 шари | RP2350A | Майже все те саме розміром із банківську картку |
| [FRANK Oldskool](https://frank2350.com/uk-ua/hardware/frank-oldskool) | 100 × 100 мм, 2 шари | Pimoroni PGA2350 | Щоб спаяти самому: великі деталі, є з чого вибрати |
| [FRANK Nano](https://frank2350.com/uk-ua/hardware/frank-nano) | 42 × 35 мм, 4 шари | RP2350A | Найменша |
| [FRANK Z0](https://frank2350.com/uk-ua/hardware/frank-z0) | 65 × 30 мм, 4 шари | RP2350B | Розміром із Raspberry Pi Zero, зі звуком на динамік або навушники |

## Що є на кожній платі

| | Next | PGA | Mini | Oldskool | Nano | Z0 |
|---|---|---|---|---|---|---|
| HDMI | ✓ | ✓ | ✓ | ✓ або VGA | ✓ | mini HDMI |
| VGA | | ✓ | ✓ | ✓ або HDMI | | |
| Композитний (ТБ) | | ✓ | | | | |
| Звук | кодек: динамік, навушники | ЦАП, лінійний вихід | ЦАП, лінійний вихід | ЦАП, лінійний вихід | HDMI | кодек: динамік, навушники |
| USB host | 3 × USB-A | 4 × USB-A | 2 × USB-A | 4 або 1 × USB-A | USB-C | USB-C |
| PS/2 | | ✓ | ✓ | ✓ | | |
| Геймпад NES | | | ✓ | DB9 | | |
| WiFi | RM2 (і Bluetooth) | ESP-01 | ESP-01S | ESP-01 | | |
| Годинник (RTC) | ✓ | ✓ | ✓ | | | |
| Магнітофонний вхід | ✓ | ✓ | ✓ | ✓ | | |
| PSRAM | 8 MB × 2 | 8 MB | 8 MB | 8 MB | 8 MB | 8 MB |

## Коди плат

Прошивки збираються під розкладку виводів, і в імені файлу стоїть код плати [frank-sdk](https://github.com/rh1tech/frank-sdk), наприклад `m2_frank-blood_hdmi_504_1_06.uf2`.

| Код | Плата |
|---|---|
| `m2` | Розкладка FRANK M2: FRANK PGA, FRANK Mini, FRANK Oldskool |
| `m1` | Розкладка Murmulator M1 |
| `nb`, `na` | FRANK Next ревізій B і A |
| `fn` | FRANK Nano |
| `fz` | FRANK Z0 |
| `z0` | Waveshare RP2350-PiZero |
| `af` | Adafruit Fruit Jam |
| `ol` | Olimex RP2350pc |
| `pc`, `op` | Olimex PICO-PC |
| `dv` | Pimoroni Pico DV Demo Base |

У старих іменах є й кристал: `m2p2` — M2 на RP2350, `m1p1` — M1 на RP2040.

Далі в імені — відеовихід (`hdmi`, `vga`, `composite`) і частота в МГц: `504` — швидка збірка, `252` або `378` — запасна, якщо плата чи мікросхема PSRAM не встигає.
