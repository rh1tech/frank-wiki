---
title: Programme schreiben
source: dd2f6fe8ec10
---

Ein Programm ist C (oder Lua), das die C-Bibliothek und `<fk.h>` benutzt
([API](fk-api)). Weitere Sprachen laufen von der Karte ([Sprachen](languages));
ihre Interpreter sind ebensolche Programme, gebaut mit `tools/fkcc`. Ein
Programm lässt sich auf drei Arten bauen, und die Programme sind austauschbar:

| | Wo | Codegeschwindigkeit | Baugeschwindigkeit |
|---|---|---|---|
| TinyCC | auf der Platine: `run x.c`, `tcc`, die IDE | ohne Optimierung | Sekundenbruchteile |
| gcc 2.95.3 | auf der Platine: `gcc` | optimiert (`-O2`), Thumb-1 | einige Sekunden pro Datei |
| `tools/fkcc` | auf dem PC: arm-none-eabi-gcc | `-O2` eines heutigen gcc, Thumb-2 | sofort |

Ein Mandelbrot mit float läuft mit gcc gebaut etwa dreimal so schnell wie mit
TinyCC; das DOOM-Timedemo läuft mit 50 Bildern pro Sekunde im Build von `fkcc`
und mit 43 im Build von gcc 2.95 auf der Platine.

## Hello

```c
#include <stdio.h>
#include <fk.h>

int main(void) {
    fk_text_clear(FK_ATTR(FK_WHITE, FK_BLUE));
    fk_text_puts(2, 1, "hello", FK_ATTR(FK_YELLOW, FK_BLUE));
    fk_key_t k;
    fk_key_wait(&k);
    return 0;
}
```

`run hello.c` (oder Enter auf der Datei, oder Strg+F9 in der IDE) kompiliert es
im Speicher und startet es. `main(argc, argv)` erhält die Wörter nach dem
Dateinamen.

## TinyCC auf der Platine

TinyCC 0.9.27 mit einem Thumb-2-Codegenerator, in der Firmware.

- `run x.c [args]`: im Speicher kompilieren und starten.
- `tcc -c x.c` ergibt ein Objekt, `tcc -o x.elf a.c b.c` ein Programm zum
  späteren Starten (`run x.elf`), `tcc -E x.c` den Quelltext nach dem Präprozessor.
- Ein Projekt, `x.rsp`: Quelltexte und Optionen, zusammen kompiliert
  ([frank-dev benutzen](using-frank-dev#projekte)).

C99 und ein Teil von C11; float rechnet die FPU. Der Code ist nicht optimiert,
eine heiße Schleife baut man daher besser mit gcc.

## gcc 2.95.3 auf der Platine

```
gcc [-O0|-O1|-O2|-Os] [-c|-S|-E] [-o OUT] [-Idir] [-Dname[=v]] [-Uname] [-include F] [-w] [-v] FILE... [@RSP]
```

FILE ist `.c` (wird kompiliert), `.s` (wird assembliert) oder `.o` bzw. `.elf`
(wird gebunden). Ohne `-c`, `-S` oder `-E` werden die Objekte zu `a.elf` (oder
dem Namen aus `-o`) gebunden, das wie jedes Programm startet (`run a.elf`).
`@RSP` liest weitere Optionen und Dateien aus einer Antwortdatei, `#` beginnt
einen Kommentar:

```
# DOOM: gcc @doom.gcc in examples/doom
-O2 -o doom.elf -Ishim -Idg -Isnd -I. -include shim/doom_libc.h
-DCMAP256 -DFEATURE_SOUND
dg/am_map.c dg/d_event.c ...
```

`-v` zeigt jeden Schritt. Eine Datei läuft durch den Präprozessor von TinyCC (mit
definiertem `__GCC295__` und `__GNUC__` 2.95), den Compiler von gcc selbst
(`cc1`, in `/frankdev/gcc/cc1.elf`: gebaut mit `tools/gcc295/build.sh`, mit
`tools/sdcard.sh` auf die Karte gelegt) und fkas, den Thumb-1-Assembler der
Firmware; TinyCC bindet. `cc1` zu laden dauert etwa eine Sekunde, eine Datei zu
kompilieren einige weitere; die 89 Dateien von DOOM bauen in weniger als zehn
Minuten, die 24 von Prince of Persia in etwa fünf.

Eine riesige Funktion passt ab `-O1` womöglich nicht in die 8 MB der Platine: Der
globale Registerzuteiler von gcc 2.95 braucht Speicher im Quadrat der Zahl der
Register einer Funktion. Dann wird diese Datei mit `-O0` neu kompiliert und der
Rest mit der verlangten Stufe: „gcc: Z80.c does not fit in memory at -O2:
compiled at -O0“ (der switch über die Opcodes des ZX Spectrum; er läuft trotzdem
in Echtzeit). cc1 läuft auf einem 1-MB-Stack im PSRAM, unter dem Stacklimit des
Prozessors: Tiefer geht es mit einem „Stack overflow“-Absturz, nicht mit einem
zerschossenen Heap.

Die Sprache ist das C von gcc 2.95 (C89 mit GNU-Erweiterungen), mit Zusätzen von
frank-dev:

- Deklarationen zwischen Anweisungen und `for (int i = 0; ...)` (C99)
- anonyme Mitglieder von struct und union und designierte Initialisierer dafür (C11)
- `#pragma pack(push, n)` und `#pragma pack(pop)`
- Strukturlayout nach dem ARM-ABI (wie Firmware und TinyCC), double mit dem
  niederwertigen Wort zuerst

Was fehlt: `_Bool` (`<stdbool.h>` macht `bool` zu `unsigned char`), flexible
Arrays in der Schreibweise `[]` (`[0]` schreiben), `__builtin_bswap*`, Arrays
variabler Länge im Sinne von C99 (im Sinne von GNU gibt es sie) und
`_Static_assert` aus C11. Ein double, der an eine Funktion mit variabler
Argumentzahl übergeben wird, oder ein `long long` oder double in einer Struktur
ist auf 4 Byte ausgerichtet, wo das ARM-ABI 8 nimmt: Innerhalb eines Programms
spielt das keine Rolle, wohl aber für einen solchen Wert, der nach einer
ungeraden Zahl von Wörtern an `printf` der Firmware geht. Der Code ist Thumb-1,
daher läuft float über die Softwarefunktionen der Firmware (nicht über die FPU).

## Auf dem PC gebaute Programme

`tools/fkcc` baut mit arm-none-eabi-gcc mit Optimierung, mit denselben Headern,
mit denen die Platine kompiliert:

```
tools/fkcc -O2 -o game.elf main.c map.c
tools/upload.py game.elf /games/game.elf /dev/cu.usbmodemXXXX   # or copy it to the card
```

Auf der Platine: `run game.elf` oder Enter auf der Datei. Ein `.elf` ist ein
einzelnes verschiebbares Objekt (`ld -r`); die Platine bindet es beim Start und
verknüpft es über Namen mit der Firmware. `fkcc` gleicht jede Funktion, die das
Programm aufruft, mit der Exportliste der Firmware ab und verweigert den Build,
wenn eine fehlt. Das ABI ist das der Firmware: Cortex-M33, Thumb-2, FPU-Code mit
Software-Aufrufen für float (`softfp`), Aufzählungen in der Größe von `int`.
Assembler (`.S`) geht. `examples/doom/build.sh` und `examples/prince/build.sh`
sind vollständige Portierungen, die so gebaut werden.

`uf2 game.elf` macht auf der Platine aus so einem Programm (oder jedem anderen)
eine eigene Firmware ([frank-dev benutzen](using-frank-dev#ein-programm-als-firmware)).

## PicoMite-Programme

Ein für den Lader von PicoMite V8 gebautes Programm (`RUN "name.app"`) läuft
auch hier ([frank-dev benutzen](using-frank-dev#picomite-programme-app)).
`third_party/picomite/tools/sdk` ist das SDK von PicoMite (MIT): newlib, `crt0`,
ein Linkerskript und `mkimage.py`, das aus einem an 0x11000000 gebundenen ELF mit
seinen Relokationen ein `.app` macht.

```
python3 third_party/picomite/tools/sdk/build.py out/hello.app hello.c
python3 third_party/picomite/tools/sdk/build.py out/game.app main.c gfx.c --stack 65536 --sram gfx.c
```

Das Programm bindet `cmm2.h` ein und ruft die Firmware über `cmm2->...` auf
(`loader/pmimg.h` führt die Dienste auf; `tools/sdk/README.md` und seine
`examples/` zeigen jede Gruppe). Gewöhnliches C läuft über newlib: `printf` auf
den Bildschirm, `fopen` auf der Karte, `malloc` aus dem Heap des Programms (PSRAM,
die der Lader zuteilt). `cmm2->poll()` oft aufrufen (jedes Bild): Dort werden
Tasten, Netzwerk und Strg+C sichtbar. `--sram FILE` legt den Code einer Datei ins
SRAM, wohin er für die Laufzeit kopiert wird; frank-dev hat weniger SRAM als
PicoMite, also diesen Teil und den Stack bescheiden halten.

Der Lader (`src/app/app.c`) ist der eigene von frank-dev, nach `pmimg.h`
geschrieben; er prüft Header und CRC, verschiebt das Image nach seinen
Relokationen, kopiert den Teil fürs SRAM und startet das Programm im Thread-Modus
auf dem Prozessstack mit gesetztem PSPLIM, wie PicoMite (manche Programme
verlegen den Stack selbst). Die Dienste sind Teile von frank-dev: Dateien,
Grafikmodi in der Pixelreihenfolge von PicoMite, Tasten, der Mischer, die
Erweiterungsleiste, die Sockets des ESP-Moduls. Ein `.app` und ein
TinyCC-Programm sind verschiedene Welten: das erste hat seine eigene
C-Bibliothek und sieht nur die Dienste; das zweite wird über Namen an die
Firmware gebunden und sieht `<fk.h>`.

## Was ein Programm hat

- **Speicher**: `malloc` aus dem PSRAM, mehrere MB; ein 64-KB-Stack im SRAM
  (`cc1` von gcc bekommt 256 KB im PSRAM). Alles wird zurückgegeben, wenn das
  Programm endet.
- **Bildschirm**: Text oder ein von ihm gewählter Grafikmodus; der Bildschirm des
  Dateimanagers kommt danach zurück (Strg+O zeigt, was das Programm ausgegeben hat).
- **Dateien**: auf der Karte, bis zu acht gleichzeitig offen; relative Pfade
  gelten ab dem Verzeichnis, in dem es gestartet wurde.
- **Zeit**: `fk_time_us()`, die Uhr, `fk_gfx_vsync()` für Bilder.
- **Anhalten**: `return` aus `main`, `exit()` oder Strg+C beenden es und geben
  alles zurück. Eine Schleife, die nie die Firmware aufruft, hält trotzdem bei
  Strg+C an, sollte aber ab und zu `fk_yield()` aufrufen, damit die Platine
  bedient wird. Ein Absturz (etwa ein schlechter Zeiger) startet die Platine
  neu, und sie meldet ihn auf der Konsole.

## Debuggen

`printf` auf den Bildschirm ist das erste Werkzeug. Für ein Programm, das
abstürzt oder hängt, nennt der Befehl `prog` der Entwicklungskonsole
([Konsole](dev-console)) die Adresse, an die sein Code geladen ist; damit können
ein SWD-Probe und gdb (`add-symbol-file prog.elf -s .text ADDR`) Haltepunkte
setzen und seinen Stack lesen. Ein `.elf` von `fkcc` behält seine Symbole.
