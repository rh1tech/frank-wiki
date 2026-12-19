---
title: SDK (MURR)
description: MURR (frank-sdk), die gemeinsame Grundlage der Firmwares für RP2040/RP2350: Platinen, Plattform, Treiber, Prüfstand.
source: bf20b478e0c3
---

Im Baum heißt es weiterhin frank-sdk: Submodulpfad, CMake, C-API, MCP-Server
und Dokumentation behalten diesen Namen.

Die gemeinsame Grundlage der Firmwares für RP2040/RP2350 auf Platinen von FRANK,
Murmulator, Olimex, Waveshare, Adafruit und anderen: Platinenbeschreibungen, die
Plattform (Takt, PSRAM, Heap, Konsole, Neustart und Wiederherstellung nach
Hängern), Treiber, Beispiele, die hart erarbeiteten Lektionen des ganzen
Platinenparks und MCP-Server, die Firmwares auf dem Prüfstand bauen, flashen und
prüfen.

| Ziel | Platine | Video | Ton | Eingabe |
|---|---|---|---|---|
| `M2` | FRANK M2 / Belegung Murmulator 2.0 (FRANK, PGA, MegaFRANK, miniFRANK) | HDMI (HSTX oder PIO), VGA, Composite | I2S, PWM, HDMI | USB, PS/2, NES |
| `M1` | Murmulator 1.x + Pico 2 („M1P2“) | HDMI (PIO) | I2S, PWM, HDMI | USB, PS/2, NES |
| `NA` + `SL` | FRANK Next Revision A (1.xx), Master + Slave (früher `NX`) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (Hub) |
| `NB` + `SB` | FRANK Next Revision B (2.xx), Master + Slave; noch keine Platine gebaut (die Verbindung des Slaves ist gespiegelt geroutet: umgekehrte Belegung von drivers/link) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (Hub) |
| `FZ` | FRANK Z0 | HDMI (HSTX) | TLV320 (I2S), PCM5122 DAC HAT, HDMI | PIO-USB |
| `FN` | FRANK Nano | HDMI (HSTX) | HDMI | PIO-USB |
| `Z0` | Waveshare RP2350-PiZero | HDMI (PIO) | PCM5122 DAC HAT, I2S-Modul, PWM, HDMI | USB / PIO-USB (PS/2, wenn nicht PIO-USB), NES |
| `DV` | Pimoroni Pico DV Demo Base + Pico Plus 2 (DVp2, die Prüfstandsplatine von pico-amiga) | HDMI (PIO) | I2S (PCM5100A), PWM, HDMI | USB, PS/2 |
| `PC` | Olimex PICO-PC + Pico 2 | HDMI (HSTX), VGA | PWM, HDMI | USB, PS/2, NES |
| `TW` | UKTailwind Pico Computer 3, **instabil** (läuft nicht mit 504 MHz; cmake lehnt sie ohne `-DFRANK_ALLOW_UNSTABLE=ON` ab) | HDMI (HSTX) | PCM5102A (I2S), HDMI | USB (Hub); PS/2, NES an ihrer E/A-Leiste |
| `OL` | Olimex RP2350pc (eigener RP2350B; nicht der Träger PICO-PC) | HDMI (HSTX, eigene Paarreihenfolge) | ES8311 (I2S), HDMI | USB (Hub) |
| `AF` | Adafruit Fruit Jam (hier noch nicht in Betrieb genommen) | HDMI (HSTX) | TLV320 (I2S), HDMI | PIO-USB |
| `GA`, `GB`, `XT` | jede Platine der Auswahl, zur Laufzeit erkannt (Images von frank-test; XT = xt8086, ohne Konsole) | wie die Firmware | wie die Firmware | wie die Firmware |
| `M1P1`, `M2P1`, `PCP1`, `Z0P1` | dieselben Träger (Murmulator 1.x, 2.0, Olimex PICO-PC, Waveshare RP2040-PiZero) mit einem Pico mit RP2040; Inbetriebnahme läuft, hier noch nicht in Betrieb ([RP2040-Video](sdk/rp2040-video)) | HDMI, DVI (PIO); VGA (außer Z0P1); Composite (M1P1, M2P1) | in Arbeit | in Arbeit |
| `HOST` | der Rechner (SDL2): `cmake -S host -DAPP_DIR=...` | ein Fenster | SDL | Tastatur, Maus |

Jeder HDMI-Ausgang überträgt Ton (Dateninseln) oder arbeitet als DVI
(`frank_video_set_dvi`); eine Platine mit HSTX-Pins kann auch über PIO laufen
(`-DFRANK_HDMI_BACKEND=pio`). Jede Platine mit HDMI kann
`-DFRANK_HDMI_BACKEND=lut` nehmen: ein tabellengestütztes PIO-HDMI (die
Bildausgabe von pico-amiga), das den ganzen Moduskatalog, das Fenster und die
Zeilenformate des HSTX-Treibers auf PIO-Pins ausführt, während die Firmware den
Zeilenbauer auf dem Videokern antreibt (`frank_video_pump()`); sein SRAM wird
mit drei Parametern eingestellt ([Bauen](sdk/building)). Jede Platine mit HDMI
kann `-DFRANK_HDMI_BACKEND=murm` nehmen: ein einfaches PIO-DVI aus murm386 (ohne
Dateninseln, Präambeln und Schutzbänder) für ältere DVI-Monitore, die die beiden
anderen verlieren; ohne HDMI-Ton. `boards/unverified/` ist für eine Platine,
deren Quellen einander widersprechen, bis ein Lauf auf dem Prüfstand die Frage
entscheidet.

`boards/fleet/` ist die Laufzeitseite: jede Platine, die frank-test erkennen
kann (14 und eine Rückfallplatine), ihre vollständige Pinbelegung, ihre
Fähigkeiten und ihre Pinsignatur, erzeugt in die C-Tabelle `frank_fleet` und Pin
für Pin mit dem Build-Ziel abgeglichen, unter dem jede läuft
([Platinenpark](sdk/fleet)).

Die Pins stehen nur in [`boards/*.yaml`](https://github.com/rh1tech/murr/tree/main/boards);
`tools/gen_boards.py` prüft sie (kein Pin doppelt, jede PIO innerhalb eines
GPIO-Fensters, beide Hälften eines Paars mit demselben Takt) und erzeugt die
Platinen-Header, die [Pintabellen](sdk/boards) und die Daten für MCP.

## Benutzung

- Eine neue Firmware: [neue Firmware](sdk/new-firmware)
- Der Prüfstand: [Prüfstand](sdk/bench)
- Bevor man irgendetwas debuggt: [Stolperfallen](sdk/gotchas)
- Bibliotheken und Build-Optionen: [Bauen](sdk/building)
- Woher jede Datei stammt: [Herkunft](sdk/provenance)
- Die ganze Dokumentation: [unten](#dokumentation)

## MCP

```
cd mcp && python3 -m venv .venv && .venv/bin/pip install -e ".[test]"
```

- `frank-docs` (nur lesend): Platinen, Pins, C-API, Beispiele, Stolperfallen, das Konsolenprotokoll.
- `frank-dev`: Zustand des Prüfstands, Bauen, ELF-Prüfung, Flashen, Konsole, Bild- und Tonaufnahme, neue Firmware.

## Bibliotheken

| Bibliothek | Header | Was |
|---|---|---|
| `frank_platform` | `frank/platform.h` | Takt, PSRAM, Heap, Konsole, Neustart, Wiederherstellung nach Hängern (immer gebunden) |
| `frank_video` | `frank/video.h` | 320x240 mit 8 Bit auf HDMI (HSTX/PIO), VGA oder Composite; Ton über HDMI; auf HSTX ein Moduskatalog (720x576@50, 800x600), ein Fenster und Zeilen im eigenen Format der Firmware |
| `frank_audio` | `frank/audio.h` | I2S (+TLV320), PWM, HDMI: ein Ringpuffer |
| `frank_storage` | `frank/storage.h`, `frank/launch.h` | microSD über SPI (hohe Geschwindigkeit) oder SDIO, FatFs R0.16; ein USB-Stick als Laufwerk `1:` (`FRANK_USB_MSC`); UF2-Firmwares von der Karte starten (`LAUNCHER_KB`) |
| `frank_input` | `frank/input.h` | USB-Host (nativ oder PIO-USB), PS/2, NES-Gamepads |
| `frank_link` | `frank/link.h` | die Verbindung zwischen Master und Slave beim Next |

## Danksagungen

SDK und USB
- **Raspberry Pi Ltd**: [Pico SDK](https://github.com/raspberrypi/pico-sdk);
  das Linkerskript `ld/memmap_frank.ld` baut auf seinem `memmap_default.ld` auf
- **Ha Thach und die Mitwirkenden von TinyUSB**: [TinyUSB](https://github.com/hathach/tinyusb)
  0.21.0, wie pico-speccy es einbindet, mit dessen Korrekturen
- **sekigon-gonnoc**: [Pico-PIO-USB](https://github.com/sekigon-gonnoc/Pico-PIO-USB)
- **Ryan Wendland**: der XInput-Host-Treiber aus [usb64](https://github.com/Ryzee119/usb64)
- **Fruit-Bat**: der Parser für HID-Report-Deskriptoren (`hid_ri`, `hid_rip`)
- **drewpo28**: HidPadLayout aus pico-speccy, die Grundlage des Decoders für
  USB-Gamepad-Deskriptoren (`hid_pad_layout`)

Video
- **fliperama86**: pico_hdmi, die Grundlage des HSTX-HDMI-Treibers
- **Miroslav Nemecek (Panda38)**: DispHSTX aus
  [PicoLibSDK](https://github.com/Panda381/PicoLibSDK), VGA über HSTX
- **DnCraptor**: das einfache PIO-DVI aus [murm386](https://github.com/DnCraptor/murm386)
  (`drivers/video/murm`) und der Ansatz für DVI in den anderen HDMI-Treibern
- **Das Projekt Murmulator**: vga-nextgen, der Aufbau des PIO-VGA-Treibers; die
  Scancode-Tabellen der PS/2-Tastaturbibliothek

Speicher
- **ChaN**: [FatFs](http://elm-chan.org/fsw/ff/) R0.16
- **Rabbit Hole Computing**: SDIO_RP2350, der SDIO-Kartentreiber
- **Elehobica**: der SPI-Treiber für SD-Karten
- **Doug Lea**: dlmalloc 2.8.6
- **xrip**: flash-config aus pico-386 (Flash-Timing und das Schreiben von Quad
  Enable); mit DnCraptor die Art, wie pico-launcher UF2 von der Karte startet

Eingabe
- **shuichitakano und fhoedemakers**: der NES/SNES-Gamepadtreiber aus
  [pico-infonesPlus](https://github.com/fhoedemakers/pico-infonesPlus)

MURR
- **Mikhail Matveev** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): das SDK,
  die Platinendateien und die Parktabelle, die Plattform, die Einbindung der
  Treiber, die Beispiele und die MCP-Server; zusammengetragen aus den
  FRANK-Firmwares (frank-dos, frank-ecat, frank-quake2, frank-diablo,
  frank-blood, frank-duke3d, frank-war2, frank-test und weiteren). Woher jede
  Datei stammt, steht in der [Herkunft](sdk/provenance).

## Lizenz

MIT, siehe [LICENSE](https://github.com/rh1tech/murr/blob/main/LICENSE). Fremdcode behält seine Lizenz (dort angegeben).

## Dokumentation

| Seite | Was |
|---|---|
| [Neue Firmware](sdk/new-firmware) | eine neue Firmware aus der Vorlage, der Aufbau von `main()` |
| [Bauen](sdk/building) | Bibliotheken, Build-Optionen, der Build für den Rechner |
| [Prüfstand](sdk/bench) | Flashen, Konsole, Bild und Ton prüfen, Wiederherstellung |
| [Build-Ziele](sdk/boards) | eine Seite je Ziel: Pins, Takt, Konsole, PIO-Plan (erzeugt) |
| [Platinenpark](sdk/fleet) | die Laufzeitbeschreibungen der Platinen von frank-test und das Ziel, unter dem jede läuft (erzeugt) |
| [Stolperfallen](sdk/gotchas) | Lektionen des Platinenparks: Symptom, Ursache, Lösung |
| [Herkunft](sdk/provenance) | woher jede Datei stammt, was zusammengeführt wurde, was auf Hardware geprüft ist |
| [inventory.md](https://github.com/rh1tech/murr/blob/main/docs/inventory.md) | Abweichungen zwischen den Kopien im Park (`tools/inventory.py`) |
| [Lizenzprüfung](sdk/licence-audit) | Herkunft und Lizenz jedes Treibers |
| [migrations/frank-test.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/frank-test.md) | frank-test auf frank-sdk umstellen: der Plan |
| [migrations/video-v2.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/video-v2.md) | der Videotreiber, erweitert für PAL-Emulatoren (pico-amiga, pico-speccy): Modi, Fenster, Zeilen; der Plan und seine Etappen |
| [migrations/pico-amiga-drivers.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/pico-amiga-drivers.md) | die übrigen Treiber gegenüber pico-amiga und pico-speccy: Entscheidungen des Eigentümers, was zu erweitern ist |

Die C-API ist in den Headern beschrieben: `platform/include/frank/*.h`,
`drivers/*/include/frank/*.h` (der MCP frank-docs liefert sie mit dem Befehl `api`).
