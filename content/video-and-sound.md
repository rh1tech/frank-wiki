---
title: Video and sound
description: HDMI, DVI, VGA and composite TV, and where the sound goes.
section: using
weight: 2
---

## Video

| Output | How | Boards |
|---|---|---|
| HDMI | The RP2350's HSTX on GPIO12–19 | FRANK Next, FRANK PGA, FRANK Mini, FRANK Oldskool, FRANK Nano, FRANK Z0 |
| HDMI | PIO, on boards whose HDMI pins HSTX cannot reach | Murmulator M1, Waveshare RP2350-PiZero |
| VGA | A resistor DAC on the same pins as HDMI | FRANK PGA, FRANK Mini, FRANK Oldskool |
| Composite (TV) | One pin, GPIO30 on FRANK PGA | FRANK PGA |

- HDMI and VGA share GPIO12–19: a firmware build drives one of them. Pick the `.uf2` with `hdmi`, `vga` or `composite` in its name.
- HDMI carries sound, but some old monitors do not like the extra data. Most firmware therefore send a plain **DVI** picture until you choose HDMI as the sound output (**F12**).
- Composite needs the 504 MHz build.
- FRANK Oldskool has either HDMI or VGA fitted: for VGA, close JP3, JP4 and JP5 and fit the VGA resistor values ([its guide](https://frank2350.com/hardware/frank-oldskool)).

## Sound

| Path | Boards |
|---|---|
| Over HDMI | Every board with HDMI |
| TLV320DAC3100 codec: a speaker and headphones | FRANK Next, FRANK Z0 |
| I2S DAC (TDA1387T, or TDA1545A on Oldskool) and an LM358 line out | FRANK PGA, FRANK Mini, FRANK Oldskool |
| PWM | Murmulator boards and others without a DAC |

Most firmware have a settings menu where the sound output is chosen (HDMI, I2S, PWM).
