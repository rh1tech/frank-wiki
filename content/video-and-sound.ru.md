---
title: Видео и звук
description: HDMI, DVI, VGA и композитный ТВ-выход, и куда идёт звук.
---

## Видео

| Выход | Как | Платы |
|---|---|---|
| HDMI | HSTX RP2350 на GPIO12–19 | FRANK Next, FRANK PGA, FRANK Mini, FRANK Oldskool, FRANK Nano, FRANK Z0 |
| HDMI | PIO, на платах, где выводы HDMI недоступны HSTX | Murmulator M1, Waveshare RP2350-PiZero |
| VGA | Резистивный ЦАП на тех же выводах, что и HDMI | FRANK PGA, FRANK Mini, FRANK Oldskool |
| Композитный (ТВ) | Один вывод, GPIO30 на FRANK PGA | FRANK PGA |

- HDMI и VGA делят GPIO12–19: сборка прошивки работает с одним из них. Берите `.uf2` с `hdmi`, `vga` или `composite` в имени.
- HDMI передаёт и звук, но некоторым старым мониторам эти дополнительные данные не нравятся. Поэтому большинство прошивок выдаёт простой **DVI**, пока вы не выберете HDMI как выход звука (**F12**).
- Композитному выходу нужна сборка на 504 МГц.
- На FRANK Oldskool установлен либо HDMI, либо VGA: для VGA замкните JP3, JP4 и JP5 и поставьте резисторы номиналов для VGA ([его руководство](https://frank2350.com/ru-ru/hardware/frank-oldskool)).

## Звук

| Путь | Платы |
|---|---|
| По HDMI | Любая плата с HDMI |
| Кодек TLV320DAC3100: динамик и наушники | FRANK Next, FRANK Z0 |
| ЦАП I2S (TDA1387T или TDA1545A на Oldskool) и линейный выход на LM358 | FRANK PGA, FRANK Mini, FRANK Oldskool |
| ШИМ | Платы Murmulator и другие без ЦАП |

В большинстве прошивок есть меню настроек, где выбирается выход звука (HDMI, I2S, ШИМ).
