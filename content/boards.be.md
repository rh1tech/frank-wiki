---
title: Платы
description: Які FRANK сабраць і што азначаюць коды плат у імёнах прашывак.
---

Актуальныя платы з дапаможнікамі, гербер-файламі, BOM і схемамі — на [frank2350.com/be-by/hardware](https://frank2350.com/be-by/hardware).

| Плата | Памер | Вылічальнік | Для чаго |
|---|---|---|---|
| [FRANK Next](https://frank2350.com/be-by/hardware/frank-next) | 99 × 54 мм, 4 слаі | RP2350B + RP2350A | Два працэсары, WiFi і Bluetooth |
| [FRANK PGA](https://frank2350.com/be-by/hardware/frank-pga) | 100 × 95 мм, 2 слаі | Pimoroni PGA2350 | Усе выхады; паяецца ўручную |
| [FRANK Mini](https://frank2350.com/be-by/hardware/frank-mini) | 85,6 × 54 мм, 4 слаі | RP2350A | Амаль усё тое ж памерам з банкаўскую картку |
| [FRANK Oldskool](https://frank2350.com/be-by/hardware/frank-oldskool) | 100 × 100 мм, 2 слаі | Pimoroni PGA2350 | Каб спаяць самому: буйныя дэталі, ёсць з чаго выбраць |
| [FRANK Nano](https://frank2350.com/be-by/hardware/frank-nano) | 42 × 35 мм, 4 слаі | RP2350A | Самая маленькая |
| [FRANK Z0](https://frank2350.com/be-by/hardware/frank-z0) | 65 × 30 мм, 4 слаі | RP2350B | Памерам з Raspberry Pi Zero, з гукам на дынамік або навушнікі |

## Што ёсць на кожнай плаце

| | Next | PGA | Mini | Oldskool | Nano | Z0 |
|---|---|---|---|---|---|---|
| HDMI | ✓ | ✓ | ✓ | ✓ або VGA | ✓ | mini HDMI |
| VGA | | ✓ | ✓ | ✓ або HDMI | | |
| Кампазітны (ТБ) | | ✓ | | | | |
| Гук | кодэк: дынамік, навушнікі | ЦАП, лінейны выхад | ЦАП, лінейны выхад | ЦАП, лінейны выхад | HDMI | кодэк: дынамік, навушнікі |
| USB host | 3 × USB-A | 4 × USB-A | 2 × USB-A | 4 або 1 × USB-A | USB-C | USB-C |
| PS/2 | | ✓ | ✓ | ✓ | | |
| Геймпад NES | | | ✓ | DB9 | | |
| WiFi | RM2 (і Bluetooth) | ESP-01 | ESP-01S | ESP-01 | | |
| Гадзіннік (RTC) | ✓ | ✓ | ✓ | | | |
| Магнітафонны ўваход | ✓ | ✓ | ✓ | ✓ | | |
| PSRAM | 8 MB × 2 | 8 MB | 8 MB | 8 MB | 8 MB | 8 MB |

## Коды плат

Прашыўкі збіраюцца пад раскладку вывадаў, і ў імені файла стаіць код платы [frank-sdk](https://github.com/rh1tech/frank-sdk), напрыклад `m2_frank-blood_hdmi_504_1_06.uf2`.

| Код | Плата |
|---|---|
| `m2` | Раскладка FRANK M2: FRANK PGA, FRANK Mini, FRANK Oldskool |
| `m1` | Раскладка Murmulator M1 |
| `nb`, `na` | FRANK Next рэвізій B і A |
| `fn` | FRANK Nano |
| `fz` | FRANK Z0 |
| `z0` | Waveshare RP2350-PiZero |
| `af` | Adafruit Fruit Jam |
| `ol` | Olimex RP2350pc |
| `pc`, `op` | Olimex PICO-PC |
| `dv` | Pimoroni Pico DV Demo Base |

У старых імёнах ёсць і крышталь: `m2p2` — M2 на RP2350, `m1p1` — M1 на RP2040.

Далей у імені — відэавыхад (`hdmi`, `vga`, `composite`) і частата ў МГц: `504` — хуткая зборка, `252` або `378` — запасная, калі плата ці мікрасхема PSRAM не паспявае.
