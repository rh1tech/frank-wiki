---
title: Відэа і гук
description: HDMI, DVI, VGA і кампазітны ТБ-выхад, і куды ідзе гук.
---

## Відэа

| Выхад | Як | Платы |
|---|---|---|
| HDMI | HSTX RP2350 на GPIO12–19 | FRANK Next, FRANK PGA, FRANK Mini, FRANK Oldskool, FRANK Nano, FRANK Z0 |
| HDMI | PIO, на платах, дзе вывады HDMI недасяжныя для HSTX | Murmulator M1, Waveshare RP2350-PiZero |
| VGA | Рэзістыўны ЛАП на тых самых вывадах, што і HDMI | FRANK PGA, FRANK Mini, FRANK Oldskool |
| Кампазітны (ТБ) | Адзін вывад, GPIO30 на FRANK PGA | FRANK PGA |

- HDMI і VGA дзеляць GPIO12–19: зборка прашыўкі працуе з адным з іх. Бярыце `.uf2` з `hdmi`, `vga` або `composite` у імені.
- HDMI перадае і гук, але некаторым старым маніторам гэтыя дадатковыя даныя не падабаюцца. Таму большасць прашывак выдае просты **DVI**, пакуль вы не выберыце HDMI як выхад гуку (**F12**).
- Кампазітнаму выхаду патрэбная зборка на 504 МГц.
- На FRANK Oldskool усталяваны альбо HDMI, альбо VGA: для VGA замкніце JP3, JP4 і JP5 і пастаўце рэзістары наміналаў для VGA ([яго дапаможнік](https://frank2350.com/be-by/hardware/frank-oldskool)).

## Гук

| Шлях | Платы |
|---|---|
| Праз HDMI | Любая плата з HDMI |
| Кодэк TLV320DAC3100: дынамік і навушнікі | FRANK Next, FRANK Z0 |
| ЛАП I2S (TDA1387T або TDA1545A на Oldskool) і лінейны выхад на LM358 | FRANK PGA, FRANK Mini, FRANK Oldskool |
| ШІМ | Платы Murmulator і іншыя без ЛАП |

У большасці прашывак ёсць меню наладаў, дзе выбіраецца выхад гуку (HDMI, I2S, ШІМ).
