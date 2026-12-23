---
title: WiFi and networking
description: The ESP-01 with frank-netcard, the RM2 radio on FRANK Next, and the firmware that go online.
section: using
weight: 3
---

## ESP-01

FRANK PGA, FRANK Mini (ESP-01S) and FRANK Oldskool have a socket for an **ESP-01** WiFi module. Flash the module with [frank-netcard](https://github.com/rh1tech/frank-netcard): AT-command firmware for the ESP8266 that gives the RP2350 WiFi and TCP, TLS and UDP sockets over a UART.

On FRANK PGA the ESP-01 shares its two pins with the RS232 port: take the module out to use RS232.

## RM2 (FRANK Next)

FRANK Next has a Raspberry Pi **RM2** module (CYW43439: WiFi 4 and Bluetooth 5.2) on board, driven by its second RP2350, as on a Pico 2 W.

## Online firmware

- [frank-manul](https://github.com/rh1tech/frank-manul): a text web browser, HTTP and HTTPS over the ESP-01.
- [frank-dev](frank-dev): its network API (`fk.net` in Lua) for DNS, HTTP and sockets; `weather.lua` fetches the weather over HTTPS.
