---
title: frank-dev
description: Ein Programmierarbeitsplatz direkt auf der Platine: Dateimanager, IDE, C-Compiler, Lua und weitere Sprachen, und die API <fk.h>.
source: 6d084e6abfe8
---

Ein Programmierarbeitsplatz für die FRANK-Platinen mit RP2350. Er startet in
einen zweispaltigen Dateimanager im Stil des Volkov Commander, mit einer IDE im
Stil von Turbo Pascal, zwei C-Compilern, die auf der Platine selbst laufen
(TinyCC und gcc 2.95.3 mit Optimierung für Thumb), Lua 5.4, weiteren Sprachen
von der Karte (BBC BASIC, MicroPython, JavaScript, Lisp, Turbo Pascal, Forth,
Wren, Perl, Tcl, Berry, Scheme, Java, Assembler) und einer einzigen API für die
ganze Platine: Textbildschirm und Grafikmodi, Ton, Tasten, Maus und Gamepads,
Uhr, Netzwerk und Erweiterungsleiste. Gebaut auf [frank-sdk](https://github.com/rh1tech/frank-sdk);
entwickelt auf dem FRANK PGA (RP2350B, 8 MB PSRAM).

Was er kann, von der Karte:

- Dateien ansehen, kopieren, verschieben und löschen; eine Befehlszeile mit einer kleinen Shell
- C und Lua in der IDE bearbeiten und mit Strg+F9 starten (TinyCC kompiliert
  in Sekundenbruchteilen)
- weitere Sprachen von der Karte, aufgeführt in `/frankdev/lang/languages.ini`
  (eine neue kommt ohne neue Firmware dazu): BBC BASIC, MicroPython, QuickJS
  (JavaScript), uLisp, Turbo Pascal (p2c und TinyCC; die Borland-Demos laufen),
  pForth, Wren, Perl 5, Tcl, Berry, Scheme, Java (miniJVM; javac auf dem PC) und
  Thumb-Assembler, jede mit der API der Platine, ihrer eigenen Eingabeaufforderung
  und ihren eigenen Fehlern in der IDE ([Sprachen](dev/languages))
- `gcc @doom.gcc`: DOOM (89 Dateien) oder Prince of Persia direkt auf der Platine
  mit einem optimierenden Compiler bauen und spielen
- auf dem PC gebaute Programme (`tools/fkcc`) mit voller Geschwindigkeit ausführen
- `uf2 game.c`, `uf2 game.lua`: aus jedem Programm eine eigene Firmware machen
  (ein Lua-Skript samt seinen Modulen), die vom Dateimanager aus startet oder mit
  picotool geschrieben wird
- über einen ESP-01 ins Internet (Wi-Fi, DNS, TCP, TLS, UDP, HTTP)
- ladbare Programme von PicoMite V8 (`.app`) unverändert ausführen: die
  Programme aus den PicoMite-Releases (MicroPython, Emulatoren, Spiele, zip,
  SQLite, curl, Internetradio) laufen ohne Änderung von der Karte
- Bilder zeigen (PNG, JPEG, BMP, GIF) und Musik spielen (MP3, FLAC, WAV, MOD),
  im Dateimanager oder im Hintergrund, während man arbeitet
- in Programmen: Bilder, Hintergrundmusik und Soundeffekte mit Wiederholung und
  Panorama, Rastereffekte (Straße, Mode-7-Boden, Rotozoom, Wellen), Threads,
  JSON und reguläre Ausdrücke, Uhrzeit aus dem Internet

![Der Dateimanager](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/commander.png)
![Die IDE mit dem Quelltext von Tetris](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/ide.png)
![gcc 2.95.3 baut ein Programm auf der Platine und startet es](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/gcc.png)
![Tetris, aus der IDE kompiliert und gestartet](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/tetris.png)
![Die Plasma-Demo, 320x240 in 256 Farben](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/plasma.png)
![DOOM](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/doom.png)
![Prince of Persia, auf der Platine mit gcc gebaut](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/prince.png)

## Dokumentation

| | |
|---|---|
| [frank-dev benutzen](dev/usage) | Dateimanager, Shell, IDE, Projekte, Lua, Netzwerk, PicoMite-Programme, Einstellungen, Tasten |
| [Programme schreiben](dev/programming) | TinyCC und gcc auf der Platine, auf dem PC gebaute Programme, die C-Bibliothek, Grenzen |
| [API: <fk.h>](dev/api) | `<fk.h>` vollständig, für C und für Lua |
| [Sprachen](dev/languages) | die Sprachen auf der Karte: BBC BASIC, Python, JavaScript, Lisp, Pascal, Forth, Wren, Perl, Tcl, Berry, Scheme, Java, Assembler; eine eigene hinzufügen |
| [Entwicklungskonsole](dev/console) | die Entwicklungskonsole und die Werkzeuge des Prüfstands |
| [Beispiele](dev/examples) | Spiele (von Tetris bis DOOM), Demos, Lua-Skripte, Werkzeuge |

## Platinen

| Platine | Image | Video |
|---|---|---|
| FRANK M2 (Belegung Murmulator 2.0: FRANK, FRANK PGA, MegaFRANK, miniFRANK) | `m2_`, `m2-pio_`, `m2-vga_` | HDMI (HSTX oder PIO), VGA |
| Murmulator 1.x mit Pico 2 (M1P2) | `m1_`, `m1-vga_` | HDMI (PIO), VGA |
| FRANK Next Revision A | `na_` | HDMI |
| Waveshare RP2350-PiZero | `z0_` | HDMI (PIO) |
| FRANK Z0 | `fz_` | HDMI |
| FRANK Nano | `fn_` | HDMI |
| Olimex RP2350pc | `ol_` | HDMI |

Die Pins kommen aus den Platinendateien von frank-sdk. Die Zusätze des FRANK PGA
(das Netzwerkmodul ESP-01, die Erweiterungsleiste, der Kassetteneingang, die Pins
seiner Uhr) gehören zu M2; auf anderen Platinen melden diese Aufrufe, dass das
Teil fehlt (der FRANK Next hat seinen eigenen Kassetteneingang). Auf dem 4-MB-Flash
eines Murmulator 1.x belegt frank-dev die oberen 2 MB und eine gestartete Firmware
den Rest.

## Installation

1. Die Platine flashen: BOOTSEL gedrückt halten, anschließen und das Image für sie
   (`m2_frank-dev_A_BB.uf2` und die anderen, aus `./release.sh`) auf das
   erscheinende Laufwerk kopieren (oder `picotool load -x`).
2. Die Kartendateien auf eine microSD-Karte mit FAT32 legen: `tools/sdcard.sh`
   sammelt sie in `sdcard/` (die Sprachen und ihre Beispiele, die Beispiele in C
   und Lua, gebautes DOOM und Prince of Persia mit Quelltext, `cc1.elf` für gcc)
   als Wurzel der Karte: deren Inhalt dorthin kopieren oder bei angeschlossener
   Platine `tools/card.sh` hochladen lassen. (Ein Release enthält dasselbe als
   `frank-dev_A_BB_sdcard.zip`: auf die Karte entpacken.) Spieldaten sind nicht
   dabei: DOOM braucht ein WAD in `/idtech1`, Prince of Persia seine Dateien in
   `/prince` ([examples/prince](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md)).
3. Starten. Der Dateimanager öffnet sich auf der Karte (`C:`; ein USB-Stick am
   Host-Port ist `D:`); F1 zeigt die Tasten, `HELP` die Befehle.

Zwei Varianten: In der Entwicklungsvariante dient der USB-Port als Konsole (und
eine PS/2-Tastatur); die Release-Variante (`-uart`) nimmt USB-Tastaturen und
-Mäuse, ihre Konsole liegt auf dem UART.

## Bauen

```
git clone --recursive https://github.com/rh1tech/frank-dev
./build.sh M2          # build-m2/m2_frank-dev.uf2 (the development build)
./build.sh M2 -uart    # build-m2-uart: the release build, USB keyboards
./build.sh M2 -pio     # build-m2-pio: HDMI through PIO instead of HSTX (below)
./build.sh M2 -vga     # build-m2-vga: a VGA monitor instead of HDMI (below)
./build.sh M1 -uart    # build-m1-uart: another board (M1, M2, NA, Z0, FZ, FN, OL)
./build.sh HOST        # the desktop build (SDL2) and the unit tests
tools/gcc295/build.sh  # build-gcc295/cc1.elf: gcc 2.95.3's compiler for the card
./release.sh 0.08      # release images for every board, and the players (release/players)
```

`-pio` gibt das Bild über den PIO-HDMI-Treiber von frank-sdk (`hdmi_pio`) aus,
den Platinen brauchen, deren HDMI-Pins HSTX nicht erreicht (Murmulator 1.x,
Waveshare RP2350-PiZero). Er zeigt nur 640x480: Text und die Modi mit 1, 2 und
4 Bit in 16 Farben (Schrift ohne weiche Kantenglättung), 320x240 in 256; aber
nicht 800x600, 640x480 mit 8 Bit und keine 16-Bit-Modi. Der Ton läuft wie bei
HSTX in den HDMI-Dateninseln.

`-vga` betreibt einen VGA-Monitor über den PIO-VGA-Treiber von frank-sdk
(`vga_pio`, die VGA-Pins der Platine: je zwei Bit für Rot, Grün und Blau, also
64 Farben). Er zeigt 640x480: Text, 320x240 mit 4, 8 und 16 Bit und 640x480 mit
1, 2, 4 und 8; aber nicht 800x600. Palettenfarben werden auf die nächste der 64
abgebildet, 16-Bit-Pixel ebenso. Kein Ton: VGA überträgt keinen.

Benötigt werden das Pico SDK (`PICO_SDK_PATH`, standardmäßig `~/pico/pico-sdk`),
die Arm-GNU-Toolchain und CMake mit Ninja. `./flash.sh PGA` flasht die in
`~/.config/frank/bench.yaml` genannte Platine über die Konsole der Firmware, ohne
Taste.

## Wie es funktioniert

Kern 1 zeichnet den Bildschirm: Der Textmodus zeigt 80x30 (640x480) oder 100x37
(800x600) Zeichenzellen zu 8x16 Punkten, durchgehend UTF-8, mit zwei
Schriften; Grafikmodi kommen aus einem Bildspeicher im SRAM oder, bei großen, im
PSRAM, den Kern 1 dem Strahl voraus in einen Zeilencache kopiert. Kern 0 erledigt
alles andere: Dateimanager, IDE, Compiler und Programme.

Ein Programm ist entweder die Ausgabe von TinyCC (im Speicher kompiliert und
gestartet) oder ein verschiebbares ELF-Objekt (`.elf`), das beim Start gebunden
wird; in beiden Fällen wird es über Namen an die Firmware gebunden, über eine
einzige Exporttabelle, sodass Programme nach Firmware-Updates weiter laufen. Ein
Lauf ist ein Gültigkeitsbereich: sein Heap, seine offenen Dateien, Pins und
Sockets und der Bildschirm werden zurückgegeben, wenn er endet (`exit()`,
Strg+C). Ein Timer-Interrupt stoppt sogar eine Schleife, die nie die Firmware
aufruft; ein Absturz startet die Platine neu.

Der Compiler von gcc 2.95.3 selbst (`cc1`) ist ebenfalls so ein Programm,
1,4 MB, auf der Karte. Der Befehl `gcc` führt den Präprozessor von TinyCC aus,
startet `cc1` auf einem 256-KB-Stack im PSRAM, assembliert mit fkas (einem
Thumb-1-Assembler in der Firmware, Byte für Byte wie GNU as bei der Ausgabe von
gcc) und bindet mit TinyCC. Sein Code läuft mit etwa 85 % der Geschwindigkeit
eines heutigen gcc mit `-O2` (DOOM-Timedemo: 43 Bilder pro Sekunde gegenüber 50);
unterwegs hat gcc 2.95 C99-Deklarationen, anonyme Mitglieder von struct und
union und `#pragma pack` gelernt
([third_party/gcc-2.95.3/PATCHES.md](https://github.com/rh1tech/frank-dev/blob/main/third_party/gcc-2.95.3/PATCHES.md)).

`uf2` schreibt ein Programm als Firmware: einen Player (`src/player`) und
dahinter das Programm. Die Player sind Firmwares von 650 KB, zusammen mit
frank-dev gebaut, mit seiner Laufzeitumgebung, aber ohne Dateimanager, IDE und
Compiler: ein C-Player mit dem Linker von TinyCC, der das Objekt bei jedem Start
bindet wie `run`, und ein Lua-Player mit Lua 5.4, der das Skript und die mit ihm
gepackten Module ausführt. frank-dev trägt beide komprimiert in seinem Flash
(`src/player/inflate.c`).

## Entwicklung und Tests

Die USB-Konsole der Entwicklungsvariante spricht das Protokoll von frank-sdk:
`~BOOT~` startet in BOOTSEL neu (das nutzt `flash.sh`), `~C name args~` führt
einen Befehl aus: `screen` gibt den Textbildschirm aus, `key` und `type` bedienen
die Tastatur, `put` und `get` übertragen Dateien, `prog` zeigt das laufende
Programm für einen Debugger ([Entwicklungskonsole](dev/console)). `tools/ui.py`
steuert Dateimanager und IDE nach Skript und nimmt HDMI-Bilder auf.

`./build.sh HOST` baut Dateimanager, IDE und Lua für den Rechner (SDL2, ein
Verzeichnis statt der Karte) und führt `tests/tests.c` aus: das Dokument des
Editors, die Hervorhebung, UTF-8, die Einstellungen. `tests/fkas/compare.sh`
vergleicht fkas Byte für Byte mit GNU as. `tools/check-attribution.sh` (Hooks in
`.githooks`, `tools/install-hooks.sh`) achtet auf die Commit-Nachrichten.

## Mitwirkende

Firmware
- **Mikhail Matveev** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): frank-dev:
  Dateimanager, IDE, Shell, API und Laufzeitumgebung, Video und Eingabe,
  Netzwerk, die Portierung von gcc 2.95.3 auf die Platine und seine Änderungen
  (C99-Deklarationen, anonyme Mitglieder, ABI), fkas, die Portierungen von DOOM
  und Prince of Persia und die Beispiele. Verwandte Projekte:
  [frank-sdk](https://github.com/rh1tech/frank-sdk),
  [frank-diablo](https://github.com/rh1tech/frank-diablo),
  [frank-quake2](https://github.com/rh1tech/frank-quake2).

Compiler und Sprachen
- **Fabrice Bellard** und die Mitwirkenden von TinyCC: [TinyCC](https://bellard.org/tcc/) 0.9.27;
  **Erlend J. Sveen**: sein Thumb-2-Codegenerator; **DnCraptor**:
  [pico-mm](https://github.com/DnCraptor/pico-mm) (ein Fork von PicoMite), von dem
  dieses TinyCC und der Aufbau seiner Umgebung auf dem RP2350 stammen
- **The Free Software Foundation** und die Mitwirkenden von GCC: [GCC](https://gcc.gnu.org) 2.95.3
- **Roberto Ierusalimschy, Waldemar Celes, Luiz Henrique de Figueiredo**
  (PUC-Rio): [Lua](https://www.lua.org) 5.4

PicoMite
- **Peter Mather**: die ladbaren Programme von PicoMite V8: ihr Dateiformat und
  ihre Dienste (`loader/pmimg.h`) und ihr SDK (`tools/sdk`), MIT, in `third_party/picomite`
- **Geoff Graham** und **Peter Mather**: [PicoMite](https://github.com/UKTailwind/PicoMite)
  und MMBasic, nach deren V8-Funktionen der Lader und die Dienste von frank-dev,
  die Raster- und Toneffekte, die Threads und NTP geschrieben sind (kein Code von MMBasic)

Bibliotheken
- **Sean Barrett**: [stb_image](https://github.com/nothings/stb); **Rich
  Geldreich**: [picojpeg](https://github.com/richgel999/picojpeg); **David
  Reid**: [dr_mp3, dr_flac, dr_wav](https://github.com/mackron/dr_libs);
  **Jean-François Del Nero**: [HxCMod](https://github.com/jfdelnero/HxCModPlayer);
  **Dave Gamble**: [cJSON](https://github.com/DaveGamble/cJSON); **kokke**:
  [tiny-regex-c](https://github.com/kokke/tiny-regex-c); **Howard Hinnant**:
  der Algorithmus für bürgerliche Kalenderdaten

Schriften
- **Dimitar Zhekov**: [Terminus](https://terminus-font.sourceforge.net)
- **Carrois Apostrophe und Mozilla**: Fira Mono
- die IBM-VGA-Glyphen, wie sie in der Konsole von [frank-linux](https://github.com/rh1tech/frank-linux) vorliegen

Platinencode
- [frank-sdk](https://github.com/rh1tech/frank-sdk): Platinendateien, Takt,
  PSRAM, Konsole, Wiederherstellung, HDMI und sein Ton, I2S, microSD, Eingabe über
  PS/2 und USB, die Uhr; seine eigenen Danksagungen stehen in seinem README
- **Raspberry Pi Ltd**: [Pico SDK](https://github.com/raspberrypi/pico-sdk)
- frank-ecat (Konsolenbefehle), frank-dos (Upload auf die Karte),
  frank-test (UART des ESP-01), frank-netcard (Firmware des Netzwerkmoduls)

Beispiele
- DOOM: **id Software**, **Simon Howard** und die Mitwirkenden von
  [Chocolate Doom](https://www.chocolate-doom.org), **ozkl**
  ([doomgeneric](https://github.com/ozkl/doomgeneric)); OPL-Musik:
  **Mitsutaka Okazaki** ([emu8950](https://github.com/digital-sound-antiques/emu8950))
  und **Graham Sanderson** ([rp2040-doom](https://github.com/kilograham/rp2040-doom))
- Prince of Persia: **Jordan Mechner**; **David Nagy (NagyD)** und die
  Mitwirkenden von [SDLPoP](https://github.com/NagyD/SDLPoP); die Portierung auf
  die Platine aus [frank-prince](https://github.com/rh1tech/frank-prince);
  **Sean Barrett**: stb_image und stb_vorbis
- ZX Spectrum: **Marat Fayzullin** (der Z80-Kern), **Andre Weissflog**
  ([chips](https://github.com/floooh/chips)), FRANK OS (der Thumb-2-Dispatcher)

## Lizenzen

`THIRD-PARTY.md` führt alles auf, was in die Firmware eingebaut ist, mit
Lizenzen; `./release.sh` legt es und die Lizenztexte neben die Release-Images.

- Der eigene Code von frank-dev steht unter **GPL-3.0-or-later** (`LICENSE`).
- `third_party/tcc`: TinyCC, **LGPL-2.1-or-later** (`third_party/tcc/COPYING`);
  was geändert ist: `third_party/tcc/PATCHES.md`.
- `third_party/gcc-2.95.3`: der Compiler von gcc selbst, **GPL-2.0-or-later**
  (`third_party/gcc-2.95.3/COPYING`), läuft als Programm von der Karte; was
  geändert ist: `third_party/gcc-2.95.3/PATCHES.md`. `tools/gcc295` (seine
  Portierung) ist ebenfalls GPL-2.0-or-later.
- `third_party/lua`: Lua 5.4, **MIT**.
- `third_party/picomite`: der Lader-Header und das SDK von PicoMite, **MIT** (`third_party/picomite/LICENSE`).
- `third_party/media`: stb_image, picojpeg, dr_mp3, dr_flac, dr_wav, HxCMod, **gemeinfrei**
  (oder MIT/MIT-0, wo sie beides anbieten); `third_party/cjson`: **MIT**; `third_party/regex`: **gemeinfrei**.
- `fonts/`: Terminus und Fira Mono, **SIL Open Font License 1.1** (`fonts/OFL-*.txt`).
- `frank-sdk` (Submodul): MIT; sein Fremdcode behält seine Lizenzen.
- Die Beispiele behalten die Lizenzen ihrer Quellen: DOOM GPL-2.0-or-later
  (`examples/doom/LICENSE`), Prince of Persia GPL-3.0-or-later, die Teile von ZX
  Spectrum wie in `examples/zxspectrum/README.md` aufgeführt.
- Spieldaten (DOOM-WADs, Dateien von Prince of Persia) sind nicht enthalten.
