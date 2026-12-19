---
title: frank-dev benutzen
source: efb057430692
---

## Der Dateimanager

Die Platine startet in zwei Spalten im Stil des Volkov Commander, auf der
microSD-Karte, mit einer Befehlszeile darunter. Die Karte ist Laufwerk `C:`; ein
USB-Stick (FAT32 oder exFAT) am USB-Host-Port ist Laufwerk `D:` ([unten](#laufwerke)).

| Taste | |
|---|---|
| Tab | die andere Spalte |
| Enter | ein Verzeichnis öffnen; `.c`, `.rsp`, `.lua`, `.elf` oder ein PicoMite-`.app` starten ([unten](#picomite-programme-app)); ein Bild zeigen; eine Tondatei abspielen |
| Ins, + - * auf dem Ziffernblock | markieren; nach Maske markieren oder Markierung aufheben; umkehren |
| F1 | Hilfe |
| F3 | eine Datei ansehen (Text oder Hex), ein Bild (PNG, JPEG, BMP, GIF, TGA: bildschirmfüllend, PgUp/PgDn für die anderen im Ordner, Esc zurück) oder eine Tondatei (MP3, FLAC, WAV, MOD: Space pausiert, Pfeiltasten spulen, + - Lautstärke, Tab lässt sie im Hintergrund weiterspielen, Esc stoppt) |
| F4 | in der IDE bearbeiten |
| F5 | kopieren (Dateien und Verzeichnisse, in die andere Spalte) |
| F6 | umbenennen oder verschieben |
| F7 | ein Verzeichnis anlegen |
| F8 | löschen (Verzeichnisse mit ihrem ganzen Inhalt) |
| F9 | das Menü: Sortierung, versteckte Dateien, Auflösung (640x480 oder 800x600), Schrift, RU/EN-Tasten, Netzwerk, Tonausgang und Lautstärke |
| F10 | Neustart |
| Strg+O | der Benutzerbildschirm (was die Programme ausgegeben haben) |
| Strg+R | das Verzeichnis neu einlesen |
| Strg+F3 .. Strg+F6 | nach Name, Endung, Zeit, Größe sortieren |
| Strg+Enter | den Namen unter dem Cursor in die Befehlszeile |
| Strg+E, Strg+X | der Befehlsverlauf |
| Alt+Buchstabe | zu einem Namen springen |
| Alt+F1, Alt+F2 | Laufwerk der linken, rechten Spalte: `C:` die Karte, `D:` der Stick; und den Stick auswerfen |
| Win+F12 | Setup, von überall ([unten](#setup-winf12)) |

Die aktuelle Tastaturbelegung (EN oder RU) steht am Ende der Befehlszeile;
Alt+Umschalt wechselt sie (in den Einstellungen auch Strg+Umschalt oder Alt+Space).

## Die Shell

Die Befehlszeile nimmt diese Befehle, ebenso Konsolenskripte:

| Befehl | |
|---|---|
| `cd [dir]`, `cd..` | Verzeichnis |
| `c:`, `d:` | Laufwerk (`D:` ist der USB-Stick) |
| `umount` (`eject`) | den USB-Stick auswerfen, damit er abgezogen werden kann |
| `dir [path]` (`ls`) | Dateien auflisten |
| `type file` (`cat`) | eine Textdatei zeigen |
| `view file` | der Betrachter (auch Bilder und Tondateien) |
| `play [file \| pause \| go \| stop]` | eine Tondatei im Hintergrund (MP3, FLAC, WAV, MOD); nur `play` sagt, was läuft |
| `copy src dst` (`cp`) | Dateien und Verzeichnisse kopieren |
| `move src dst` (`mv`, `ren`) | verschieben oder umbenennen |
| `del path...` (`rm`) | löschen, Verzeichnisse mit ihrem ganzen Inhalt |
| `md dir`, `rd dir` | ein Verzeichnis anlegen, entfernen |
| `edit [file]` | die IDE |
| `run file [args]` | einen C-Quelltext starten (von TinyCC im Speicher kompiliert), ein Projekt (`.rsp`), ein Lua-Skript, ein Objekt (`.elf`, `.o`) oder ein PicoMite-Programm (`.app`) |
| `tcc ...` | die eigene Befehlszeile von TinyCC (`tcc -c x.c`, `tcc -o x.elf a.c b.c`) |
| `gcc ...` | gcc 2.95.3 ([Programme schreiben](dev/programming)) |
| `uf2 file [-o x.uf2] [-b board] [-c cpu] [-p psram] [-f flash]` | ein C-Quelltext, Projekt, Objekt oder Lua-Skript als eigene Firmware, für diese Platine oder eine andere (`uf2 -l` listet sie; [unten](#ein-programm-als-firmware)) |
| `lua [file]` | Lua: ein Skript oder die Eingabeaufforderung (`=expr` gibt aus, Strg+Z beendet) |
| `lang` | die Sprachen auf der Karte ([Sprachen](dev/languages)); `python [file]`, `basic [file]`... startet eine davon |
| `net [scan \| join SSID PASSWORD \| off \| dns HOST \| get URL [FILE]]` | das Netzwerk |
| `font [vga \| terminus]` | die Bildschirmschrift |
| `mode 640 \| 800` | die Auflösung |
| `mem`, `ver`, `date [Y-M-D]`, `time [h:m:s]`, `cls`, `echo` | |
| `tz [+3 \| -5:30]` | die Zeitzone (in den Einstellungen gespeichert) |
| `ntp [on \| off]` | die Uhrzeit jetzt aus dem Internet; `on` auch bei jedem Start |
| `restart`, `bootsel` | die Platine neu starten, oder in ihren USB-Bootloader |

`HELP` listet sie auf der Platine.

## Laufwerke

Die Karte ist `C:`. Ein USB-Stick am USB-Host-Port (dem nativen Port der
Release-Variante, über einen Hub zusammen mit der Tastatur) wird `D:`, sobald er
steckt: Die andere Spalte öffnet sich auf ihm. FAT32 und exFAT werden gelesen
und geschrieben; Kopieren und Verschieben gehen zwischen Laufwerken (Verschieben
auf ein anderes Laufwerk ist Kopieren, dann Löschen). Pfade tragen den
Laufwerksbuchstaben wie unter DOS: `D:\SRC\X.C`, `copy x.c d:`.

Vor dem Abziehen den Stick auswerfen: Alt+F1 oder Alt+F2, *Stick auswerfen*; F9,
*USB-Stick auswerfen*; oder `umount` in der Befehlszeile. Danach wird der Stick
nicht mehr angefasst, bis er wieder eingesteckt wird. Ein ohne das abgezogener
Stick wird ebenfalls bemerkt, und die Spalten darauf kehren zur Karte zurück; was
geschrieben wurde, ist schon auf dem Stick, weil FatFs sofort schreibt, aber eine
in diesem Moment offene Datei geht verloren.

Auf der Konsole: `~C usb~` sagt, welcher Stick das ist, und listet seine Wurzel,
`~C usb eject~` wirft ihn aus. Die Entwicklungsvariante (USB-Konsole) hat keinen
USB-Host, also auch kein `D:`.

## Die IDE

F4 im Dateimanager oder `edit file.c` öffnet eine IDE im Stil von Turbo Pascal:
eine Menüzeile (F10 oder Alt+Buchstabe) und bis zu neun Dateien in überlappenden
Fenstern, mit Hervorhebung für C und Lua (und weitere Sprachen, aus
`languages.ini`). Sie öffnet sich jedes Mal neu, nur mit dieser Datei: Beim
Verlassen (Alt+X) fragt sie nach geänderten Dateien und schließt alle; die
Zwischenablage bleibt erhalten.

| Taste | |
|---|---|
| F2, F3 | speichern, öffnen |
| F6, Alt+0, F5, Alt+F3 | nächstes Fenster, Fensterliste, maximieren, schließen |
| Umschalt+Pfeiltasten | markieren |
| Strg+C, Strg+X, Strg+V (Strg+Ins, Umschalt+Entf, Umschalt+Ins) | kopieren, ausschneiden, einfügen |
| Strg+Z, Strg+Umschalt+Z | rückgängig, wiederholen |
| Strg+Y | eine Zeile löschen |
| Strg+F, Strg+H, Strg+L | suchen, ersetzen, weitersuchen |
| Strg+G | zu einer Zeile springen |
| Strg+F9 | kompilieren und starten (C mit TinyCC oder ein Lua-Skript); zurück mit einer Taste |
| Alt+F9, F9 | zu `.o` kompilieren, zu `.elf` binden |
| Compile, Make firmware (UF2) | das Programm als eigene Firmware, für diese Platine oder eine andere (ihr Videoausgang, ihre Takte), danach gestartet, wenn sie für diese Platine ist |
| Alt+F5 | der Benutzerbildschirm |

Compilerfehler kommen in die Leiste Messages; Enter auf einem Fehler springt zu
seiner Zeile. Das Menü Window ordnet die Fenster nebeneinander und gestaffelt an.

## Projekte

Eine Antwortdatei (`.rsp`) führt die Quelltexte und Optionen eines Programms auf,
beliebig viele pro Zeile, `#` beginnt einen Kommentar:

```
# the ZX Spectrum, built on the board
-DEXECZ80=1 -DLSB_FIRST=1
main.c
Z80.c
```

`run game.rsp`, Enter darauf oder Strg+F9 darauf in der IDE kompiliert sie
zusammen mit TinyCC und startet das Programm; F9 bindet sie zu einem `.elf`. In
der IDE lässt Compile, Primary file Strg+F9 und F9 mit dem Projekt arbeiten,
gleich welches Fenster offen ist. gcc hat eigene Antwortdateien (`gcc @doom.gcc`).

## Lua

`run script.lua`, Enter darauf, Strg+F9 in der IDE (Fehler kommen mit ihrer
Zeile in Messages) oder einfach `lua` für die Eingabeaufforderung. Lua 5.4
unverändert; `io`, `os` und `print` sind die der Platine (Dateien auf der Karte,
die Uhr, der Bildschirm), und `fk` ist die API ([API](dev/api)). Strg+C hält jede
Schleife an.

## Weitere Sprachen

BBC BASIC, MicroPython, QuickJS, uLisp, Turbo Pascal, pForth, Wren, Perl, Tcl,
Berry, Scheme, Java und Thumb-Assembler laufen von der Karte: `run file`, Enter
auf der Datei, Strg+F9 in der IDE oder ihre Befehle (`basic`, `python`, `js`,
`lisp`, `pascal`, `forth`, `wren`, `perl`, `tcl`, `berry`, `scheme`, `java`,
`asm`; ohne Argumente die Eingabeaufforderung; Java-Klassen werden auf dem PC
kompiliert). `lang` listet sie. Die Seite [Sprachen](dev/languages) beschreibt
jede und wie man eine weitere hinzufügt.

## Das Netzwerk

Auf dem ESP-01 läuft frank-netcard. F9, Network sucht Netze und verbindet sich;
das Netz wird in den Einstellungen gespeichert und bei jedem Start verbunden. In
der Befehlszeile: `net` (Zustand), `net scan`, `net join SSID PASSWORD`,
`net off`, `net dns HOST`, `net get URL [FILE]`. Programme bekommen Wi-Fi, DNS,
vier Sockets (TCP, TLS, UDP) und HTTP GET ([API](dev/api)).

Sobald das Modul antwortet, wechselt die Verbindung von 115200 auf 921600 Baud
(`AT+BAUD` von frank-netcard), etwa 90 KB/s: genug für einen Radiostream mit
128 kbit/s; nach einem Warmstart findet die Firmware das Modul mit jeder der
beiden Geschwindigkeiten. `ntp` stellt die Uhr nach `pool.ntp.org` in der
Zeitzone aus `tz`.

## PicoMite-Programme (`.app`)

PicoMite V8 startet in C geschriebene Programme aus seinem PSRAM,
`RUN "name.app"`, mit den Diensten der Firmware über eine Tabelle
(`loader/pmimg.h`, MIT). frank-dev lädt dieselben Dateien und gibt ihnen dieselben
Dienste, daher laufen ihre Programme hier unverändert: Enter auf dem Programm
oder `run name.app [args]`.

Die eigenen Programme von PicoMite erscheinen mit seinen Releases:
`PicoMite_Programs-<version>.zip` auf der [Release-Seite von PicoMite](https://github.com/UKTailwind/PicoMite/releases)
(MicroPython, Emulatoren für C64, ZX Spectrum, NES und BBC Micro, CP/M, DOOM,
Heretic, Hexen, ScummVM, zip, unzip, gzip, tar, SQLite, curl, Internetradio).
Das Archiv auf die Karte entpacken: jedes Programm in seinen eigenen Ordner mit
den Dateien, die es braucht, daneben, wie es der App User Guide von PicoMite
sagt; A: und B: aus diesem Handbuch sind hier die Karte. Die meisten beenden sich
mit Strg+Alt+Ende (Strg+C ist oft eine Taste der emulierten Maschine),
MicroPython mit `import machine` und `machine.reset()`, die übrigen mit Strg+C
oder ihrer eigenen Taste.

Was ein Programm sieht: A:, B: und C: sind die Karte, D: der USB-Stick; MODE 1
(640x480, 2 Farben), 2 (320x240, 16), 3 (640x480, 16), 4 (320x240, RGB555) und
5 (320x240, 256), in der Pixelreihenfolge von PicoMite; die Tastatur als
gedrückte Tasten oder als USB-Report, ein NES-Gamepad als Gamepad, die Maus;
16-Bit-Stereo mit 44,1 kHz; die Pins der Erweiterungsleiste, I2C und SPI; TCP
und UDP des Netzwerks (keine lauschenden Sockets: Das Modul baut nur ausgehende
Verbindungen auf). Es läuft im Thread-Modus auf seinem eigenen Stack, wie auf
PicoMite, und Strg+C wird seinem `poll()` gemeldet; ruft es dieses nicht mehr
auf, beendet es Strg+Break und 2 s später noch einmal trotzdem. Was fehlt:
COM-Ports, analoge Eingänge, USER-Module. Wie man so ein Programm schreibt:
[Programme schreiben](dev/programming#picomite-programme).

## Setup (Win+F12)

Win+F12 öffnet Setup von überall: aus dem Dateimanager, der IDE, einem Dialog
oder einem laufenden Programm, in Text oder Grafik. Über einem Programm hält das
Programm an, solange Setup offen ist, und setzt an derselben Stelle fort, wenn
Setup sich schließt. Noch einmal Win+F12 oder Esc schließt es.

Hoch und runter wählen eine Zeile; links und rechts ändern sie; Enter führt die
Aktion in den Zeilen aus, die etwas tun. Änderungen gelten sofort und werden beim
Schließen von Setup gespeichert.

| Zeile | |
|---|---|
| Screen | 640x480 oder 800x600, gilt beim Schließen von Setup (nicht über der Grafik eines Programms) |
| Font | VGA oder Terminus |
| Sound output | automatisch, I2S-DAC, PWM, nur HDMI |
| Volume | 0 bis 100 in Fünferschritten |
| RU/EN keys | Alt+Umschalt, Strg+Umschalt oder Alt+Space |
| Hidden files | der Dateimanager zeigt sie oder verbirgt sie |
| Tab width, Tab inserts, Autoindent | der Editor |
| Boot screens | die beiden BIOS-Bildschirme beim Einschalten oder gleich der Dateimanager |
| Network | Wi-Fi: Enter sucht Netze und verbindet sich oder trennt |
| Clock | Datum und Uhrzeit: Enter stellt sie |
| USB stick | Enter wirft den Stick aus |
| Restart | die Platine oder in BOOTSEL (links und rechts wählen) |

Über dem Bildschirm eines Programms mit 320x240 rollen die Zeilen, und die Fragen
zu Netzwerk, Uhr und Neustart werden nicht gestellt: Dort braucht ein Neustart
zweimal Enter. F9, *Setup...* öffnet es ebenfalls.

## Die Startbildschirme

Beim Einschalten zwei Bildschirme im Stil eines alten AMIBIOS: der Selbsttest
(die Teile, wie sie erscheinen, die Speicherzählung) und die Tabelle der
Systemkonfiguration. Jede Taste überspringt sie; Win+F12 währenddessen öffnet
Setup. *Boot screens* in Setup oder `welcome = no` unten schaltet sie ab.

## Firmware starten (UF2)

Enter auf einer `.uf2`-Datei im Dateimanager oder `run game.uf2` in der
Befehlszeile startet eine andere Firmware für die Platine, wie frank-kickstart es
tut: Die UF2, die er in `\kickstart` aufbewahrt, laufen unverändert. frank-dev
prüft die Datei (ein Image für RP2040 oder RISC-V oder eines, das zu groß ist,
wird abgelehnt; ein Name, der auf eine andere Platine deutet, etwa `_m1_` auf
einem M2, fragt noch einmal nach), fragt vor dem Schreiben, schreibt sie mit
einer Fortschrittsanzeige in den Flash und startet sie. Beim erneuten Schreiben
einer Datei werden nur geänderte Sektoren geschrieben („Checking the flash...“,
bis einer gefunden ist); dieselbe Datei unverändert (ihre Größe und ihr Datum,
und der erste Sektor gegen den gespeicherten) startet sofort, ohne erneutes Lesen.

frank-dev bleibt im Flash. Bei jedem Einschalten oder Reset zeigt er seinen ersten
Startbildschirm mit „*game.uf2* starts in 4 seconds“ und startet dann die
Firmware. Eine Taste in diesem Moment ruft frank-dev auf, und die Firmware startet
beim Einschalten nicht mehr (`start = no` in den Einstellungen), bis sie wieder
gestartet wird.

frank-dev belegt die oberen 2 MB eines 16-MB-Flash; eine gestartete Firmware
bekommt den Rest (knapp 14 MB). frank-dev selbst zu flashen (picotool, BOOTSEL)
vergisst die gestartete Firmware. Eine Firmware, die nahe dem oberen Ende in den
Flash schreibt (die Daten von frank-ecat ab `0x10F00000`, die Ressourcen von
frank-quake2, die Einstellungen von frank-manul und frank-test), überschreibt
frank-dev: Welche das tun, steht in `frank-kickstart/docs/FIRMWARE.md`.

## Ein Programm als Firmware

`uf2 game.c` in der Befehlszeile oder Make firmware (UF2) im Menü Compile der
IDE macht aus einem Programm eine eigene Firmware, `game.uf2` neben dem
Quelltext. Ein C-Quelltext, ein Projekt (`.rsp`), ein Objekt (`.elf`, `.o`, von
TinyCC, gcc oder `tools/fkcc`) oder ein Lua-Skript geht, und es dauert etwa eine
Sekunde.

Das UF2 ist ein Player, eine kleine, zusammen mit frank-dev gebaute Firmware, mit
dem Programm dahinter. Es gibt zwei Player: einen C-Player, der ein
TinyCC-Programm bei jedem Start bindet, und einen Lua-Player, der Lua 5.4 und
kein TinyCC hat. Beide haben die Laufzeitumgebung von frank-dev (Bildschirm und
Grafik, Ton, Tasten, die Karte, das Netzwerk, Setup mit Win+F12, den blauen
Bildschirm), aber keinen Dateimanager, keine IDE und keine Compiler. Bei jedem
Start zeigt der Player 3 Sekunden lang den Namen des Programms, während
USB-Tastaturen und -Mäuse hochkommen, und startet dann das Programm. Dateien
werden in dem Verzeichnis gesucht, in dem das Programm gemacht wurde. Wenn das
Programm endet, startet Enter es erneut, und Esc kehrt zu frank-dev zurück oder
startet die Platine neu.

Ein Lua-Skript nimmt seine Module mit. `uf2` folgt jedem `require "name"` mit
festem Namen im Skript und in den gefundenen Modulen und packt jedes Modul ein,
das dort liegt, wo `require` auf der Platine suchen würde: neben dem Skript
(`name.lua`, `name/init.lua`, Punkte als Verzeichnisse), dann in `/frankdev/lua`.
Es listet, was es genommen hat („2 modules: util, game.board“). Die eigenen
Bibliotheken von Lua und `fk` sind eingebaut; ein Modul, dessen Name erst zur
Laufzeit berechnet wird, ist nicht sichtbar und wird dann auf der Karte gesucht.
Gepackte Module haben Vorrang: Kopien auf der Karte sind nicht nötig. Fehler
nennen Datei und Zeile des Moduls, wie in frank-dev.

frank-dev startet es wie jedes andere UF2 (`run game.uf2`, Enter darauf); Esc am
Ende kehrt ohne Countdown in den Dateimanager von frank-dev zurück, und das
Programm startet beim nächsten Einschalten trotzdem. Mit picotool oder über das
BOOTSEL-Laufwerk geschrieben, wird es die einzige Firmware der Platine. Ein Player
belegt etwa 650 KB Flash; frank-dev trägt beide komprimiert, in 680 KB. Die
Einstellungen sind die von frank-dev (`settings.ini`), daher sind Bildschirm und
Tonausgang dieselben wie in frank-dev. `tools/mkuf2.py` macht dasselbe auf dem PC
aus einem Objekt oder hebt das Programm aus einem UF2 auf einen neueren Player.

### Für eine andere Platine

Make firmware fragt zuerst, für welche Platine die Firmware ist: diese oder jede,
deren Player auf der Karte liegen, in `/frankdev/players`. Dann fragt es nach
Videoausgang und Takten:

| | |
|---|---|
| Board | M1 (Murmulator 1, Pico 2), M2, NA (FRANK Next), Z0 (Waveshare PiZero), FZ (FRANK Z0), FN (FRANK Nano), OL (Olimex RP2350pc) |
| Output | HDMI (über HSTX oder über PIO, je nach Platine), VGA, wo die Platine ein Widerstandsnetz hat (M1, M2) |
| CPU | 252, 378 oder 504 MHz: Alle drei teilen die Videotakte; die Kernspannung folgt (1,1, 1,5, 1,65 V) |
| PSRAM, flash | nicht schneller als das; das Beste für jede Platine wird zuerst angeboten |

Platine und Videoausgang werden beim Bauen der Firmware festgelegt, daher hat jedes
Paar seinen eigenen Player; die Takte werden ins UF2 geschrieben und vom Player
beim Start gesetzt, vor dem Bildschirm und allem anderen. Die letzte Wahl wird
wieder angeboten (`settings.ini`, `[uf2]`). Eine Firmware für eine andere
Platine trägt deren Namen, `game-m1-vga.uf2`, und wird über deren
BOOTSEL-Laufwerk oder picotool auf diese Platine geschrieben. In der
Befehlszeile: `uf2 -l` listet die Platinen, `uf2 game.c -b M1-vga -c 378 -p 133`
macht die Firmware.

Die Player für andere Platinen sind Release-Varianten: Konsole auf dem UART,
USB-Tastaturen, -Mäuse und -Gamepads am nativen Port, und wo die Platine PS/2 hat,
auch das. Platinen ohne die Zusätze des PGA haben dort kein Netzwerkmodul, keine
Erweiterungsleiste und keinen Kassetteneingang: Diese Aufrufe melden das so.
`tools/players.sh PORT` baut sie alle auf dem PC (in `build-players/`) und legt
sie mit der Liste `players.txt` auf die Karte; etwa 7 MB.

## Wenn es abstürzt

Ein Absturz der Firmware oder eines Programms, das die Platine mit sich reißt,
zeigt einen blauen Bildschirm: wo es geschah (die Adresse und frank-dev, das
laufende Programm oder RAM), was es war, in Worten (ein Busfehler an einer
Adresse, eine unzulässige Anweisung, ein Stacküberlauf, eine Division durch null
oder die Meldung eines fatalen Fehlers wie „Out of memory“) und die Register. Der
Ton hört auf. Die Platine startet nach 10 Sekunden oder mit RESET von selbst neu,
und `bootinfo` auf der Konsole meldet es erneut. Ein Absturz ist kein Hänger:
Danach gibt es keinen abgesicherten Modus. Derselbe Absturz bei jedem Start endet
trotzdem in BOOTSEL (der Startschutz, nach dreien).

## Die Einstellungen

`/.config/frankdev/settings.ini` schreiben Setup und die Menüs, und man kann es von
Hand bearbeiten (`;` beginnt einen Kommentar, unbekannte Schlüssel werden ignoriert):

```ini
[screen]
resolution = 640        ; 640 (640x480, 80x30) or 800 (800x600, 100x37)
font = vga              ; vga (frank-linux's) or terminus (smooth)

[keyboard]
switch = alt+shift      ; RU/EN: alt+shift, ctrl+shift or alt+space

[audio]
output = auto           ; auto, i2s, pwm or hdmi (HDMI only)
volume = 80

[editor]
tab = 4
tabs = no               ; yes: Tab inserts a tab character
autoindent = yes

[commander]
hidden = no             ; show hidden and dot files

[boot]
welcome = yes           ; the two BIOS screens at power-on
firmware =              ; the UF2 launched last
start = no              ; started at power-on after 4 s (a key there: no)
size = 0                ; the file when it was written (size, FAT date and time)
stamp = 0

[wifi]
ssid =
password =

[time]
zone = +0               ; hours (and minutes) east of UTC: +3, -5, +5:30
ntp = no                ; the clock set from the internet at boot
```

## Ein Programm anhalten

Strg+C oder Strg+Break hält jedes Programm an, sogar eine Schleife, die nie die
Firmware aufruft. Ein Programm, das in der Firmware hängt, fängt der Watchdog:
Die Platine startet in den Dateimanager neu, und die Konsole meldet, wo es hing.
