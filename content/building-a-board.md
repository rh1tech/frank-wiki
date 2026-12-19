---
title: Building a board
description: Ordering the PCBs, soldering by hand or having it assembled, and the first power-up.
section: start
weight: 3
---

Every board's page on [frank2350.com/hardware](https://frank2350.com/hardware) has its gerbers, the bill of materials, the schematics and an assembly drawing. This page is what they have in common.

## Order the PCBs

- Upload the gerbers `.zip` from the board's page to a PCB maker. They are made for JLCPCB's standard rules.
- **Two-layer boards** (FRANK PGA, FRANK Oldskool): the standard options are fine.
- **Four-layer boards** (FRANK Next, FRANK Mini, FRANK Nano, FRANK Z0): pick the impedance-controlled stackup the board's guide names (FRANK Z0: JLC04161H-2116), for the HDMI pairs.

## By hand or assembled

| Board | Build it |
|---|---|
| FRANK PGA | By hand: two layers, 0805 parts, the RP2350B on a socketed Pimoroni PGA2350 module |
| FRANK Oldskool | By hand: two layers, each passive takes 0805, 1206 or a through-hole part |
| FRANK Mini, FRANK Nano, FRANK Z0, FRANK Next | Assembled by the PCB maker: an RP2350 in QFN, 0402 parts; the big through-hole connectors can be fitted by hand afterwards |

## The order of work

1. The smallest parts and the ICs first: regulators, the USB hub and multiplexer, level shifters, the DAC.
2. Then the passives, then the connectors; the tall ones (VGA, DB9, stacked USB, audio jacks) last.
3. Check the board against the assembly drawing: diodes, polarised capacitors, ICs' pin 1.

## The first power-up

1. Before you fit the compute module (PGA2350) or connect a display, power the board from USB and measure the **3.3 V** and **5 V** test points.
2. Fit the module, observing pin 1.
3. Flash a firmware ([Flashing firmware](flashing)). [frank-test](https://github.com/rh1tech/frank-test) is a good first one: it finds out which board it runs on and tests what the board has.

> [!WARNING]
> A linear 3.3 V regulator (AMS1117 on FRANK Oldskool) runs warm. If it is hot, look for a short on the 3.3 V rail before going further.
