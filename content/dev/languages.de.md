---
title: Sprachen
source: 3bbcda1e4220
---

Neben C (TinyCC, gcc 2.95, `tools/fkcc`) und Lua, die in die Firmware eingebaut
sind, führt frank-dev Sprachen aus, deren Interpreter Programme auf der Karte
sind, in `/frankdev/lang`. Jede steht in `/frankdev/lang/languages.ini`, daher
wird eine Sprache ohne neue Firmware hinzugefügt, aktualisiert oder entfernt.

| Befehl | Sprache | Dateien | Interpreter | Sieb* |
|---|---|---|---|---|
| `basic` | BBC BASIC (von R. T. Russell, BASIC V mit Strukturen, 64-Bit-Ganzzahlen, ARM-Assembler) | `.bas` `.bbc` | `bbcbasic.elf`, 208 KB | 3130 ms |
| `python` | MicroPython 1.30 (Python 3.4 und mehr) | `.py` | `micropython.elf`, 434 KB | 599 ms |
| `js` | QuickJS (ES2023: Klassen, BigInt, Promises, Module) | `.js` `.mjs` | `quickjs.elf`, 784 KB | 322 ms |
| `lisp` | uLisp 4.9c (eine Teilmenge von Common Lisp) | `.lsp` `.lisp` | `ulisp.elf`, 190 KB | 5711 ms |
| `pascal` | Turbo Pascal 5.5 (p2c übersetzt nach C, TinyCC kompiliert) | `.pas` `.pp` | `p2c.elf`, 540 KB | 30 ms |
| `forth` | pForth (ANS Forth) | `.fth` `.fs` `.4th` | `pforth.elf`, 54 KB | 277 ms |
| `wren` | Wren 0.4 (Klassen, Fibers) | `.wren` | `wren.elf`, 153 KB | 845 ms |
| `perl` | Perl 5.40 (miniperl: die ganze Sprache, in Perl geschriebene Module) | `.pl` `.pm` | `perl.elf`, 3,1 MB, und `perl/lib` | 1144 ms |
| `tcl` | Tcl (Jim Tcl 0.84) | `.tcl` | `tcl.elf`, 235 KB | 3314 ms |
| `berry` | Berry (Klassen, Closures, eine kleine schnelle VM) | `.be` | `berry.elf`, 261 KB, und `berry/fk.be` | 2018 ms |
| `scheme` | Scheme (s7: R7RS und mehr) | `.scm` `.ss` | `scheme.elf`, 1,5 MB | 4805 ms |
| `java` | Java 8 (miniJVM; javac auf dem PC) | `.java` `.class` `.jar` | `java.elf`, 398 KB, und `java/minijvm_rt.jar` | 208 ms |
| `asm` | ARM-Thumb-Assembler (fkas, aus der Firmware) | `.s` `.asm` | das `gcc` der Firmware | — |

\* `examples/<lang>/bench.*`: die Primzahlen bis 8190, zehnmal, auf einem PGA mit
504 MHz. Dasselbe in C (TinyCC) dauert 18 ms, in Lua 593 ms.

## Ausführen

- `run hello.py`, `python hello.py` oder Enter auf der Datei im Dateimanager.
- `python` (`basic`, `js`, `lisp`, `forth`, `wren`) ohne Argumente ist die Eingabeaufforderung der Sprache.
- `lang` listet die Sprachen und sagt, welche auf der Karte fehlen.
- In der IDE startet Strg+F9 die Datei im Fenster. Ein Fehler kommt mit seiner
  Zeile in die Leiste Messages zurück, und der Cursor springt dorthin (Alt+F8
  zum nächsten). Schlüsselwörter sind so gefärbt, wie `languages.ini` sie aufführt.
- Strg+C (Strg+Break) hält jede von ihnen an; Speicher, Dateien und Bildschirm
  werden zurückgegeben wie bei jedem Programm.

`tools/sdcard.sh` legt die Interpreter (in `lang/`) und `examples/<lang>` (als
`<lang>/`) in `sdcard/frankdev`, zum Kopieren auf die Karte (`tools/card.sh` lädt
sie hoch); `tools/langs.sh` baut nur die Interpreter.

## Die API der Platine

Jede Sprache erreicht `<fk.h>` ([API](dev/api)): Textbildschirm, Grafik, Tasten,
Maus und Gamepads, Ton, Netzwerk, Uhr, Erweiterungsleiste. Das Vorbild ist die
Tabelle `fk` in Lua; `lang/common/fkapi.py` erzeugt den einfachen Teil jeder
Bindung aus `fk.h` selbst, sodass sie der API folgen, wenn sie wächst.

| Sprache | Wie | Beispiel |
|---|---|---|
| BBC BASIC | das eigene VDU (`MODE`, `PLOT`, `DRAW`, `CIRCLE`, `GCOL`, `COLOUR`) und `SYS` über den Namen | `SYS "fk_gfx_line", 0, 0, 319, 239, 15` |
| Python | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| JavaScript | ein globales `fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| uLisp | die Grafikwörter von uLisp auf dem Bild (320x240, Farben RGB565) | `(draw-line 0 0 319 239 #xffff)` |
| Pascal | die Units `Crt`, `Graph` (BGI), `Dos` | `Line(0, 0, 639, 479)` |
| Forth | jede Funktion über den Namen: `FK-SYM`, `CALL0`..`CALL7` | `FK: fk_gfx_line LINE  0 0 319 239 15 LINE CALL5 DROP` |
| Wren | `import "fk" for Gfx, Text, Fk` | `Gfx.line(0, 0, 319, 239, 15)` |
| Perl | das Paket `FK`: `FK::Gfx::line`, `FK::Text::puts`, `FK::beep`... | `FK::Gfx::line(0, 0, 319, 239, 15)` |
| Tcl | die Befehle `fk::gfx::line`, `fk::text::puts`, `fk::beep`... | `fk::gfx::line 0 0 319 239 15` |
| Berry | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| Scheme | die Funktionen `fk-gfx-line`, `fk-text-puts`, `fk-beep`... | `(fk-gfx-line 0 0 319 239 15)` |
| Java | das Paket `fk`: `fk.Fk`, `fk.Gfx`, `fk.Text`... | `Gfx.line(0, 0, 319, 239, 15)` |
| Assembler | `bl` auf jede Funktion | `bl fk_gfx_line` |

## Jede Sprache

### BBC BASIC

BBC BASIC von R. T. Russell (der Interpreter von BBCSDL, mit dem
Ausdrucksauswerter für kleine Stacks und dem ARMv8-M-Assembler aus PicoBB). Ein
Programm als Text (`.bas`) wird beim Laden tokenisiert; `.bbc` ist das eigene
Format von BBC BASIC. Es startet auf dem Textbildschirm von frank-dev (80x30, die
Bildschirmschrift, UTF-8; `MODE 127` kehrt dorthin zurück), wo seine Ausgabe nach
dem Ende stehen bleibt. `MODE 0`..`15` sind die Modi von BBC Micro und BBC BASIC
for Windows auf einem Bild mit 640x480 (die alten in ihrer eigenen Größe, mit
Rahmen); `MODE 16` ist 640x480 in 16 Farben, `17` in 256, `18` 320x240 in 256,
`19` 320x240 in 16 mit großem Text, `20` 640x240 in 256. `SYS "name", args TO r%`
ruft jede Funktion der [API](dev/api) oder der C-Bibliothek über den Namen auf.
Escape hält das Programm mit dem BBC-BASIC-Fehler 17 an. Rekursion reicht etwa
600 Ebenen tief (ein 512-KB-Stack im PSRAM); darüber hinaus heißt es „Recursion
too deep“, kein Absturz. `SOUND` und `ENVELOPE` sind die des BBC Micro
(`lang/bbcbasic/bbsound.c`): die drei Rechteckkanäle und der Rauschkanal seines
Soundchips, mit:
- Tonhöhe in Vierteltönen (53 ist das mittlere C);
- Dauer in Zwanzigstelsekunden;
- einer Warteschlange von vier Noten je Kanal, SOUND in eine volle Warteschlange wartet;
- den Halte-, Synchron- und Leer-Flags in der Kanalnummer (`&HSFN`);
- Tonhöhenabschnitten und Attack, Decay, Sustain und Release in `ENVELOPE`.

`SOUND OFF` bringt alles zum Schweigen, und `ADVAL(-5..-8)` liefert den freien
Platz in der Warteschlange jedes Kanals (`examples/bbcbasic/sound.bas`). Noch
nicht: die `*`-Befehle, die ein DOS brauchen.

### MicroPython

Der Port `lang/micropython` („frank“): Python 3.4 mit großen Ganzzahlen, float in
doppelter Genauigkeit, `@micropython.native` und `@micropython.viper` (zur
Laufzeit erzeugter Thumb-2-Code), eine REPL mit Zeileneditor und Vervollständigung
per Tab. Module: `fk` (mit `fk.gfx.fb()`, den Bytes des Bildes als `memoryview`,
auf das ein `framebuf.FrameBuffer` zeichnen kann), `os` und `open()` auf der
Karte, `time`, `math`, `json`, `re`, `random`, `struct`, `array`, `binascii`,
`heapq`, `framebuf`, `uctypes`. Der Heap ist bis zu 4 MB PSRAM. `import x` findet
`x.py` im Verzeichnis des Skripts und in `/frankdev/lang/micropython/lib`. Eine
Datei wird geschlossen, wenn der Garbage Collector sie einsammelt: Sie schließen
(`with open(...)`), bevor man sie löscht oder umbenennt.

### QuickJS

QuickJS von Fabrice Bellard: ES2023 mit BigInt, `async`, Modulen (`.mjs` oder
eine Datei mit `import` oder `export`: `import "x.js"` von der Karte). Neben der
Sprache: `print`, `console.log` und die übrigen, `setTimeout`, `setInterval`
(laufen nach dem Skript, wie eine Ereignisschleife), `scriptArgs`, `fs` (`read`,
`write`, `list`, `remove`, `mkdir`, `exists`, `cwd`, `chdir`) und `fk`, dessen
`fk.gfx.fb()` das Bild als `ArrayBuffer` ist (`new Uint8Array(fk.gfx.fb())`). Die
Module `std` und `os` fehlen (die eigenen Module von QuickJS sind POSIX), Atomics
ebenso.

### uLisp

uLisp für ARM von David Johnson-Davies, 4.9c, mit einem Arbeitsbereich von 250 000
Objekten im PSRAM, seinem Zeileneditor (Tab vervollständigt einen Namen, Klammern
werden hervorgehoben), seinen Grafikwörtern (`draw-line`, `fill-circle`,
`with-gfx`...) auf einem Bild mit 320x240 in Farben RGB565, `with-sd-card` und
`save-image` auf der Karte, den Pins der Erweiterungsleiste, I2C und SPI. Das Bild
bleibt bis zu einem Tastendruck stehen, dann kommt die Eingabeaufforderung
zurück. Kommentare in einer Datei reichen bis zum Zeilenende (der eigene Leser von
uLisp überspringt bis zur nächsten Klammer); ein Fehler nennt die Zeile, in der
seine Form beginnt. Thumb-Assembler (`defcode`) ist dabei.

### Turbo Pascal

Der Dialekt von Turbo Pascal 5.5, direkt auf der Platine von p2c von Dave
Gillespie nach C übersetzt, von TinyCC kompiliert und mit der Laufzeit von p2c
und den Units gebunden: `Crt` (Farben des Textbildschirms, Fenster, Cursor,
`ReadKey` mit PC-Scancodes, `Sound`), `Graph` und `Dos` (`GetTime`, `GetDate`,
`FSplit`).

`Graph` ist BGI:
- VGA 640x480 in 16 Farben, Linienstile, Füllmuster, `FloodFill`, `PieSlice`,
  `GetImage`/`PutImage`;
- Text in der PC-Schrift 8x8 (Codepage 437, alle 256 Zeichen, wie BGI sie aus dem
  ROM nahm) und in den Vektorschriften von BGI, in jeder Größe und in beiden
  Richtungen: Triplex, Small, Sans Serif, Gothic und die Schriften von Turbo
  Pascal 7 Script, Simplex, Triplex Script, Complex, European und Bold.

Die Vektorschriften sind die Entschlüsselung der `.CHR`-Dateien von Borland aus
SDL_bgi. Sie liegen in `/frankdev/lang/pascal/bgi` und werden gelesen, wenn ein
Programm zum ersten Mal nach einer Schrift fragt, so wie BGI seine Dateien las.
`ARTY.PAS` und `BGIDEMO.PAS` von Borland laufen unverändert.

Die Übersetzung ist `/frankdev/lang/out/NAME.c`. Ein Fehler, den p2c sieht, zeigt
auf die Pascal-Zeile; ein Fehler, den nur der C-Compiler sieht (ein unbekannter
Name), zeigt in diese C-Datei.

### pForth

pForth von Phil Burk, ANS Forth mit float, lokalen Variablen und `SEE`. Der
erste Start baut das Wörterbuch (`/frankdev/lang/forth/pforth.dic`) aus den
Quellen in `/frankdev/lang/forth/fth`, etwa eine Sekunde; die Datei löschen, um
es neu zu bauen. Die API der Platine über den Namen: `S" fk_beep" FK-SYM` gibt die
Adresse einer Funktion, `CALL0`..`CALL7` rufen sie mit so vielen Argumenten auf
und hinterlassen das Ergebnis, `FK: fk_beep BEEP` macht eine Konstante,
`FK-Z ( c-addr u -- z )` einen C-String.

### Wren

Wren 0.4 von Robert Nystrom mit den Modulen `meta` und `random`; `import "x"`
liest `x.wren` aus dem Verzeichnis des Skripts oder `/frankdev/lang/wren`.
`import "fk" for Fk, Gfx, Text, Audio, Music, Sound, Net, Rtc, Gpio...`:
statische Methoden, benannt wie in der [API](dev/api) (`Gfx.line`, `Text.put`,
`Fk.beep`, `Fk.time_us`), `Fk.key()` als `[code, char, mods, hid]` oder `null`,
Konstanten wie `Fk.KEY_UP` und ähnliche. Die Eingabeaufforderung nimmt Zeilen,
bis die geschweiften Klammern geschlossen sind.

### Assembler

Das `gcc` der Firmware assembliert die Datei mit fkas, bindet sie mit TinyCC mit
der C-Bibliothek und `fk_*` und startet sie (`/frankdev/lang/out/NAME.elf`). fkas
nimmt Thumb-1 in der Syntax „divided“, wie gcc 2.95 es schreibt: `mov`, `add`,
`ldr rX, label` aus einem Literalpool (kein `=value`), `bl`, `push`/`pop`, die
Direktiven `.text .data .bss .align .global .thumb_func .word .short .byte
.ascii .asciz .space .comm`. BBC BASIC und uLisp haben eigene Thumb-2-Assembler.

### Perl

Perl 5.40 als miniperl: die ganze Sprache (reguläre Ausdrücke, Referenzen,
Closures, `local`, Formate, `sprintf`, `pack`, `sort`, Unicode-Strings) mit
64-Bit-Ganzzahlen und den in Perl geschriebenen Modulen:
- Pragmas: `strict`, `warnings`, `constant`, `overload`, `parent`, `utf8`,
  `feature`, `lib`;
- `Carp`, `Exporter`, `Data::Dumper`, `JSON::PP`, `Getopt::Long`,
  `Time::Local`, die Module `Text::`, `Term::ANSIColor`, `Math::BigInt`,
  `Math::Complex`, `Benchmark`;
- `List::Util` und `Scalar::Util`, in Perl neu geschrieben, da ihre eigenen
  kompiliert sind.

Sie liegen in `/frankdev/lang/perl/lib`; eigene gehören nach
`/frankdev/lang/perl/site` oder neben das Skript (`use lib`). Kompilierte Module
(`POSIX`, `Socket`, `Storable`) fehlen. Prozesse auch: frank-dev führt ein
Programm nach dem anderen aus, daher gehen `fork`, `system`, Pipes und
Backticks nicht (`$?` ist -1). Dateien, `%ENV` (für die Dauer des Laufs), `stat`,
`opendir` und `$!{ENOENT}` funktionieren.

Die API der Platine ist das Paket `FK`, von Anfang an da; `use FK` fügt die
Konstanten hinzu:
- Funktionen, benannt wie in der [API](dev/api): `FK::Gfx::line`, `FK::Text::puts`,
  `FK::beep`, `FK::time_us`;
- `FK::key()` als `(code, mods, hid)` oder eine leere Liste;
- Konstanten wie `FK::KEY_UP`.

Ein `die`, das kein `eval` abfängt, oder ein Syntaxfehler kommt mit seiner Zeile
in die IDE. `perl` ohne Argumente ist eine Eingabeaufforderung: Eine Zeile wird
ausgeführt und ihr Wert ausgegeben. Der Start dauert etwa 2 s, denn der
Interpreter hat 3 MB.

### Tcl

Jim Tcl von Steve Bennett: die Sprache von Tcl 8.5 (Listen, Dictionaries, `proc`,
`upvar`, `uplevel`, `apply`, `lmap`, `try`, `regexp`), mit:
- Arrays, `clock`, `glob`, `file`;
- Dateien über `open`, `gets` und `puts`;
- 64-Bit-Ganzzahlen.

`exec` geht nicht, da es keine Prozesse gibt. Die API der Platine sind Befehle
(`fk::gfx::line 0 0 319 239 15`, `fk::text::puts`, `fk::beep 440 100`);
`fk::key` gibt `{code mods hid}` oder `{}`, und die Konstanten sind Variablen wie
`$::fk::KEY_UP`. `tcl` ohne Argumente ist die Eingabeaufforderung von jimsh.

### Berry

Berry, die Skriptsprache von Tasmota: Klassen, Closures, Maps, Listen, Bereiche,
`bytes` und die Module `string`, `math`, `json`, `os`, `time`, `introspect`.
`import fk` ist die API der Platine:
- Funktionen: `fk.gfx.line(0, 0, 319, 239, 15)`, `fk.text.puts`, `fk.beep(440, 100)`;
- `fk.key()` als `[code, mods, hid]` oder `nil`;
- Konstanten wie `fk.KEY_UP`.

`fk.be` in `/frankdev/lang/berry` richtet das alles ein; eigene Module gehören
dorthin oder neben das Skript. `berry` ohne Argumente ist seine
Eingabeaufforderung.

### Scheme

s7 von Bill Schottstaedt: R7RS mit:
- Hashtabellen und Vektoren aller Art, die sich wie Funktionen anwenden lassen;
- `define-macro`, Umgebungen als Werten, `format`;
- exakten rationalen Zahlen und 64-Bit-Ganzzahlen.

Ohne komplexe Zahlen und ohne große Ganzzahlen. Die API der Platine sind
Funktionen: `(fk-gfx-line 0 0 319 239 15)`, `(fk-text-puts ...)`,
`(fk-beep 440 100)`; `(fk-key)` gibt `(code mods hid)` oder `#f`, und die
Konstanten sehen aus wie `fk-KEY-UP`. `scheme` ohne Argumente ist eine
Eingabeaufforderung, die Zeilen nimmt, bis die Klammern geschlossen sind.

Alle drei teilen sich mit Perl `lang/common/posix`: Dateideskriptoren über den
Dateien der Platine, stat, die Umgebung und was der C-Bibliothek fehlt. Ihre
Fehler kommen mit ihrer Zeile in die IDE, und Strg+C hält sie an.

### Java

miniJVM von Gust: Java 8 (Klassen, Generics, Lambdas, Ausnahmen, Threads, die
Collections von `java.util`, `StringBuilder`, `Math`), aus Klassendateien
interpretiert. Die Platine kompiliert kein Java: `javac --release 8` auf dem PC
gegen `build-lang/minijvm_rt.jar` (`examples/java/build.sh`), dann das `.class`
auf die Karte. `java Hello.class`, Enter oder Strg+F9 auf `Hello.java` startet die
Klasse daneben; `java app.jar Main` ein Jar. Die API der Platine ist das Paket
`fk` (`import fk.Gfx;`): statische Methoden, benannt wie in der [API](dev/api)
(`Gfx.line`, `Text.puts`, `Fk.beep`, `Fk.time_us`; `Text.gotoXY` und
`Gfx.doubleBuffer`, weil `goto` und `double` Java-Wörter sind), `Fk.key()` als
`int[] {code, mods, hid}` oder `null`, Konstanten wie `Fk.KEY_UP`. Eine Ausnahme,
die niemand abfängt, kommt mit der Zeile des eigenen Programmcodes, von der sie
kam, in die Leiste Messages der IDE. Der Start dauert etwa 4 s (rund 290 Klassen
werden aus dem Jar gelesen). Der Speicher der JVM ist ein Block von 6,2 MB PSRAM:
Hello braucht 4,6 MB, ein Programm mit Lambdas, einem Thread und
`String.format` 5,5 MB; darüber endet der Start mit „out of memory“. Wie der Port
zum Laufen gebracht wurde, steht in `lang/java/NOTES.md`.

## languages.ini

```ini
[python]                     ; the command: python [file]
name = MicroPython 1.30
elf = micropython.elf        ; in /frankdev/lang, or a full path
ext = .py                    ; Enter, run and Ctrl+F9 on these
stack = 512                  ; KB; more than 64 is a stack in PSRAM
repl = yes                   ; the command alone starts it
case = yes                   ; no: the keywords in any case (BASIC, Pascal)
comment = #                  ; up to two line comments ("REM" counts as a word)
block = """ """ ''' '''      ; up to two pairs of block comments
strings = "'
keywords = and as assert ... ; (the line again for more)
```

`output = c` macht das Programm zu einem Übersetzer (`elf SCRIPT OUT.c`), dessen C
TinyCC ausführt, mit `cflags` davor (Pascal). `build = gcc` hat keinen
Interpreter: Das gcc der Firmware baut die Datei (Assembler). Eine Zeile, die mit
`;` oder `#` beginnt, ist ein Kommentar; ebenso einer nach einem Wert.

## Eine Sprache hinzufügen

1. Ihren Interpreter als Programm mit `tools/fkcc` bauen (C oder C++, `-c` für
   eine Bibliothek): `main(argc, argv)` bekommt das Skript als `argv[1]`, die
   C-Bibliothek ist die der Platine (`src/cc/include`), und `fkcc` lehnt ein
   Symbol ab, das die Firmware nicht hat. C++ ohne Ausnahmen, RTTI und statische
   Konstruktoren.
2. Speicher aus `malloc` (PSRAM) nehmen, den Stackboden aus `MSPLIM` lesen, wenn
   sie die Tiefe prüft, ab und zu `fk_yield()` aus der eigenen Schleife aufrufen
   und `fk_error_at(file, line, text)`, wenn ein Skript scheitert.
3. Die API anbinden: `lang/common/fkapi.py` hat Generatoren für MicroPython,
   QuickJS und Wren, die als Vorlage dienen können; eine Sprache, die C über
   eine Adresse aufruft, kann `fk_sym(name)` benutzen.
4. Das `.elf` nach `/frankdev/lang` legen und einen Abschnitt in `languages.ini`
   ergänzen.

Die Ports hier sind die Beispiele: in `lang/<lang>/` das Build-Skript und der
Teil von frank-dev für jede; in `third_party/<lang>/` ihre Quellen, Änderungen
markiert.
