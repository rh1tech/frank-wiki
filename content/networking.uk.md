---
title: WiFi і мережа
description: ESP-01 з frank-netcard, радіомодуль RM2 на FRANK Next і прошивки, що виходять у мережу.
---

## ESP-01

На FRANK PGA, FRANK Mini (ESP-01S) і FRANK Oldskool є гніздо для модуля WiFi **ESP-01**. Прошийте модуль [frank-netcard](https://github.com/rh1tech/frank-netcard): це прошивка AT-модема для ESP8266, яка дає RP2350 WiFi і сокети TCP, TLS та UDP через UART.

На FRANK PGA модуль ESP-01 і порт RS232 мають спільні виводи: щоб працював RS232, вийміть модуль.

## RM2 (FRANK Next)

На FRANK Next встановлено модуль Raspberry Pi **RM2** (CYW43439: WiFi 4 і Bluetooth 5.2), ним керує другий RP2350 — як на Pico 2 W.

## Прошивки з мережею

- [frank-manul](https://github.com/rh1tech/frank-manul): текстовий веббраузер, HTTP і HTTPS через ESP-01.
- [frank-dev](frank-dev): мережевий API (`fk.net` у Lua) для DNS, HTTP і сокетів; `weather.lua` отримує погоду через HTTPS.
