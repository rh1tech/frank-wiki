---
title: Словарь
description: RP2350, PSRAM, HSTX, PIO, BOOTSEL, UF2 и другие слова FRANK.
weight: 10
---

| Слово | Что значит |
|---|---|
| RP2350 | Микроконтроллер Raspberry Pi, на котором работают все актуальные платы FRANK: два ядра Cortex-M33, здесь до 504 МГц. У **RP2350A** 30 GPIO, у **RP2350B** — 48. |
| RP2040 | Его предшественник (микросхема Pico); старые платы Murmulator. |
| PGA2350 | Модуль Pimoroni с RP2350B, 16 МБ флеш-памяти и 8 МБ PSRAM на матрице выводов; стоит в панельке на FRANK PGA и FRANK Oldskool. |
| PSRAM | 8 МБ дополнительной памяти рядом с микросхемой; она нужна большинству эмуляторов и портов игр. |
| HSTX | Высокоскоростной последовательный выход RP2350, на нём работает HDMI. |
| PIO | Программируемые блоки ввода-вывода RP2350: видео, PS/2, PIO-USB, I2S. |
| PIO-USB | Порт USB host, сделанный на PIO (FRANK Nano, FRANK Z0). |
| BOOTSEL | Режим загрузочного ПЗУ с USB-диском для прошивки: удерживайте BOOT при подключении USB. |
| UF2 | Формат файла прошивки: копируется на диск BOOTSEL или загружается `picotool`. |
| M1, M2 | Раскладки выводов Murmulator; M2 общая у FRANK PGA, Mini и Oldskool. См. [Коды плат](boards#коды-плат). |
| MURR | SDK, на котором собираются прошивки (раньше frank-sdk): см. [SDK](sdk). |
| Kickstart | [frank-kickstart](https://github.com/rh1tech/frank-kickstart), загрузчик прошивок с карты SD. |
