---
title: WiFi и мрежа
description: ESP-01 с frank-netcard, радиото RM2 на FRANK Next и фърмуерът, който излиза в мрежата.
---

## ESP-01

FRANK PGA, FRANK Mini (ESP-01S) и FRANK Oldskool имат гнездо за WiFi модул **ESP-01**. Запишете в модула [frank-netcard](https://github.com/rh1tech/frank-netcard): фърмуер за ESP8266 с AT команди, който дава на RP2350 WiFi и TCP, TLS и UDP сокети през UART.

На FRANK PGA модулът ESP-01 дели двата си извода с порта RS232: извадете го, за да работи RS232.

## RM2 (FRANK Next)

FRANK Next има на платката модул Raspberry Pi **RM2** (CYW43439: WiFi 4 и Bluetooth 5.2), управляван от втория му RP2350, както при Pico 2 W.

## Фърмуер за мрежата

- [frank-manul](https://github.com/rh1tech/frank-manul): текстов уеб браузър, HTTP и HTTPS през ESP-01.
- [frank-dev](frank-dev): неговият мрежов API (`fk.net` в Lua) за DNS, HTTP и сокети; `weather.lua` взема времето през HTTPS.
