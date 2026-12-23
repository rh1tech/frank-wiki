---
title: WiFi і сетка
description: ESP-01 з frank-netcard, радыёмодуль RM2 на FRANK Next і прашыўкі, якія выходзяць у сетку.
---

## ESP-01

На FRANK PGA, FRANK Mini (ESP-01S) і FRANK Oldskool ёсць гняздо для модуля WiFi **ESP-01**. Прашыйце модуль [frank-netcard](https://github.com/rh1tech/frank-netcard): гэта прашыўка AT-мадэма для ESP8266, якая дае RP2350 WiFi і сокеты TCP, TLS і UDP праз UART.

На FRANK PGA у ESP-01 і порта RS232 агульныя вывады: каб працаваў RS232, выміце модуль.

## RM2 (FRANK Next)

На FRANK Next усталяваны модуль Raspberry Pi **RM2** (CYW43439: WiFi 4 і Bluetooth 5.2), ім кіруе другі RP2350 — як на Pico 2 W.

## Прашыўкі з сеткай

- [frank-manul](https://github.com/rh1tech/frank-manul): тэкставы вэб-браўзер, HTTP і HTTPS праз ESP-01.
- [frank-dev](frank-dev): сеткавы API (`fk.net` у Lua) для DNS, HTTP і сокетаў; `weather.lua` атрымлівае надвор'е праз HTTPS.
