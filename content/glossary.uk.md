---
title: Словник
description: RP2350, PSRAM, HSTX, PIO, BOOTSEL, UF2 та інші слова FRANK.
weight: 10
---

| Слово | Що означає |
|---|---|
| RP2350 | Мікроконтролер Raspberry Pi, на якому працюють усі актуальні плати FRANK: два ядра Cortex-M33, тут до 504 МГц. У **RP2350A** 30 GPIO, у **RP2350B** — 48. |
| RP2040 | Його попередник (мікросхема Pico); старі плати Murmulator. |
| PGA2350 | Модуль Pimoroni з RP2350B, 16 МБ флеш-пам'яті і 8 МБ PSRAM на матриці виводів; стоїть у панельці на FRANK PGA і FRANK Oldskool. |
| PSRAM | 8 МБ додаткової пам'яті поруч із мікросхемою; вона потрібна більшості емуляторів і портів ігор. |
| HSTX | Швидкісний послідовний вихід RP2350, на ньому працює HDMI. |
| PIO | Програмовані блоки введення-виведення RP2350: відео, PS/2, PIO-USB, I2S. |
| PIO-USB | Порт USB host, зроблений на PIO (FRANK Nano, FRANK Z0). |
| BOOTSEL | Режим завантажувального ПЗП з USB-диском для прошивки: утримуйте BOOT під час підключення USB. |
| UF2 | Формат файлу прошивки: копіюється на диск BOOTSEL або завантажується `picotool`. |
| M1, M2 | Розкладки виводів Murmulator; M2 спільна у FRANK PGA, Mini й Oldskool. Див. [Коди плат](boards#коди-плат). |
| MURR | SDK, на якому збираються прошивки (раніше frank-sdk): див. [SDK](sdk). |
| Kickstart | [frank-kickstart](https://github.com/rh1tech/frank-kickstart), завантажувач прошивок з картки SD. |
