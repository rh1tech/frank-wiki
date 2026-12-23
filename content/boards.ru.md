---
title: Платы
description: Какой FRANK собрать и что значат коды плат в именах прошивок.
---

Актуальные платы с руководствами, гербер-файлами, BOM и схемами — на [frank2350.com/ru-ru/hardware](https://frank2350.com/ru-ru/hardware).

| Плата | Размер | Вычислитель | Для чего |
|---|---|---|---|
| [FRANK Next](https://frank2350.com/ru-ru/hardware/frank-next) | 99 × 54 мм, 4 слоя | RP2350B + RP2350A | Два процессора, WiFi и Bluetooth |
| [FRANK PGA](https://frank2350.com/ru-ru/hardware/frank-pga) | 100 × 95 мм, 2 слоя | Pimoroni PGA2350 | Все выходы; паяется вручную |
| [FRANK Mini](https://frank2350.com/ru-ru/hardware/frank-mini) | 85,6 × 54 мм, 4 слоя | RP2350A | Почти всё то же размером с банковскую карту |
| [FRANK Oldskool](https://frank2350.com/ru-ru/hardware/frank-oldskool) | 100 × 100 мм, 2 слоя | Pimoroni PGA2350 | Чтобы спаять самому: крупные детали, есть из чего выбрать |
| [FRANK Nano](https://frank2350.com/ru-ru/hardware/frank-nano) | 42 × 35 мм, 4 слоя | RP2350A | Самая маленькая |
| [FRANK Z0](https://frank2350.com/ru-ru/hardware/frank-z0) | 65 × 30 мм, 4 слоя | RP2350B | Размером с Raspberry Pi Zero, со звуком на динамик или наушники |

## Что есть на каждой плате

| | Next | PGA | Mini | Oldskool | Nano | Z0 |
|---|---|---|---|---|---|---|
| HDMI | ✓ | ✓ | ✓ | ✓ или VGA | ✓ | mini HDMI |
| VGA | | ✓ | ✓ | ✓ или HDMI | | |
| Композитный (ТВ) | | ✓ | | | | |
| Звук | кодек: динамик, наушники | ЦАП, линейный выход | ЦАП, линейный выход | ЦАП, линейный выход | HDMI | кодек: динамик, наушники |
| USB host | 3 × USB-A | 4 × USB-A | 2 × USB-A | 4 или 1 × USB-A | USB-C | USB-C |
| PS/2 | | ✓ | ✓ | ✓ | | |
| Геймпад NES | | | ✓ | DB9 | | |
| WiFi | RM2 (и Bluetooth) | ESP-01 | ESP-01S | ESP-01 | | |
| Часы (RTC) | ✓ | ✓ | ✓ | | | |
| Магнитофонный вход | ✓ | ✓ | ✓ | ✓ | | |
| PSRAM | 8 MB × 2 | 8 MB | 8 MB | 8 MB | 8 MB | 8 MB |

## Коды плат

Прошивки собираются под раскладку выводов, и в имени файла стоит код платы [frank-sdk](https://github.com/rh1tech/frank-sdk), например `m2_frank-blood_hdmi_504_1_06.uf2`.

| Код | Плата |
|---|---|
| `m2` | Раскладка FRANK M2: FRANK PGA, FRANK Mini, FRANK Oldskool |
| `m1` | Раскладка Murmulator M1 |
| `nb`, `na` | FRANK Next ревизии B и A |
| `fn` | FRANK Nano |
| `fz` | FRANK Z0 |
| `z0` | Waveshare RP2350-PiZero |
| `af` | Adafruit Fruit Jam |
| `ol` | Olimex RP2350pc |
| `pc`, `op` | Olimex PICO-PC |
| `dv` | Pimoroni Pico DV Demo Base |

В старых именах есть и кристалл: `m2p2` — M2 на RP2350, `m1p1` — M1 на RP2040.

Дальше в имени — видеовыход (`hdmi`, `vga`, `composite`) и частота в МГц: `504` — быстрая сборка, `252` или `378` — запасная, если плата или микросхема PSRAM не успевает.
