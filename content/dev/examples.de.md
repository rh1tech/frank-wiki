---
title: Beispiele
source: 1c8742787f4c
---

Programme zum Lesen und zum Ausführen auf der Platine, jedes mit seinem ganzen Quelltext.

| Programm | Was es zeigt |
|---|---|
| [`hello.c`](dev/examples/hello-c) | Die C-Bibliothek und Lua: printf, UTF-8, 64-Bit-Zahlen, Dateien, die Uhr. |
| [`fkdemo.c`](dev/examples/fkdemo-c) | Der Textbildschirm und die Tasten von `<fk.h>`. |
| [`gfx.c`](dev/examples/gfx-c) | Alle Grafikmodi nacheinander. |
| [`gfx.lua`](dev/examples/gfx-lua) | Alle Grafikmodi nacheinander, aus Lua. |
| [`devices.c`](dev/examples/devices-c) | Uhr, Gamepads, Maus, Piepser, die Erweiterungsleiste: GPIO, PWM, I2C, SPI. |
| [`net.c`](dev/examples/net-c) | Wi-Fi-Status, DNS, eine Seite über HTTP, ein TCP-Socket von Hand. |
| [`threads.c`](dev/examples/threads-c) | Drei Threads zählen jeder in seinem Tempo, während main auf eine Taste wartet. |
| [`music.c`](dev/examples/music-c) | MP3, FLAC, WAV oder MOD im Hintergrund, ein Effekt darüber. |
| [`demos/fire.c`](dev/examples/demos-fire-c) | Ein Feuer aus der Demoszene, 320x240 in 256 Farben. |
| [`demos/plasma.c`](dev/examples/demos-plasma-c) | Überlagerte Sinuswellen mit Palettenrotation. |
| [`demos/stars.c`](dev/examples/demos-stars-c) | Flug durch 900 Sterne bei 640x480. |
| [`demos/rotozoom.c`](dev/examples/demos-rotozoom-c) | Ein Bild dreht und skaliert sich und kräuselt sich wie Wasser. |
| [`demos/mode7.c`](dev/examples/demos-mode7-c) | Ein perspektivischer Boden, der sich dreht. |
| [`demos/road.c`](dev/examples/demos-road-c) | Eine Rennstrecke mit Kurven und Streifen. |
| [`games/tetris.c`](dev/examples/games-tetris-c) | Fallende Blöcke im Textmodus, mit Levels und Ton. |
| [`games/snake.c`](dev/examples/games-snake-c) | Eine Schlange wächst an Äpfeln und wird schneller. |
| [`games/breakout.c`](dev/examples/games-breakout-c) | Schläger, Ball und farbige Steine bei 320x240 mit zwei Puffern. |
| [`lua/life.lua`](dev/examples/lua-life-lua) | Conways Spiel des Lebens. |
| [`utils/hexdump.c`](dev/examples/utils-hexdump-c) | Eine Datei in Hex, bildschirmweise. |
| [`bbcbasic/mandel.bas`](dev/examples/bbcbasic-mandel-bas) | Die Mandelbrot-Menge in BBC BASIC. |

Alles hier läuft auf der Platine, wie es ist: Enter auf der Datei im
Dateimanager, `run FILE [args]` in der Befehlszeile oder Strg+F9 in der IDE.
C-Quelltexte kompiliert TinyCC auf der Platine in Sekundenbruchteilen;
Lua-Skripte laufen in Lua 5.4. `tools/sdcard.sh` legt sie alle in
`sdcard/frankdev`, zum Kopieren auf die Karte (`tools/card.sh` lädt sie hoch).

## Weitere Sprachen (`/frankdev/<lang>`)

`hello`, `gfx` (Grafik über die API der Platine), `bench` (das Sieb, mit dem die
Sprachen verglichen werden) und `error` (ein Fehler, zu dem die IDE springt) für
jede: `bbcbasic/` (mit `mandel`, `lines`, `sys`, `deep`, `sound`), `python/`,
`js/`, `lisp/`, `pascal/` (`graph.pas`: BGI), `forth/`, `wren/`, `perl/`
(`modules.pl`: eigene Perl-Module), `tcl/`, `berry/`, `scheme/`, `asm/`,
`java/` (`Stars`, `Bench`, `Oops`; ihre Klassen entstehen auf dem PC mit
`java/build.sh`) ([Sprachen](dev/languages)).

## Spiele (`/frankdev/games`)

Ein Spiel aus einer Datei liegt hier als Quelltext; ein großes als `.elf`, mit
dem Quelltext in `/frankdev/src/NAME`.

| | |
|---|---|
| `tetris.c` | Fallende Blöcke im Textmodus: nächster Stein, Levels, Ton. Pfeiltasten, Space lässt fallen, P pausiert. |
| `snake.c` | Eine Schlange wächst an Äpfeln und wird schneller. Pfeiltasten steuern. |
| `breakout.c` | Schläger, Ball und farbige Steine, mit Funken, bei 320x240 mit zwei Puffern. Gehaltene Pfeiltasten, Space startet. |
| `zopa.elf` | *Dangerous Dev in the Z0PA Factory*: ein Plattformspiel im Stil von Dangerous Dave 2, zwei Level und ein Boss, dessen Grafik, Soundeffekte und Musik sein C-Code beim Start erzeugt (`run zopa.elf`, `run zopa.elf music 0..9` für die Melodien; Quelltext in `/frankdev/src/zopa`, wo `run zopa.rsp` ihn auf der Platine kompiliert). Pfeiltasten gehen, hoch und runter zielen, Space springt, Strg schießt, Z duckt, R lädt nach, D auf dem Titelbild zeigt die Demo, F die Bildrate. |
| `prince.elf` | Prince of Persia, das ganze Spiel in Farbe mit Ton ([prince/](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md): SDLPoP, wie frank-prince es ausführt, gebaut mit `fkcc` oder auf der Platine mit `gcc @prince.gcc`; seine Dateien in `/prince`). |
| `doom.elf` | DOOM mit Soundeffekten und OPL-Musik ([doom/](https://github.com/rh1tech/frank-dev/blob/main/examples/doom/README.md): doomgeneric, gebaut mit `fkcc` oder auf der Platine mit `gcc @doom.gcc`; ein WAD in `/idtech1`). |

## Demos (`/frankdev/demos`)

| | |
|---|---|
| `fire.c` | Ein Feuer aus der Demoszene, 320x240 in 256 Farben, etwa 80 Bilder pro Sekunde. |
| `plasma.c` | Überlagerte Sinuswellen mit Palettenrotation, 60 Bilder pro Sekunde. |
| `stars.c` | Flug durch 900 Sterne bei 640x480; Pfeiltasten steuern. |
| `clock.c` | Eine Zeigeruhr nach der RTC der Platine, mit Ticken. |
| `matrix.c` | Digitaler Regen in lateinischer, griechischer und kyrillischer Schrift. |
| `piano.c` | Zwei Oktaven auf der Tastatur, acht Noten gleichzeitig, vier Klänge (F1-F4). |
| `road.c` | Eine Rennstrecke mit Kurven und Streifen, jede Zeile aus `fk_gfx_warp_h`. Links und rechts lenken. |
| `mode7.c` | Ein perspektivischer Boden, der sich dreht, mit `fk_gfx_span`. Pfeiltasten bewegen und drehen. |
| `rotozoom.c` | Ein Bild dreht und skaliert sich (`fk_gfx_rotozoom`), Space kräuselt es wie Wasser (`fk_gfx_warp_v`). |

## Lua (`/frankdev/lua`)

| | |
|---|---|
| `life.lua` | Conways Spiel des Lebens; Space für eine neue Welt, G für eine Gleiterkanone. |
| `weather.lua` | `run weather.lua London`: das Wetter von wttr.in über HTTPS. |

## Werkzeuge (`/frankdev/utils`)

| | |
|---|---|
| `hexdump.c` | `run hexdump.c FILE`: eine Datei in Hex, bildschirmweise. |
| `grep.lua` | `lua grep.lua PATTERN FILE...`: passende Zeilen, der Treffer farbig. |

## Die API Stück für Stück (`/frankdev/examples`)

| | |
|---|---|
| `hello.c`, `hello.lua` | Die C-Bibliothek und Lua: printf, UTF-8, 64-Bit-Zahlen, Dateien, die Uhr. |
| `fkdemo.c` | Der Textbildschirm und die Tasten von `<fk.h>`. |
| `gfx.c`, `gfx.lua` | Alle Grafikmodi nacheinander (`run gfx.c auto`). |
| `devices.c` | Uhr, Gamepads, Maus, Piepser, GPIO, PWM, I2C, SPI der Erweiterungsleiste. |
| `net.c`, `net.lua` | Wi-Fi-Status, DNS, eine Seite über HTTP, ein TCP-Socket von Hand. |
| `tape.c` | Flanken und Ton des Kassetteneingangs. |
| `music.c` | `run music.c SONG [EFFECT.wav]`: MP3, FLAC, WAV oder MOD im Hintergrund, ein Effekt darüber mit Panorama, Geschwindigkeit und Wiederholung. |
| `media.lua` | `run media.lua PICTURE SONG [EFFECT.wav]`: Bild, Musik und Effekte aus Lua. |
| `threads.c` | Drei Threads zählen jeder in seinem Tempo, während main auf eine Taste wartet. |
| `json.c` | cJSON und tiny-regex-c, beide eingebaut. |
| `mandel.c`, `sieve.c` | Gleitkomma- und Ganzzahlgeschwindigkeit (mit Builds von `tools/fkcc -O2` vergleichen). |
| `spin.c`, `loop.lua` | Eine Schleife, die nie die Firmware aufruft: Strg+C hält sie trotzdem an. |
| `bad.c` | Ein Compilerfehler, für die Messages-Leiste der IDE. |

## Größeres

`zxspectrum/`: der ZX-Spectrum-48K-Emulator aus FRANK OS, auf der Platine aus
`zx.rsp` gebaut (Strg+F9 in der IDE, in `/frankdev/src/zx`) oder auf dem PC mit
`build.sh` (`/frankdev/games/zx.elf`).
