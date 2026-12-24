---
title: SDK (MURR)
description: MURR (frank-sdk), η κοινή βάση του firmware για RP2040/RP2350: πλακέτες, πλατφόρμα, οδηγοί, ο πάγκος.
source: bbdc099b57d7
---

Μέσα στο δέντρο ονομάζεται ακόμη frank-sdk: η διαδρομή του submodule, το CMake, το C API, οι MCP servers και η τεκμηρίωση κρατούν αυτό το όνομα.

Η κοινή βάση του firmware RP2040/RP2350 για πλακέτες FRANK, Murmulator, Olimex, Waveshare, Adafruit και άλλες: ορισμοί πλακετών, η πλατφόρμα (ρολόγια, PSRAM, heap, κονσόλα, επανεκκίνηση και ανάκαμψη από κόλλημα), οδηγοί, παραδείγματα, τα μαθήματα που έμαθε με κόπο ο στόλος, και MCP servers που χτίζουν, γράφουν και ελέγχουν firmware στον πάγκο.

| Στόχος | Πλακέτα | Βίντεο | Ήχος | Είσοδος |
|---|---|---|---|---|
| `M2` | Ακροδέκτες FRANK M2 / Murmulator 2.0 (FRANK PGA, Oldskool, Mini; οι παλιότερες FRANK, MegaFRANK, miniFRANK) | HDMI (HSTX ή PIO), VGA, composite | I2S, PWM, HDMI | USB, PS/2, NES |
| `M1` | Murmulator 1.x + Pico 2 ("M1P2") | HDMI (PIO) | I2S, PWM, HDMI | USB, PS/2, NES |
| `NA` + `SL` | FRANK Next αναθ. A (1.xx), master + slave (παλιότερα `NX`) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (hub) |
| `NB` + `SB` | FRANK Next αναθ. B (2.xx), master + slave (η σύνδεση του slave είναι καλωδιωμένη κατοπτρικά: η αντίστροφη διάταξη του drivers/link) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (hub) |
| `FZ` | FRANK Z0 | HDMI (HSTX) | TLV320 (I2S), PCM5122 DAC HAT, HDMI | PIO-USB |
| `FN` | FRANK Nano | HDMI (HSTX) | HDMI | PIO-USB |
| `Z0` | Waveshare RP2350-PiZero | HDMI (PIO) | PCM5122 DAC HAT, μονάδα I2S, PWM, HDMI | USB / PIO-USB (PS/2 όταν δεν υπάρχει PIO-USB), NES |
| `DV` | Pimoroni Pico DV Demo Base + Pico Plus 2 (DVp2, η πλακέτα πάγκου του pico-amiga) | HDMI (PIO) | I2S (PCM5100A), PWM, HDMI | USB, PS/2 |
| `OP` | Olimex PICO-OP + Pico 2 | HDMI (HSTX), VGA | PWM, HDMI | USB, PS/2, NES |
| `TW` | UKTailwind Pico Computer 3 — **ασταθής** (δεν τρέχει στα 504 MHz· το cmake την απορρίπτει χωρίς `-DFRANK_ALLOW_UNSTABLE=ON`) | HDMI (HSTX) | PCM5102A (I2S), HDMI | USB (hub)· PS/2, NES στον κονέκτορα I/O της |
| `OL` | Olimex RP2350pc (με δικό της RP2350B· όχι η βάση PICO-PC) | HDMI (HSTX, δική της σειρά ζευγών) | ES8311 (I2S), HDMI | USB (hub) |
| `AF` | Adafruit Fruit Jam (δεν έχει τρέξει ακόμη εδώ) | HDMI (HSTX) | TLV320 (I2S), HDMI | PIO-USB |
| `GA`, `GB`, `XT` | οποιαδήποτε πλακέτα της συσκευασίας, αναγνωρίζεται κατά την εκτέλεση (τα image του frank-test· XT = xt8086, χωρίς κονσόλα) | του firmware | του firmware | του firmware |
| `M1P1`, `M2P1`, `OPP1`, `Z0P1` | οι ίδιες βάσεις (Murmulator 1.x, 2.0, Olimex PICO-OP, Waveshare RP2040-PiZero) με Pico RP2040· αρχικό στάδιο, δεν έχουν τρέξει ακόμη εδώ ([βίντεο RP2040](rp2040-video)) | HDMI, DVI (PIO)· VGA (όχι Z0P1)· composite (M1P1, M2P1) | εκκρεμεί | εκκρεμεί |
| `HOST` | ο υπολογιστής (SDL2): `cmake -S host -DAPP_DIR=...` | παράθυρο | SDL | πληκτρολόγιο, ποντίκι |

Κάθε έξοδος HDMI μεταφέρει ήχο (data islands) ή λειτουργεί ως DVI (`frank_video_set_dvi`)· μια πλακέτα με ακροδέκτες HSTX μπορεί να χρησιμοποιήσει και το back-end PIO (`-DFRANK_HDMI_BACKEND=pio`). Κάθε πλακέτα HDMI δέχεται `-DFRANK_HDMI_BACKEND=lut`: PIO HDMI με πίνακα αναζήτησης (η σάρωση του pico-amiga), που τρέχει σε ακροδέκτες PIO όλο τον κατάλογο λειτουργιών, το παράθυρο και τις μορφές γραμμών του οδηγού HSTX, με το firmware να τροφοδοτεί τον κατασκευαστή γραμμών στον πυρήνα του βίντεο (`frank_video_pump()`)· η SRAM του ορίζεται από τρεις ρυθμίσεις ([docs/building.md](building-firmware)). Κάθε πλακέτα HDMI δέχεται `-DFRANK_HDMI_BACKEND=murm`: το απλό DVI μέσω PIO του murm386 (χωρίς data islands, preambles ή guard bands), για τις παλαιότερες οθόνες DVI που χάνουν τα άλλα δύο· χωρίς ήχο HDMI. Το `boards/unverified/` είναι για πλακέτες που οι πηγές τους αντιφάσκουν, μέχρι να το ξεκαθαρίσει μια δοκιμή στον πάγκο.

Οι ακροδέκτες βρίσκονται μόνο στα [`boards/*.yaml`](https://github.com/rh1tech/murr/tree/main/boards)· το `tools/gen_boards.py` τους ελέγχει (κανένας ακροδέκτης δύο φορές, κάθε PIO μέσα σε ένα παράθυρο GPIO, τα δύο μισά ενός ζεύγους στο ίδιο ρολόι) και παράγει τις κεφαλίδες των πλακετών, [τους πίνακες ακροδεκτών](build-targets) και τα δεδομένα του MCP.

## Χρήση

- Νέο firmware: [docs/new-firmware.md](new-firmware)
- Ο πάγκος: [docs/bench.md](bench)
- Πριν αποσφαλματώσετε οτιδήποτε: [docs/gotchas](gotchas)
- Βιβλιοθήκες και επιλογές build: [docs/building.md](building-firmware)
- Όλη η τεκμηρίωση: [docs/README.md](sdk)

## MCP

```
cd mcp && python3 -m venv .venv && .venv/bin/pip install -e ".[test]"
```

- `frank-docs` (μόνο ανάγνωση): πλακέτες, ακροδέκτες, το C API, παραδείγματα, παγίδες, το πρωτόκολλο κονσόλας.
- `frank-dev`: κατάσταση πάγκου, build, έλεγχος ELF, εγγραφή, κονσόλα, λήψη καρέ/ήχου, νέο firmware.

## Βιβλιοθήκες

| Βιβλιοθήκη | Κεφαλίδα | Τι είναι |
|---|---|---|
| `frank_platform` | `frank/platform.h` | ρολόγια, PSRAM, heap, κονσόλα, επανεκκίνηση, ανάκαμψη από κόλλημα (συνδέεται πάντα) |
| `frank_video` | `frank/video.h` | 320x240 των 8 bit σε HDMI (HSTX/PIO), VGA ή composite· ήχος HDMI· στο HSTX κατάλογος λειτουργιών (720x576@50, 800x600), παράθυρο και γραμμές στη μορφή του ίδιου του firmware |
| `frank_audio` | `frank/audio.h` | I2S (+TLV320), PWM, HDMI: ένας δακτύλιος |
| `frank_storage` | `frank/storage.h`, `frank/launch.h` | microSD μέσω SPI (υψηλής ταχύτητας) ή SDIO, FatFs R0.16· στικ USB ως τόμος `1:` (`FRANK_USB_MSC`)· εκκίνηση firmware UF2 από την κάρτα (`LAUNCHER_KB`) |
| `frank_input` | `frank/input.h` | USB host (εγγενής ή PIO-USB), PS/2, χειριστήρια NES |
| `frank_link` | `frank/link.h` | η σύνδεση master-slave του Next |

## Συντελεστές

SDK και USB
- **Raspberry Pi Ltd**: το [Pico SDK](https://github.com/raspberrypi/pico-sdk)· το linker script `ld/memmap_frank.ld` βασίζεται στο `memmap_default.ld` του
- **Ha Thach και οι συνεισφέροντες του TinyUSB**: [TinyUSB](https://github.com/hathach/tinyusb) 0.21.0, όπως το ενσωματώνει το pico-speccy με τα patches του
- **sekigon-gonnoc**: [Pico-PIO-USB](https://github.com/sekigon-gonnoc/Pico-PIO-USB)
- **Ryan Wendland**: ο οδηγός XInput host, από το [usb64](https://github.com/Ryzee119/usb64)
- **Fruit-Bat**: ο αναλυτής περιγραφέων αναφορών HID (`hid_ri`, `hid_rip`)
- **drewpo28**: το HidPadLayout του pico-speccy, βάση του αποκωδικοποιητή περιγραφέων χειριστηρίων USB (`hid_pad_layout`)

Βίντεο
- **fliperama86**: pico_hdmi, η βάση του οδηγού HDMI με HSTX
- **Miroslav Nemecek (Panda38)**: DispHSTX από το [PicoLibSDK](https://github.com/Panda381/PicoLibSDK), VGA μέσω HSTX
- **DnCraptor**: το απλό DVI μέσω PIO του [murm386](https://github.com/DnCraptor/murm386) (`drivers/video/murm`), και η προσέγγιση DVI στους άλλους οδηγούς HDMI
- **Το έργο Murmulator**: vga-nextgen, ο σχεδιασμός του οδηγού PIO VGA· οι πίνακες scan code της βιβλιοθήκης πληκτρολογίου PS/2

Αποθήκευση και μνήμη
- **ChaN**: [FatFs](http://elm-chan.org/fsw/ff/) R0.16
- **Rabbit Hole Computing**: SDIO_RP2350, ο οδηγός κάρτας SDIO
- **Elehobica**: ο οδηγός κάρτας SD μέσω SPI
- **Doug Lea**: dlmalloc 2.8.6
- **xrip**: το flash-config από το pico-386 (ο χρονισμός της flash και η εγγραφή του Quad Enable)· μαζί με τον DnCraptor, ο τρόπος του pico-launcher να εκκινεί ένα UF2 από την κάρτα

Είσοδος
- **shuichitakano και fhoedemakers**: ο οδηγός χειριστηρίων NES/SNES, από το [pico-infonesPlus](https://github.com/fhoedemakers/pico-infonesPlus)

MURR
- **Mikhail Matveev** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): το SDK, τα αρχεία πλακετών και ο πίνακας του στόλου, η πλατφόρμα, η ενσωμάτωση των οδηγών, τα παραδείγματα και οι MCP servers· συγχωνευμένα από τα firmware του FRANK (frank-dos, frank-ecat, frank-quake2, frank-diablo, frank-blood, frank-duke3d, frank-war2, frank-test και άλλα).

## Άδεια χρήσης

MIT, δείτε το [LICENSE](https://github.com/rh1tech/murr/blob/main/LICENSE). Ο κώδικας τρίτων διατηρεί τη δική του άδεια (αναφέρεται εκεί).

## Η τεκμηρίωση

| Σελίδα | Τι περιέχει |
|---|---|
| [new-firmware.md](new-firmware) | ένα νέο firmware από το πρότυπο, η μορφή της `main()` |
| [building.md](building-firmware) | οι βιβλιοθήκες, οι επιλογές build, το build για υπολογιστή |
| [bench.md](bench) | εγγραφή, κονσόλα, έλεγχοι εικόνας και ήχου, ανάκαμψη |
| [boards/](build-targets) | μία σελίδα ανά στόχο: ακροδέκτες, ρολόγια, κονσόλα, κατανομή PIO (παράγεται αυτόματα) |
| [gotchas/](gotchas) | τα μαθήματα του στόλου: σύμπτωμα, αιτία, διόρθωση |
| [inventory.md](https://github.com/rh1tech/murr/blob/main/docs/inventory.md) | οι αποκλίσεις ανάμεσα στα αντίγραφα του στόλου (`tools/inventory.py`) |
| [migrations/frank-test.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/frank-test.md) | η μεταφορά του frank-test στο frank-sdk: το σχέδιο |
| [migrations/video-v2.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/video-v2.md) | η επέκταση του οδηγού βίντεο για τους εξομοιωτές PAL (pico-amiga, pico-speccy): λειτουργίες, παράθυρο, γραμμές· το σχέδιο και οι φάσεις του |
| [migrations/pico-amiga-drivers.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/pico-amiga-drivers.md) | οι άλλοι οδηγοί απέναντι στα pico-amiga και pico-speccy: οι αποφάσεις του κατόχου, τι να επεκταθεί |

Το C API τεκμηριώνεται στις κεφαλίδες του: `platform/include/frank/*.h`, `drivers/*/include/frank/*.h` (ο frank-docs MCP τις παρέχει με το `api`).
