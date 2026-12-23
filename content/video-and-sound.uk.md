---
title: Відео і звук
description: HDMI, DVI, VGA і композитний ТБ-вихід, і куди йде звук.
---

## Відео

| Вихід | Як | Плати |
|---|---|---|
| HDMI | HSTX RP2350 на GPIO12–19 | FRANK Next, FRANK PGA, FRANK Mini, FRANK Oldskool, FRANK Nano, FRANK Z0 |
| HDMI | PIO, на платах, де виводи HDMI недосяжні для HSTX | Murmulator M1, Waveshare RP2350-PiZero |
| VGA | Резистивний ЦАП на тих самих виводах, що й HDMI | FRANK PGA, FRANK Mini, FRANK Oldskool |
| Композитний (ТБ) | Один вивід, GPIO30 на FRANK PGA | FRANK PGA |

- HDMI і VGA ділять GPIO12–19: збірка прошивки працює з одним із них. Беріть `.uf2` з `hdmi`, `vga` або `composite` в імені.
- HDMI передає і звук, але деяким старим моніторам ці додаткові дані не до вподоби. Тому більшість прошивок видає простий **DVI**, поки ви не оберете HDMI як вихід звуку (**F12**).
- Композитному виходу потрібна збірка на 504 МГц.
- На FRANK Oldskool встановлено або HDMI, або VGA: для VGA замкніть JP3, JP4 і JP5 і поставте резистори номіналів для VGA ([його посібник](https://frank2350.com/uk-ua/hardware/frank-oldskool)).

## Звук

| Шлях | Плати |
|---|---|
| Через HDMI | Будь-яка плата з HDMI |
| Кодек TLV320DAC3100: динамік і навушники | FRANK Next, FRANK Z0 |
| ЦАП I2S (TDA1387T або TDA1545A на Oldskool) і лінійний вихід на LM358 | FRANK PGA, FRANK Mini, FRANK Oldskool |
| ШІМ | Плати Murmulator та інші без ЦАП |

У більшості прошивок є меню налаштувань, де обирається вихід звуку (HDMI, I2S, ШІМ).
