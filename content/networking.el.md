---
title: WiFi και δίκτυο
description: Το ESP-01 με frank-netcard, ο πομποδέκτης RM2 στο FRANK Next και τα firmware που βγαίνουν στο διαδίκτυο.
---

## ESP-01

Τα FRANK PGA, FRANK Mini (ESP-01S) και FRANK Oldskool έχουν υποδοχή για μονάδα WiFi **ESP-01**. Γράψτε στη μονάδα το [frank-netcard](https://github.com/rh1tech/frank-netcard): firmware εντολών AT για το ESP8266, που δίνει στο RP2350 WiFi και υποδοχές TCP, TLS και UDP μέσω UART.

Στο FRANK PGA το ESP-01 μοιράζεται τους δύο ακροδέκτες του με τη θύρα RS232: βγάλτε τη μονάδα για να δουλέψει το RS232.

## RM2 (FRANK Next)

Το FRANK Next έχει πάνω του μονάδα Raspberry Pi **RM2** (CYW43439: WiFi 4 και Bluetooth 5.2), που την οδηγεί το δεύτερο RP2350, όπως σε ένα Pico 2 W.

## Firmware με σύνδεση στο διαδίκτυο

- [frank-manul](https://github.com/rh1tech/frank-manul): περιηγητής ιστού κειμένου, HTTP και HTTPS μέσω του ESP-01.
- [frank-dev](frank-dev): το API δικτύου του (`fk.net` στη Lua) για DNS, HTTP και sockets· το `weather.lua` φέρνει τον καιρό μέσω HTTPS.
