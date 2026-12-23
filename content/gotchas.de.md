---
title: Stolperfallen
source: a61a479d6dac
---

Je eine Lektion: Symptom, Ursache, Lösung, wo sie gefunden wurde. Der MCP frank-docs liefert sie (`gotchas`).

## Auf Platz in dem Ringpuffer warten, den der Ausgang tatsächlich leert

**Symptom.** Die Firmware hängt in ihrer Tonschleife, sobald Ton über HDMI gewählt ist; der abgesicherte Modus meldet Phase 1 nach einem Durchlauf der Hauptschleife.

**Ursache.** frank_audio_free() meldete den Ring des analogen Ausgangs, den im HDMI-Modus niemand leert: Ein Schreiber, der auf Platz wartete, drehte sich ewig.

**Lösung.** In frank_audio.c behoben: Freier Platz und Zähler des Abgespielten folgen dem benutzten Ausgang. Gefunden hat es der Wiederherstellungsweg: Watchdog, abgesicherter Modus, BOOTSEL, ohne Mensch an der Platine.

**Gefunden in:** frank-sdk (FRANK Next).

## Die Tonhöhe des Aufnahmeadapters stimmt nicht

**Symptom.** Ein Testton von 1 kHz wird je nach Lauf und Frequenz als 889–1090 Hz gelesen.

**Ursache.** Der Adapter MS2109 tastet den HDMI-Ton neu ab (nimmt 44,1 kHz als 48 kHz, und nicht gleichmäßig).

**Lösung.** Aus der Aufnahme nur auf Vorhandensein und Pegel des Tons schließen; die Frequenz mit dem eigenen Zähler der Firmware bestätigen (frank_hdmi_audio_consumed(): genau 44100 pro Sekunde auf dem FRANK Next).

**Gefunden in:** frank-dos, frank-sdk.

## Der Aufnahmeadapter liefert 5 Bilder pro Sekunde bei 1920x1080 unkomprimiert

**Symptom.** Ein Video vom Adapter zeigt überhaupt keine Bewegung: alle Bilder gleich oder ein Bild wiederholt; ein Test auf Zittern oder Flimmern findet nichts.

**Ursache.** Bei 1920x1080 in uyvy422 liefert der Adapter etwa 5 Bilder pro Sekunde; die konstante Bildrate von ffmpeg füllt die Lücke mit Kopien des ersten Bildes.

**Lösung.** Mit `-fps_mode passthrough` aufnehmen und prüfen, dass sich die Bilder unterscheiden (ein Hash pro Bild), oder in der eigenen Größe des Modus aufnehmen (640x480, 720x576), die mit 50 Bildern pro Sekunde läuft. Der Adapter synchronisiert das Signal neu: Ein Bild, das auf einem Monitor zittert, kann in der Aufnahme ruhig sein; einen unbewegten Teil (das HUD) Bild für Bild messen, horizontal und vertikal.

**Gefunden in:** frank-blood (VGA auf M2).

## Der Aufnahmeadapter braucht ~15 s, um VGA zu erfassen

**Symptom.** Ein VGA-Build zeigt bei jedem Bild die Farbbalken des Adapters („kein Signal“), während das VGA von frank-test, genauso geflasht, ein Bild zeigt.

**Ursache.** Der USB-Video-Adapter braucht mehr als 6 s, um einen VGA-Modus zu erkennen, nachdem das Signal erscheint. Bilder 3–6 s nach dem Flashen sehen immer kein Signal; frank-test wurde 8 s nach einem Start aufgenommen, der außerdem länger dauert. Seine Balken, von links nach rechts Weiß, Gelb, Cyan, Grün, Magenta, Rot, Blau, Schwarz, sind die eigenen Testbalken der Firmware in anderer Reihenfolge: ein echtes Bild.

**Lösung.** Nach dem Flashen mit VGA 15 s warten, bevor `grab_frame` / `frank watch` läuft.

**Gefunden in:** frank-idtech1 auf FRANK PGA (2026-11-27).

## Ein Reset kann den Takt behalten: Spannung erst senken, wenn der PLL verlassen ist

**Symptom.** Nach einem Reset stürzt die Firmware in ihren ersten Schritten ab (Busfehler beim Befehlsabruf, Busfehler an einer unsinnigen Adresse), manchmal oder jedes Mal; nach einem Aus- und Einschalten startet sie normal. Beobachtet, wenn die vorige Firmware mit mehr als 1,10 V lief (frank-dev startet frank-wolf3d mit 378 MHz und 1,30 V, dann ein Reset).

**Ursache.** Ein Reset, der den Takt nicht zurücksetzt (SYSRESETREQ des Debuggers, vielleicht auch andere), lässt clk_sys am PLL mit der Geschwindigkeit der letzten Firmware, und der Regler behält seine Spannung bei jedem Reset außer dem Ausschalten. Der erste Initialisierer von frank-sdk setzte die Spannung sofort auf 1,10 V zurück: für 378 MHz zu niedrig.

**Lösung.** frank_xip_fresh (platform/clocks.c) schaltet clk_sys auf clk_ref, bevor es die Spannung anfasst; die Taktkonfiguration des SDK schaltet ihn wieder auf einen PLL.

**Gefunden in:** frank-dev.

## Ein Build-Verzeichnis behält die Vorgaben, mit denen es konfiguriert wurde

**Symptom.** Nach einer geänderten Vorgabe verhält sich ein Release-Image in einem Punkt wie ein altes: Die Images für Z0 betrieben den USB-Host noch drei Releases lang nur an der nativen Buchse, nachdem beide Buchsen zur Vorgabe geworden waren.

**Ursache.** Eine mit `set(... CACHE ...)` (oder option) gesetzte Vorgabe wird einmal geschrieben, bei der ersten Konfiguration des Verzeichnisses. Eine geänderte Vorgabe erreicht ein bestehendes Verzeichnis nie; Build-Skripte, die `build/<board>-...` wiederverwenden, behalten den alten Wert für immer, und nichts weist darauf hin.

**Lösung.** Release-Builds beginnen in leeren Verzeichnissen (`build.sh` von frank-amiga: `CLEAN=1`). Ändert sich eine Vorgabe, die Build-Verzeichnisse löschen, die sie übernommen haben. Den Wert in der `CMakeCache.txt` des Release-Verzeichnisses prüfen, nicht in CMakeLists.txt.

**Gefunden in:** frank-amiga 2.00-2.02 (`FRANK_USB_HOST`, Z0).

## Composite läuft nur mit 504 MHz

**Symptom.** Ein Composite-Build mit 378 MHz: Auf einem unbewegten Bildschirm ist das Bild in Ordnung, im Spiel flimmert es: einzelne schwarze Zeilen, einige Dutzend pro Sekunde, mehr in der unteren Hälfte.

**Ursache.** tv-software kodiert jede Zeile in einem Timer-Interrupt mit 30 kHz auf Kern 1, der bei 378 MHz den größten Teil dieses Kerns belegt. Eine Firmware mit ihrem Bild im PSRAM kopiert außerdem jede der 240 Zeilen einmal pro Halbbild (16,7 ms) auf Kern 1 ins SRAM. Hält das Spiel auf Kern 0 das PSRAM beschäftigt, sind die Kopien nicht immer fertig, bevor der Kodierer die Zeile braucht: Sie erscheint schwarz. Gemessen auf einem FRANK PGA mit frank-idtech1: 34 verspätete Zeilen pro Sekunde bei 378 MHz (PSRAM 126 MHz), keine bei 504 MHz (PSRAM 168 MHz). Buspriorität für Kern 1 und ein längerer Zeilenring halfen nicht.

**Lösung.** clk_sys 504 MHz für Composite: `frank_video.c` bricht den Build darunter ab (`FRANK_CPU_MHZ < 504`).

**Gefunden in:** frank-idtech1 (2026-11-27).

## HDMI, VGA und Composite teilen sich GPIO12–19 in der M2-Familie

**Symptom.** Ein Treiber bedient einen Anschluss, den die Platine nicht hat, oder zwei Treiber streiten um die Pins.

**Ursache.** FRANK, MegaFRANK, PGA: Dieselben acht Pins speisen HDMI, das VGA-Widerstandsnetz und den Composite-DAC (Synchronisation an base + 6). Kein Detektor kann sagen, was angeschlossen ist.

**Lösung.** Ein Videoausgang pro Build (die Gruppe `shared` in boards/m2.yaml). Next, FZ und Z0 haben nur HDMI.

**Gefunden in:** frank-test.

## Die Konsole ist das eigene USB CDC der Platine, nicht der UART des Probes

**Symptom.** Aus der seriellen Schnittstelle des Debug-Probes kommt nichts; ein dorthin gesendetes ~BOOT~ tut nichts.

**Ursache.** Auf den Prüfständen für M2 und FRANK Next ist der UART des Probes nicht mit der Platine verbunden. Die Konsole ist das USB CDC der Firmware am nativen Port (FRANK_CONSOLE=usb).

**Lösung.** Debug-Images mit USB-Konsole bauen (Standard in den Platinendateien, wo das passt). Die Platine über ihre USB-Seriennummer ansprechen (bench.yaml), nie über einen tty-Namen oder den Port des Probes. Ein HID-Build (nativer USB = Host) hat keine USB-Konsole: zuerst auf einem Build mit Konsole testen.

**Gefunden in:** Prüfstandsnotizen von frank-diablo, frank-war1, frank-war2, frank-react.

## Eine C++-Ausnahme darf nicht im PSRAM liegen

**Symptom.** Die erste Ausnahme, die nach dem Füllen des SRAM-Heaps geworfen wird, dreht sich ewig in __cxa_begin_catch.

**Ursache.** libsupc++ zählt Referenzen mit LDREX/STREX, und STREX ins PSRAM gelingt nie.

**Lösung.** frank-sdk umhüllt __cxa_allocate_exception: nur SRAM (ein NULL von malloc schickt libsupc++ dann in seinen Notfallpool).

**Gefunden in:** frank-ecat.

## Kein DMA ins oder aus dem PSRAM, solange Video läuft

**Symptom.** Das Bild dehnt sich, verschiebt sich um Zeilen, oder der Empfänger verliert für immer die Synchronisation, sobald eine DMA-Kopie das PSRAM berührt.

**Ursache.** Alle DMA-Kanäle teilen sich einen Bus-Master. Ein DMA-Lesen oder -Schreiben, das am QMI (PSRAM) hängt, belegt ihn, und der Videokanal von HSTX/PIO verpasst sein Nachladen. Stacks von Gast-Threads im PSRAM zählen auch.

**Lösung.** DMA- und Zeilenpuffer im SRAM (statisch). PSRAM mit dem Prozessor kopieren. Für DMA aus dem PSRAM ist nur der Streaming-FIFO von XIP sicher (Takt über DREQ). `frank check` markiert Objekte im PSRAM mit Namen, die nach DMA-Puffern aussehen.

**Gefunden in:** frank-castle, frank-react.

## Flash wird mit ausgeschaltetem Quad Enable geliefert

**Symptom.** Eine übertaktete Platine mit PSRAM hängt oder fällt durch den PSRAM-Test; Chargen des Waveshare PiZero mit Flash von Puya.

**Ursache.** QE=0 lässt IO2/IO3 als WP#/HOLD# statt als Datenleitungen, auf einem Bus, den das PSRAM teilt.

**Lösung.** frank_clocks_init() setzt QE einmal (nichtflüchtig) für Winbond, GigaDevice, Puya, Boya, Zbit, XMC, vor jeder Übertaktung, mit dem Einmalschreiber von xrip.

**Gefunden in:** frank-dos, Issue #6, xrip/pico-386.

## Leseverzögerung des Flash: nicht mehr als für die Platine abgestimmt

**Symptom.** Eine Platine startet beim Einschalten, hängt aber nach einem Software-Reset oder liest nach dem Übertakten zufällig falschen Code.

**Ursache.** RXDELAY des QMI zählt halbe Takte von clk_sys in einem 3-Bit-Feld. Die alte Regel (Teiler, +1 über 100 MHz) lief nach Teiler 7 in ein reserviertes Bit über (RXDELAY 0 bei 504/66) und ergab 6 bei /5, mehr als eine halbe SCK-Periode, was einen FRANK Next aufhängte und den Software-Reset eines Core 2 zum Ziegelstein machte.

**Lösung.** frank_flash_set_timing(): die Teilerregel bis 7, darüber die skalierte Verzögerung von boot2, höchstens 7; ein für die Platine abgestimmter Wert (boards/*.yaml flash_rxdelay) geht vor. Für neue Platinen mit der diag-Firmware abstimmen, bevor der Flash-Takt erhöht wird. `~C clocks~` gibt das Timingwort aus (NA: 60007708).

**Gefunden in:** frank-dos, frank-blood, xrip/pico-386.

## Dasselbe Bild im Abstand von 10 s ist eine hängende Platine

**Symptom.** Eine Aufnahme zeigt ein Bild, aber nichts bewegt sich; oder Zähler stehen.

**Ursache.** Ein Hänger, bei dem das Video weiter das letzte Bild ausgibt.

**Lösung.** `frank watch` nimmt zwei Bilder im Abstand von 10 s auf: gleich heißt hängt. Alles stehen lassen und zuerst das Bild reparieren; es nach jedem Flashen und jedem Laden einer Karte oder eines Modus prüfen. Die Bilder selbst ansehen: Ohne Signal zeigt der Adapter seinen eigenen Bildschirm.

**Gefunden in:** frank-amiga, frank-react.

## Jede Firmware muss sich ohne Mensch an der Platine von einem Hänger erholen

**Symptom.** Nach einem missglückten Flashen ist die Platine nicht erreichbar; jemand muss BOOTSEL drücken.

**Ursache.** Kein Watchdog, oder kein sicherer Weg von ihm zurück nach BOOTSEL.

**Lösung.** frank_init() + frank_boot_ok(); die Hauptschleife füttert den Watchdog und setzt einen „Krümel“. Hänger: Watchdog → 8 s abgesicherter Modus gibt Krümel und PC des Hängers aus → BOOTSEL → neu flashen. Drei fehlgeschlagene Starts: BOOTSEL. Jeden Prüfstandsbefehl in ein Timeout packen. Auf FRANK Next geprüft.

**Gefunden in:** frank-ecat, frank-diablo.

## Keine Speicherzuteilung in einem Interrupt-Handler

**Symptom.** Das HDMI-Bild bleibt für immer stehen, während die Firmware Speicher zuteilt.

**Ursache.** Eine Zuteilung im PSRAM läuft 40–90 µs durch die Listen von dlmalloc; mit ausgeschalteten Interrupts hinter der Heap-Sperre verpasste der Zeilen-Interrupt Zeilen.

**Lösung.** Der Heap von frank-sdk hält einen Spinlock bei eingeschalteten Interrupts: Daher darf kein Handler Speicher zuteilen.

**Gefunden in:** frank-ecat.

## HSTX auszuschalten leert seinen FIFO nicht

**Symptom.** HDMI ist für immer weg, nachdem ein Grafikmodus endet (frank-dev: 800x600 aus gfx.c, 4 Bit, Puffer im PSRAM); die Firmware läuft weiter. `~C video~`: Neusynchronisationen und verspätete Interrupts steigen um Hunderte pro Sekunde, Bilder mit vierfacher Rate.

**Ursache.** Eine Neusynchronisation oder ein Moduswechsel bricht beide Zeilen-DMA-Kanäle mitten in der Zeile ab und löscht CSR.EN. Wörter, die schon im FIFO von HSTX liegen, bleiben dort; beim Neustart liest HSTX die übrigen Pixeldaten als Befehle: Zeilen beliebiger Länge, ein zu kurzes Bild, eine neue Neusynchronisation, derselbe Müll wieder. Einmal begonnen, erhält es sich selbst.

**Lösung.** Bei einer Neusynchronisation den HSTX-Block zurücksetzen (RESETS_RESET_HSTX), während DMA steht, dann seine Register zurückschreiben (CSR, BIT0..7, EXPAND_SHIFT, EXPAND_TMDS): drivers/video/hstx/psx_video.c hstx_resync.

**Gefunden in:** frank-dev.

## Interrupt-Handler dürfen den Flash nicht anfassen

**Symptom.** Das Video bleibt für immer stehen, wenn Kern 0 beschäftigt ist, oder der Ton knackt unter Last.

**Ursache.** Wenn Kern 0 XIP auslastet, verpasst ein Interrupt, der Code aus dem Flash holt (memcpy/memset von newlib aus libg.a, irq_set_pending, 64-Bit-Division), seine Frist, und eine DMA-Kette verpasst ihr Nachladen.

**Lösung.** Handler und alles, was sie aufrufen, sind __not_in_flash_func; das Linkerskript von frank-sdk legt mem* (libc.a und libg.a) und die 64-Bit-Divisionen ins RAM. `frank check ELF handler...` listet, was ein Handler im Flash erreicht; auch eine Hilfsfunktion, die der Compiler nicht eingebettet hat, landet dort ([sram-code-calls-flash-clone](gotchas#a-static-inline-called-twice-leaves-sram-for-flash)).

**Gefunden in:** frank-blood, frank-diablo.

## Ein Lader startet auf dem Stack der Firmware: das obere Ende des RAM frei halten

**Symptom.** Eine aus dem Dateimanager von murmulator-os2 geschriebene Firmware („flash and run .uf2“) startet nie: Jedes Mal kehrt MOS2 zurück. Dasselbe Image startet aus frank-kickstart und aus BOOTSEL.

**Ursache.** MOS2 schreibt das Image, nachdem es den Reset-Vektor in Sektor 0 durch seinen eigenen ersetzt hat, bewahrt den ursprünglichen Sektor 0 am Ende des Flash auf und startet auf dem *anfänglichen Stackzeiger* der Firmware (dem ersten Wort von Sektor 0: `__StackTop`). Sein Wort „Firmware starten“ liegt in den letzten 8 Byte des RAM (0x2007FFF8); der Startcode des Laders legt Daten auf den Stack der Firmware, bevor er dieses Wort liest. Mit dem Stackende von frank-sdk bei 0x20080000 löschten diese Schreibvorgänge es. frank-kickstart ersetzt den Stackzeiger durch seinen eigenen und benutzt die Scratch-Register des Watchdogs, daher sah es das nie.

**Lösung.** `ld/memmap_frank.ld` lässt die letzten 256 Byte des RAM außerhalb von `STACK_RAM` (`32k - 256`), sodass `__StackTop` = 0x2007FF00 ist. Eine Firmware mit eigenem Linkerskript muss dasselbe tun und die Größe von `.stack_dummy` aus `LENGTH(STACK_RAM)` nehmen, nicht aus einer Zahl. Für kickstart und MOS2 braucht es sonst nichts: Beide springen zum Reset-Vektor des aufbewahrten Sektors 0, mit der Vektortabelle der Firmware bei 0x10000000.

**Gefunden in:** frank-carma (2026-12-07), aus `src/app.c` und `main.cpp` von MOS2 und dem Sektor 0 des Images.

## Die Verbindung zwischen Master und Slave braucht eine ganze PIO mit GPIO-Basis 16

**Symptom.** Der Slave antwortet nie; er wirkt tot.

**Ursache.** Bus B reicht bis GPIO39, daher braucht seine PIO-Instanz pio_set_gpio_base(16), wodurch Pins unter 16 auf dieser Instanz unerreichbar werden. Sie mit HDMI/I2S/SD zu teilen, scheitert stillschweigend (PICO_ERROR_BAD_ALIGNMENT).

**Lösung.** Die Platinendateien geben der Verbindung eine eigene PIO (NA, NB: PIO2); gen_boards.py lehnt eine PIO ab, deren Pins nicht in ein Fenster von 32 Pins passen. Beide Hälften laufen mit demselben clk_sys (auch das wird geprüft).

**Gefunden in:** frank-dos, frank-react, frank-blood.

## NES-Gamepad: Takt an GPIO20, Latch an GPIO21

**Symptom.** Der Gamepad-Dialog sieht keine einzige Taste.

**Ursache.** Takt und Latch vertauscht: Der 4021 bekam den Latch-Puls dort, wo er Takte erwartete.

**Lösung.** Die Pins kommen aus boards/m2.yaml (nespad.clk 20, latch 21). Nie neu eintippen.

**Gefunden in:** frank-test.

## Master des Next: SWD mit 1 MHz, keine Resets

**Symptom.** Reset/Halt über openocd hängt den Debug-Port auf; ein abgebrochenes Flashen über SWD endete in einer Startschleife, aus der SWD nicht mehr half.

**Ursache.** Störungen von HDMI auf dem SWD des Masters; Resets über den Probe lassen die Chips in schlechtem Zustand.

**Lösung.** Über picotool per USB flashen (frank flash). SWD nur zum Lesen des Speichers ohne Anhalten oder für einen Neustart des Boot-ROM in BOOTSEL; 1 MHz auf dem Master.

**Gefunden in:** frank-react, frank-amiga.

## Wenn zwei Quellen sich bei einem Pin widersprechen: anhalten

**Symptom.** Eine Platinendatei würde zwei Funktionen auf einen GPIO legen.

**Ursache.** Portierungen kopieren Pintabellen voneinander samt Kommentaren (die NES-Pins für Pico DV in pico-speccy tragen UEXT-Kommentare einer Olimex-Platine und landen mitten in den HDMI-Pins).

**Lösung.** gen_boards.py lehnt den Konflikt ab. Die Pins aus der KiCad-Netzliste nehmen (kicad-cli sch export netlist, wie frank-test es tut); die Platine in boards/unverified/ halten, bis der Schaltplan die Frage entscheidet.

**Gefunden in:** frank-sdk.

## Das Flash-Timing muss beim PLL-Wechsel zu beiden Frequenzen passen

**Symptom.** Absturz während set_sys_clock_khz() beim Start auf FRANK Next.

**Ursache.** set_sys_clock_khz() lässt clk_sys vom USB-PLL mit 48 MHz laufen, während es den System-PLL einstellt. Ein Timing für 504 MHz (/4, Verzögerung 5) liest bei 48 MHz falsch.

**Lösung.** frank_clocks_init() setzt vor dem Wechsel /5 mit Verzögerung 3 (passt für beide) und danach das endgültige Timing.

**Gefunden in:** frank-shadowwarrior.

## SDK 2.2 führt .preinit_array auf Kern 1 erneut aus

**Symptom.** Busfehler beim Start von Kern 1, C++-Objekte gelöscht.

**Ursache.** Jeder Eintrag von .preinit_array nach der Marke des SDK läuft beim Start von Kern 1 auch dort; die PSRAM-Initialisierung dort programmiert das QMI unter Kern 0 neu und nullt .psram_bss.

**Lösung.** Die frühe Initialisierung von frank-sdk ist ein Konstruktor (Priorität 101), der auf Kern 1 sofort zurückkehrt. Eine numerische Preinit-Priorität umgeht Kern 1, läuft aber, bevor der Koprozessor eingeschaltet ist (Code mit float stürzt mit NOCP ab).

**Gefunden in:** frank-blood.

## picotool load scheitert an der Prüfung: Das PSRAM hängt und treibt den Bus

**Symptom.** In BOOTSEL liest sich der Flash verrauscht (jedes Mal anders); `picotool load` meldet eine Abweichung; die Platine scheint beim Start zu hängen.

**Ursache.** GPIO47 (CS1 des PSRAM) ist im Reset nach unten gezogen, und ein PSRAM, das mitten in einer Transaktion hängt (ein Hardware-Watchdog-Reset im QPI-Modus), treibt die gemeinsamen QSPI-Datenleitungen.

**Lösung.** Ein no_flash-Programm ins RAM laden, das GPIO47 auf High setzt, dann reset_usb_boot; danach besteht das Flashen die Prüfung. Ohne dieses Programm: alle Leitungen von der Platine nehmen (USB, SWD und UART des Probes halten sie unter Strom), für einige Sekunden. Vorbeugung: überall frank_reboot(); der Hängewächter erkennt einen Hänger und startet 300 ms vor dem Auslösen des Hardware-Watchdogs selbst über frank_reboot() neu, mit dem PSRAM zurück im SPI-Modus.

**Gefunden in:** frank-react, frank-war1 (tools/psram_unstick), frank-blood (M2).

## Enge PSRAM-Schleifen auf Kern 0 lassen die Bildausgabe aus dem PSRAM hungern

**Symptom.** Streifen des Bildes verschieben sich um einige Zeilen, während Kern 0 PSRAM kopiert oder füllt.

**Ursache.** Die Zeilenabrufe von Kern 1 aus dem PSRAM warten hinter dem QMI-Verkehr von Kern 0.

**Lösung.** Bildspeicher im SRAM (der frank_video-Modus ist 320x240 im SRAM); wo ein Bildschirm im PSRAM liegen muss, die Schleife nach Zeilen takten (Video_PsramPace in frank-castle) und nie periodisch neu zeichnen.

**Gefunden in:** frank-castle.

## Jeder Software-Neustart holt das PSRAM zuerst aus dem QPI-Modus

**Symptom.** Nach einem Warmstart (Watchdog, ~RST~, picotool) hängt der Chip bis zum Ausschalten im Boot-ROM; oder das PSRAM liest Müll.

**Ursache.** Das PSRAM behält den QPI-Modus bei einem Chip-Reset, der ihm nicht den Strom nimmt. Ein PSRAM im QPI-Modus auf dem gemeinsamen QSPI-Bus verdirbt die Flash-Prüfung des Boot-ROM.

**Lösung.** Nur über frank_reboot()/frank_reboot_clean() neu starten: Kern 1 wird zwangsweise angehalten, Interrupts werden ausgeschaltet, das PSRAM kommt in den SPI-Modus (F5h, 66h, 99h), Takte und Flash-Timing kehren zum Startzustand zurück. frank_psram_init() setzt den Chip ebenfalls zurück, bevor es QPI einschaltet. Geprüft: 20 von 20 Warmstarts auf FRANK Next.

**Gefunden in:** frank-ecat, frank-castle, frank-quake2, frank-shadowwarrior.

## Nachsehen, was auf der Platine ist, bevor man sie flasht

**Symptom.** Die Firmware eines anderen Projekts überschrieben, oder ein M2-Image auf dem Next.

**Ursache.** Eine Prüfstandsplatine dient mehreren Projekten; ein cmake von Hand ohne -DFRANK_BOARD baut für die Standardplatine.

**Lösung.** Zuerst `frank-dev board_info`; mit der Platine im Befehl bauen (./build.sh NA); Images heißen <board>_<name>.uf2, damit ein falsches auffällt.

**Gefunden in:** frank-react, frank-dos.

## Kurze enums: nie in einer Struktur, die mit anderem Code geteilt wird

**Symptom.** Eine aus Spieldaten gelesene oder einem Treiber übergebene Struktur hat das falsche Layout; der Linker warnt vor enum-Größen.

**Ursache.** arm-none-eabi verwendet standardmäßig kurze enums, und newlib/SDK sind so gebaut. Spielcode, der Strukturlayouts aus Daten liest, braucht -fno-short-enums; beides in einer Struktur zu mischen, bricht stillschweigend.

**Lösung.** frank_no_short_enums(target sources...) nur für solchen Code; gemeinsame Strukturen benutzen uint8_t/uint16_t statt eines enum-Typs.

**Gefunden in:** frank-castle.

## Eine zweimal aufgerufene static-inline-Funktion wandert vom SRAM ins Flash

**Symptom.** Eine Bildausgabe- oder andere SRAM-Schleife wird nach einer Änderung an anderer Stelle langsamer, und nur unter Last: Ein PIO-HDMI-Bild fällt für eine Sekunde aus, sobald sich auf dem Bildschirm viel ändert, weil Zeilen beginnen, bevor sie aufgebaut sind.

**Ursache.** `__not_in_flash_func` gilt für die markierte Funktion, nicht für das, was sie aufruft. Eine große `static inline`-Hilfsfunktion wird eingebettet, solange sie nur einen Aufrufer hat; kommt ein zweiter dazu, behält GCC unter Umständen eine eigenständige Kopie (`name.constprop.0`, `.isra`, `.part`, `.cold`), und die landet in `.text`, im Flash. Die SRAM-Schleife ruft jetzt über ein Veneer ins Flash, und da sich PSRAM und Flash den XIP-Cache teilen, brauchten ihre Zeilen ~18% länger.

**Lösung.** `__attribute__((always_inline))` an der Hilfsfunktion, oder nur eine Aufrufstelle, oder die Hilfsfunktion selbst als `__not_in_flash_func`. `frank check ELF` meldet es (`sram-calls-flash-clone`: ein Veneer im SRAM zu einem Compiler-Klon im Flash).

**Gefunden in:** frank-amiga 2.02 (Scanlines gaben `tl_active` in `video_pio.c` einen zweiten Aufrufer).

## Einige KB des SRAM-Heaps frei halten

**Symptom.** Die Platine hängt vor dem HDMI-Bild nach einer kleinen Änderung, die statische Daten hinzugefügt hat.

**Ursache.** Zuteilungen beim Start nahmen den ganzen SRAM-Heap („0 KB free“).

**Lösung.** `~C mem~` nach jeder Änderung, die SRAM vergrößert; große, selten benutzte statische Daten nach .psram_bss verlegen (FRANK_PSRAM_BSS). `frank check` warnt unter 4 KB Rest.

**Gefunden in:** frank-dos.

## Der 4-KB-Hauptstack des SDK läuft in den Stack von Kern 1 über

**Symptom.** HDMI stirbt oder Kern 1 stürzt ab, sobald Kern 0 tief geht (der Renderer eines Spiels).

**Ursache.** Das SDK legt den Stack von Kern 0 in SCRATCH_Y (4 KB), direkt hinter den Stack von Kern 1 in SCRATCH_X.

**Lösung.** Das Linkerskript von frank-sdk: ein 32-KB-Hauptstack in einem eigenen Bereich bei 0x20078000; der Stack von Kern 1 im Haupt-RAM (frank_launch_core1, 16 KB, mit Höchststandmarke).

**Gefunden in:** frank-blood.

## Auf einem Testbildschirm soll sich etwas bewegen

**Symptom.** `frank watch` sagt „hängt“, obwohl die Konsole antwortet.

**Ursache.** Die Hängerprüfung vergleicht zwei Bilder im Abstand von 10 s; ein unbewegtes Testbild ist ebenfalls gleich.

**Lösung.** Jedes Beispiel von frank-sdk bewegt etwas (ein Quadrat, der laufende Balken von diag), daher bedeutet „hängt“ immer einen Hänger.

**Gefunden in:** frank-sdk.

## tuh_task aus der Hauptschleife aufrufen, begrenzt

**Symptom.** Kern 0 erstarrt für immer, wenn am USB-C-Port ein anderer Host (PC) hängt.

**Ursache.** TinyUSB zählt Geräte mit blockierenden Wartezeiten auf; ein Gerät, das nie fertig aufgezählt wurde, hielt es in einer Schleife innerhalb des Timer-Interrupts.

**Lösung.** frank_usb_poll(task): aus der Hauptschleife, mit einem Wecker von 1 s, der den USB-Interrupt abschaltet, wenn der Aufruf blockiert.

**Gefunden in:** frank-ecat, frank-diablo.

## Ein Logitech-Empfänger fällt beim Einschalten einmal ab: USB 3 s lang abfragen

**Symptom.** Eine USB-Tastatur (ein Logitech-Unifying-Empfänger, 046D:C534, hinter einem Hub) ist in etwa jedem zweiten Start bis zum nächsten Einschalten tot, in einer Firmware, die ihre Hauptschleife direkt nach dem Start beginnt. Dieselbe Tastatur funktioniert immer dort, wo zuerst die Startbildschirme laufen.

**Ursache.** Beim Einschalten wird der Empfänger aufgezählt, sendet einen Report, fällt dann vom Bus ab und kommt zurück: Der Hub meldet eine Verbindungsänderung an seinem Port. Lief die Hauptschleife schon (sie fragte tuh_task nur alle paar Millisekunden ab und gar nicht, während sie startete), zählte TinyUSB ihn nie neu auf. Das alte Gerät bleibt unter seiner Adresse „eingehängt“, seine Endpunkte werden abgefragt, aber niemand antwortet, daher zeigt sich kein Fehler. Über SWD zu sehen: die HID-Schnittstelle eingehängt, die Endpunkte scharf, die Ereigniswarteschlange leer, der letzte Portzustand des Hubs „connected, not enabled, connection change“.

**Lösung.** Nach dem Start 3 s lang den USB-Host ohne Pausen abfragen (tuh_task alle paar hundert Mikrosekunden), bevor die Hauptschleife beginnt. Nur häufigeres Abfragen innerhalb der Schleife half nicht.

**Gefunden in:** der Player von frank-dev (auf der Platine gemachte UF2), FRANK PGA (2026-12-08).

## Der Video-Interrupt gehört Kern 1: dort nie Interrupts maskieren

**Symptom.** Kein Signal, für immer, nach einem kurzen kritischen Abschnitt oder einer zusätzlichen DMA-Übertragung.

**Ursache.** Der Ping-Pong-DMA-Interrupt von pico_hdmi kann keinen Interrupt verpassen: Einer verpasst, und die Synchronisation ist für immer weg. Eine winzige zusätzliche Übertragung pro Zeile endet, bevor der Interrupt den anderen Kanal wieder scharf macht. Ein I2S-DMA-Interrupt auf demselben Kern bricht das Timing.

**Lösung.** frank_video_start() auf Kern 1; dort kein save_and_disable_interrupts; schwarze Ränder direkt in der Zeile im SRAM; der I2S-Interrupt auf Kern 0. Das DMA von HSTX liest eine Zeile ein bis zwei Zeilen nach seinem Rückruf: zwei oder mehr Plätze Vorrat halten (frank_video benutzt vier).

**Gefunden in:** frank-castle.

## Nach einem Warmstart: XIP-Cache geleert, Spannung zurück auf 1,10 V

**Symptom.** Der Start stürzt auf FRANK Next manchmal nach einem Neustart durch Watchdog oder BOOTSEL ab, nie nach einem Kaltstart.

**Ursache.** Der Regler behält bei solchen Neustarts 1,65 V, und die Taktkonfiguration des SDK lief dann mit der falschen Spannung; veraltete XIP-Cachezeilen des vorigen Images; ein schnelles Flash-Timing, das das Boot-ROM hinterlassen hat.

**Lösung.** frank-sdk führt frank_xip_fresh (runtime init 00001) und frank_flash_safe_timing (00499) vor der Taktkonfiguration des SDK aus.

**Gefunden in:** frank-duke3d, frank-shadowwarrior.

## Den eigenen Zustand in Watchdog-Scratch 0–3 ablegen, nie in 4–7

**Symptom.** Ein Wert, der vor einem Neustart in ein Scratch-Register des Watchdogs geschrieben wurde, ist danach weg.

**Ursache.** Scratch 4–7 gehören dem Boot-ROM (sein Neustartvektor); watchdog_reboot(0, 0, ...) aus dem SDK löscht Scratch 4.

**Lösung.** Die Plattform von frank-sdk benutzt Scratch 0, 5 und 6; der Zustand der Firmware gehört in 1–3 (examples/diag legt seine Tonwahl in 2 ab).

**Gefunden in:** frank-sdk (examples/diag auf FRANK Next).

## Waveshare PiZero (Z0): HDMI nur über den PIO-Treiber aus frank-quake2

**Symptom.** Kein Signal auf dem Z0, obwohl der PIO-Strom richtig aussieht.

**Ursache.** Seine HDMI-Pins (GPIO32–39) erreicht HSTX nicht; das PIO-Backend aus pico-speccy erfasst den Empfänger dort nie (Ursache nicht gefunden).

**Lösung.** frank-sdk benutzt für Z0 hdmi_pio (aus frank-quake2): 320x240 mit 8 Bit verdoppelt, Ton in den Austastlücken. Es belegt ganz SCRATCH_X und einen Teil von SCRATCH_Y.

**Gefunden in:** frank-ecat, frank-quake2.
