---
title: WiFi и сеть
description: ESP-01 с frank-netcard, радиомодуль RM2 на FRANK Next и прошивки, которые выходят в сеть.
---

## ESP-01

На FRANK PGA, FRANK Mini (ESP-01S) и FRANK Oldskool есть гнездо для модуля WiFi **ESP-01**. Прошейте модуль [frank-netcard](https://github.com/rh1tech/frank-netcard): это прошивка AT-модема для ESP8266, которая даёт RP2350 WiFi и сокеты TCP, TLS и UDP по UART.

На FRANK PGA у ESP-01 и порта RS232 общие выводы: чтобы работал RS232, выньте модуль.

## RM2 (FRANK Next)

На FRANK Next установлен модуль Raspberry Pi **RM2** (CYW43439: WiFi 4 и Bluetooth 5.2), им управляет второй RP2350 — как на Pico 2 W.

## Прошивки с сетью

- [frank-manul](https://github.com/rh1tech/frank-manul): текстовый веб-браузер, HTTP и HTTPS через ESP-01.
- [frank-dev](frank-dev): сетевой API (`fk.net` в Lua) для DNS, HTTP и сокетов; `weather.lua` получает погоду по HTTPS.
