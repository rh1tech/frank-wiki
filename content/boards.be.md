---
title: Платы
description: Які FRANK сабраць і што азначаюць коды плат у імёнах прашывак.
weight: 2
---

Актуальныя платы з дапаможнікамі, гербер-файламі, BOM і схемамі — на [frank2350.com/be-by/hardware](https://frank2350.com/be-by/hardware).

| Плата | Памер | Вылічальнік | Для чаго |
|---|---|---|---|
| [FRANK Next](https://frank2350.com/be-by/hardware/frank-next) | 99 × 54 мм, 4 слаі | RP2350B + RP2350A | Флагман: два крышталі, WiFi і Bluetooth |
| [FRANK PGA](https://frank2350.com/be-by/hardware/frank-pga) | 100 × 95 мм, 2 слаі | Pimoroni PGA2350 | Усе выхады, паяецца ўручную |
| [FRANK Mini](https://frank2350.com/be-by/hardware/frank-mini) | 85,6 × 54 мм, 4 слаі | RP2350A | Памер банкаўскай карткі, усе магчымасці |
| [FRANK Oldskool](https://frank2350.com/be-by/hardware/frank-oldskool) | 100 × 100 мм, 2 слаі | Pimoroni PGA2350 | Збіраецца па-свойму, сябруе з вывадным мантажом |
| [FRANK Nano](https://frank2350.com/be-by/hardware/frank-nano) | 42 × 35 мм, 4 слаі | RP2350A | Самы маленькі |
| [FRANK Z0](https://frank2350.com/be-by/hardware/frank-z0) | 65 × 30 мм, 4 слаі | RP2350B | Памер Raspberry Pi Zero, з кодэкам |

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
| `pc` | Olimex PICO-PC |

У старых імёнах ёсць і крышталь: `m2p2` — M2 на RP2350, `m1p1` — M1 на RP2040.

Далей у імені — відэавыхад (`hdmi`, `vga`, `composite`) і частата ў МГц: `504` — хуткая зборка, `252` або `378` — запасная, калі плата ці мікрасхема PSRAM не паспявае.
