---
title: Речник
description: RP2350, PSRAM, HSTX, PIO, BOOTSEL, UF2 и останалите думи около FRANK.
---

| Дума | Какво означава |
|---|---|
| RP2350 | Микроконтролерът на Raspberry Pi, с който работят всички актуални платки FRANK: две ядра Cortex-M33, тук до 504 MHz. **RP2350A** има 30 GPIO, **RP2350B** – 48. |
| RP2040 | Предшественикът му (чипът на Pico); по-стари платки Murmulator. |
| PGA2350 | Модул на Pimoroni с RP2350B, 16 MB флаш памет и 8 MB PSRAM с решетка от крачета; при FRANK PGA и FRANK Oldskool се поставя в гнездо. |
| PSRAM | 8 MB допълнителна RAM до чипа; нужна е на повечето емулатори и портове на игри. |
| HSTX | Високоскоростният сериен изход на RP2350, който управлява HDMI. |
| PIO | Програмируемите входно-изходни блокове на RP2350: видео, PS/2, PIO-USB, I2S. |
| PIO-USB | USB хост порт, направен с PIO (FRANK Nano, FRANK Z0). |
| BOOTSEL | Режимът на boot ROM, в който платката се вижда като USB устройство за записване: задръжте BOOT, докато включвате USB. |
| UF2 | Файловият формат на фърмуера: копира се на устройството BOOTSEL или се зарежда с `picotool`. |
| M1, M2 | Разпределенията на изводите на Murmulator; M2 е общото за FRANK PGA, Mini и Oldskool. Вижте [кодовете на платките](boards#board-codes). |
| MURR | SDK, върху който се изгражда фърмуерът (преди беше frank-sdk): вижте [SDK](sdk). |
| Kickstart | [frank-kickstart](https://github.com/rh1tech/frank-kickstart), програма за стартиране на фърмуер от SD картата. |
