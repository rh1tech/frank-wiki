---
title: Entwicklungskonsole und Prüfstandswerkzeuge
source: 9e6a2055dd2a
---

In der Entwicklungsvariante (`./build.sh M2`) dient der USB-Port der Platine als
serielle Konsole (USB CDC). Sie spricht das Protokoll von frank-sdk, daher
arbeiten die Prüfstandswerkzeuge ohne Tastendruck: Rahmen beginnen mit `~` und
enden mit `~`.

| Rahmen | |
|---|---|
| `~BOOT~` | Neustart in den USB-Bootloader (BOOTSEL); `flash.sh` sendet ihn, danach `picotool load -x` |
| `~RST~` | Neustart |
| `~C help~` | die Befehle auflisten |
| `~C name args~` | einen Befehl ausführen; seine Ausgabe endet mit `OK name` |

In der Release-Variante (`-uart`) liegt die Konsole stattdessen auf dem UART, und
der USB-Port nimmt Tastaturen und Mäuse.

## Befehle

| Befehl | |
|---|---|
| `screen` | der Textbildschirm als UTF-8-Text, zwischen `SCREEN WxH` und `END SCREEN` |
| `key NAME...` | gedrückte Tasten: `enter esc tab f1`..`f12 up down left right`, `c-s` (Strg), `a-x` (Alt), `s-up` (Umschalt), `w-f12` (Win: Setup), ein Buchstabe |
| `type TEXT` | getippter Text (UTF-8; `\r` ist Enter, `\t` Tab); Zeilen werden bei etwa 60 Zeichen abgeschnitten. Getippte Tasten kommen einzeln in die Warteschlange der gehaltenen Tasten (60 ms gedrückt, 40 ms dazwischen), wie mit Fingern, für Programme, die gehaltene Tasten abfragen (Emulatoren) |
| `put PATH SIZE` | eine Datei auf die Karte: danach SIZE Rohbytes, ein `+` von der Platine nach je 512 (`tools/upload.py`); der Pfad darf Leerzeichen enthalten (die Größe ist das letzte Wort) |
| `get PATH` | eine Datei von der Karte als Hex-Zeilen (`tools/download.py`) |
| `mode 640 \| 800` | die Auflösung |
| `gfx` | der Grafikmodus und PSRAM-Zeilen, die nicht rechtzeitig fertig waren |
| `net` | das Netzwerkmodul, Wi-Fi, die Adresse, die Verbindungsgeschwindigkeit |
| `crash [fault\|panic]` | ein absichtlicher Absturz: der blaue Bildschirm, danach startet die Platine neu |
| `keys` | die Tastatur, soweit der Eingabetreiber sie kennt (USB, PS/2 nachdem sie etwas gesendet hat, oder keine), die letzten Ereignisse |
| `prog` | das laufende Programm: die Adressen seines Codes (für `add-symbol-file` in gdb), der von ihm belegte Stack, wofür die Zeit des Laders verbraucht wurde, die Ticks des Wächters (und wie viele davon in den eigenen Code des Programms fielen) |
| `bootinfo`, `mem` | aus frank-sdk: warum die Platine zuletzt neu gestartet ist (Absturz, Watchdog), die Heaps |
| `sd`, `usb [eject]` | aus frank-sdk: die Karte; der USB-Stick (Laufwerk `D:`, nur in der Release-Variante): Zustand, freier Platz, Wurzel oder Auswerfen |

## Werkzeuge

| | |
|---|---|
| `./flash.sh PGA [image.uf2]` | die in `~/.config/frank/bench.yaml` genannte Platine flashen: `~BOOT~`, dann picotool anhand der Seriennummer |
| `tools/ui.py STEP...` | die Platine nach Skript bedienen: `k:NAMES` Tasten, `t:TEXT` Text, `w:SECONDS` warten, `s` den Bildschirm ausgeben, `p:FILE.png` ein HDMI-Bild aufnehmen (braucht ein Aufnahmegerät) |
| `tools/upload.py FILE /PATH PORT` | eine Datei auf die Karte |
| `tools/uploaddir.py DIR /PATH PORT [--skip NAME]` | einen Verzeichnisbaum auf die Karte |
| `tools/download.py /PATH FILE PORT` | eine Datei von der Karte |
| `tools/card.sh [PORT]` | die Kartendateien (`tools/sdcard.sh` sammelt sie in `sdcard/`) auf die Karte |
| `tools/fkcc` | ein Programm auf dem PC bauen ([Programme schreiben](writing-programs)) |
| `tools/gcc295/build.sh` | `cc1.elf` bauen, den Compiler von gcc 2.95.3 für die Karte |
| `tools/gcc295/parser.sh` | den C-Parser von gcc aus `c-parse.in` neu erzeugen (bison 1.875, in einem Container) |
| `tests/fkas/compare.sh FKAS FILE.s...` | fkas gegen GNU as am Assembler von gcc 2.95 |

## Debuggen über SWD

Ein Debug Probe an den SWD-Pins der Platine und openocd (`interface/cmsis-dap.cfg`,
`target/rp2350.cfg`) lassen in eine hängende Platine hineinsehen. Anhalten, lesen
und fortsetzen in einer Sitzung, damit kein Kern angehalten bleibt:

```
openocd -f interface/cmsis-dap.cfg -f target/rp2350.cfg -c init \
    -c "targets rp2350.cm0" -c halt -c "reg pc" -c "reg lr" \
    -c "targets rp2350.cm1" -c halt -c "reg pc" -c resume -c exit
```

Für ein Programm nennt `prog` die Adresse seines Codes; dann kennt gdb mit
`add-symbol-file prog.elf -s .text ADDR` seine Funktionen. Eine gdb-Sitzung muss
damit enden, die Haltepunkte zu löschen und den Kern weiterlaufen zu lassen
(`delete`, `detach`); ein angehalten gelassener Kern hält Bild und Konsole an, und
der Hängewächter von frank-sdk startet die Platine neu.
