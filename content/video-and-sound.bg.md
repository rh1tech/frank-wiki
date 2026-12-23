---
title: Видео и звук
description: HDMI, DVI, VGA и композитен ТВ изход и откъде излиза звукът.
---

## Видео

| Изход | Как | Платки |
|---|---|---|
| HDMI | HSTX на RP2350, на GPIO12–19 | FRANK Next, FRANK PGA, FRANK Mini, FRANK Oldskool, FRANK Nano, FRANK Z0 |
| HDMI | PIO, на платки, до чиито HDMI изводи HSTX не достига | Murmulator M1, Waveshare RP2350-PiZero |
| VGA | Резисторен ЦАП на същите изводи като HDMI | FRANK PGA, FRANK Mini, FRANK Oldskool |
| Композитен (ТВ) | Един извод, GPIO30 на FRANK PGA | FRANK PGA |

- HDMI и VGA споделят GPIO12–19: една версия на фърмуера управлява едното от двете. Изберете `.uf2` файла с `hdmi`, `vga` или `composite` в името.
- HDMI пренася и звук, но някои стари монитори не понасят тези допълнителни данни. Затова повечето фърмуери подават обикновен **DVI**, докато не изберете HDMI за изход на звука (**F12**).
- Композитният изход иска версията за 504 MHz.
- На FRANK Oldskool се монтира или HDMI, или VGA: за VGA затворете JP3, JP4 и JP5 и сложете резисторите за VGA ([ръководството ѝ](https://frank2350.com/bg-bg/hardware/frank-oldskool)).

## Звук

| Път | Платки |
|---|---|
| По HDMI | Всяка платка с HDMI |
| Кодек TLV320DAC3100: високоговорител и слушалки | FRANK Next, FRANK Z0 |
| I2S ЦАП (TDA1387T, а на Oldskool – TDA1545A) и линеен изход с LM358 | FRANK PGA, FRANK Mini, FRANK Oldskool |
| PWM | Платките Murmulator и други без ЦАП |

Повечето фърмуери имат меню с настройки, в което се избира звуковият изход (HDMI, I2S, PWM).
