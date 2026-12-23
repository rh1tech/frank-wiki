---
title: WLAN und Netzwerk
description: Das ESP-01 mit frank-netcard, das RM2-Funkmodul auf FRANK Next und die Firmware, die online geht.
---

## ESP-01

FRANK PGA, FRANK Mini (ESP-01S) und FRANK Oldskool haben einen Sockel für ein **ESP-01**-WLAN-Modul. Flashe das Modul mit [frank-netcard](https://github.com/rh1tech/frank-netcard): AT-Befehls-Firmware für den ESP8266, die dem RP2350 WLAN und TCP-, TLS- und UDP-Sockets über einen UART gibt.

Auf FRANK PGA teilt sich das ESP-01 seine zwei Pins mit dem RS232-Anschluss: Zieh das Modul heraus, wenn du RS232 brauchst.

## RM2 (FRANK Next)

FRANK Next hat ein Raspberry-Pi-**RM2**-Modul (CYW43439: WLAN 4 und Bluetooth 5.2) auf der Platine, betrieben von seinem zweiten RP2350, wie auf einem Pico 2 W.

## Firmware mit Netzwerk

- [frank-manul](https://github.com/rh1tech/frank-manul): ein Text-Webbrowser, HTTP und HTTPS über das ESP-01.
- [frank-dev](frank-dev): seine Netzwerk-API (`fk.net` in Lua) für DNS, HTTP und Sockets; `weather.lua` holt das Wetter über HTTPS.
