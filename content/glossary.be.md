---
title: Слоўнік
description: RP2350, PSRAM, HSTX, PIO, BOOTSEL, UF2 і іншыя словы FRANK.
weight: 10
---

| Слова | Што азначае |
|---|---|
| RP2350 | Мікракантролер Raspberry Pi, на якім працуюць усе актуальныя платы FRANK: два ядры Cortex-M33, тут да 504 МГц. У **RP2350A** 30 GPIO, у **RP2350B** — 48. |
| RP2040 | Яго папярэднік (мікрасхема Pico); старыя платы Murmulator. |
| PGA2350 | Модуль Pimoroni з RP2350B, 16 МБ флэш-памяці і 8 МБ PSRAM на матрыцы вывадаў; стаіць у панэльцы на FRANK PGA і FRANK Oldskool. |
| PSRAM | 8 МБ дадатковай памяці побач з мікрасхемай; яна патрэбная большасці эмулятараў і портаў гульняў. |
| HSTX | Хуткасны паслядоўны выхад RP2350, на ім працуе HDMI. |
| PIO | Праграмуемыя блокі ўводу-вываду RP2350: відэа, PS/2, PIO-USB, I2S. |
| PIO-USB | Порт USB host, зроблены на PIO (FRANK Nano, FRANK Z0). |
| BOOTSEL | Рэжым загрузнага ПЗП з USB-дыскам для прашыўкі: утрымлівайце BOOT пры падключэнні USB. |
| UF2 | Фармат файла прашыўкі: капіруецца на дыск BOOTSEL або загружаецца `picotool`. |
| M1, M2 | Раскладкі вывадаў Murmulator; M2 агульная ў FRANK PGA, Mini і Oldskool. Гл. [Коды плат](boards#коды-плат). |
| MURR | SDK, на якім збіраюцца прашыўкі (раней frank-sdk): гл. [SDK](sdk). |
| Kickstart | [frank-kickstart](https://github.com/rh1tech/frank-kickstart), загрузчык прашывак з карткі SD. |
