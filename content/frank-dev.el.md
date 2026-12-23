---
title: frank-dev
description: Ένας σταθμός προγραμματισμού πάνω στην πλακέτα: διαχειριστής αρχείων, IDE, μεταγλωττιστές C, Lua και άλλα, και το API <fk.h>.
source: 1c2bf2ecd5f7
---

Ένας σταθμός προγραμματισμού για τις πλακέτες FRANK με RP2350. Ξεκινά σε διαχειριστή αρχείων δύο πλαισίων στο ύφος του Volkov Commander, με IDE στο ύφος του Turbo Pascal, δύο μεταγλωττιστές C που τρέχουν στην ίδια την πλακέτα (TinyCC, και gcc 2.95.3 με βελτιστοποίηση για Thumb), Lua 5.4, περισσότερες γλώσσες από την κάρτα (BBC BASIC, MicroPython, JavaScript, Lisp, Turbo Pascal, Forth, Wren, Perl, Tcl, Berry, Scheme, Java, assembly), και ένα API για όλη την πλακέτα: οθόνη κειμένου και λειτουργίες γραφικών, ήχος, πλήκτρα, ποντίκι και χειριστήρια, ρολόι, δίκτυο και κονέκτορας επέκτασης. Βασίζεται στο [frank-sdk](https://github.com/rh1tech/frank-sdk)· αναπτύσσεται στο FRANK PGA (RP2350B, 8 MB PSRAM).

Τι μπορεί να κάνει, από την κάρτα:

- περιήγηση, προβολή, αντιγραφή, μετακίνηση και διαγραφή αρχείων· γραμμή εντολών με ένα μικρό κέλυφος
- επεξεργασία C και Lua στο IDE και εκτέλεση με Ctrl+F9 (το TinyCC μεταγλωττίζει σε κλάσμα του δευτερολέπτου)
- περισσότερες γλώσσες από την κάρτα, δηλωμένες στο `/frankdev/lang/languages.ini` (μια νέα προστίθεται χωρίς νέο firmware): BBC BASIC, MicroPython, QuickJS (JavaScript), uLisp, Turbo Pascal (p2c και TinyCC· τα demo της Borland τρέχουν), pForth, Wren, Perl 5, Tcl, Berry, Scheme, Java (miniJVM· javac σε υπολογιστή) και assembly Thumb, καθεμία με το API της πλακέτας, τη γραμμή εντολών της και τα σφάλματά της στο IDE ([docs/languages.md](languages))
- `gcc @doom.gcc`: χτίζετε το DOOM (89 αρχεία) ή το Prince of Persia στην πλακέτα, με μεταγλωττιστή που βελτιστοποιεί, και τα παίζετε
- εκτέλεση προγραμμάτων χτισμένων σε υπολογιστή (`tools/fkcc`), σε πλήρη ταχύτητα
- `uf2 game.c`, `uf2 game.lua`: κάνουν κάθε πρόγραμμα αυτόνομο firmware (ένα script Lua μαζί με τα modules του), που εκκινείται από τον commander ή γράφεται με picotool
- επικοινωνία με το διαδίκτυο μέσω του ESP-01 (Wi-Fi, DNS, TCP, TLS, UDP, HTTP)
- εκτέλεση των φορτώσιμων προγραμμάτων του PicoMite V8 (`.app`) όπως είναι: όσα περιέχουν οι εκδόσεις του PicoMite (MicroPython, εξομοιωτές, παιχνίδια, zip, SQLite, curl, ένα διαδικτυακό ραδιόφωνο) τρέχουν από την κάρτα χωρίς αλλαγές
- προβολή εικόνων (PNG, JPEG, BMP, GIF) και αναπαραγωγή μουσικής (MP3, FLAC, WAV, MOD) στον commander, ή στο παρασκήνιο ενώ δουλεύετε
- μέσα στα προγράμματα: εικόνες, μουσική υπόκρουση και ηχητικά εφέ με επανάληψη και pan, εφέ raster (ένας δρόμος, ένα δάπεδο Mode 7, rotozoom, κυματισμοί), νήματα, JSON και κανονικές εκφράσεις, το ρολόι από το διαδίκτυο

![Ο commander](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/commander.png)
![Το IDE, με τον πηγαίο κώδικα του Tetris](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/ide.png)
![Το gcc 2.95.3 χτίζει ένα πρόγραμμα στην πλακέτα και το εκτελεί](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/gcc.png)
![Tetris, μεταγλωττισμένο και εκτελεσμένο από το IDE](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/tetris.png)
![Το demo plasma, 320x240 σε 256 χρώματα](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/plasma.png)
![DOOM](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/doom.png)
![Prince of Persia, χτισμένο στην πλακέτα με gcc](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/prince.png)

## Τεκμηρίωση

| | |
|---|---|
| [docs/usage.md](using-frank-dev) | ο commander, το κέλυφος, το IDE, τα έργα, η Lua, το δίκτυο, τα προγράμματα PicoMite, οι ρυθμίσεις, τα πλήκτρα |
| [docs/programming.md](writing-programs) | συγγραφή προγραμμάτων: TinyCC και gcc στην πλακέτα, προγράμματα χτισμένα σε υπολογιστή, η βιβλιοθήκη της C, τα όρια |
| [docs/api.md](fk-api) | ολόκληρο το `<fk.h>`, για C και για Lua |
| [docs/languages.md](languages) | οι γλώσσες της κάρτας: BBC BASIC, Python, JavaScript, Lisp, Pascal, Forth, Wren, Perl, Tcl, Berry, Scheme, Java, assembly· προσθήκη μιας νέας |
| [docs/console.md](dev-console) | η κονσόλα ανάπτυξης και τα εργαλεία του πάγκου |
| [examples/README.md](examples) | παιχνίδια (από Tetris έως DOOM), demo, scripts Lua, βοηθητικά προγράμματα |

## Πλακέτες

| Πλακέτα | Image | Βίντεο |
|---|---|---|
| FRANK M2 (ακροδέκτες Murmulator 2.0: FRANK, FRANK PGA, MegaFRANK, miniFRANK) | `m2_`, `m2-pio_`, `m2-vga_` | HDMI (HSTX ή PIO), VGA |
| Murmulator 1.x με Pico 2 (M1P2) | `m1_`, `m1-vga_` | HDMI (PIO), VGA |
| FRANK Next αναθ. A | `na_` | HDMI |
| Waveshare RP2350-PiZero | `z0_` | HDMI (PIO) |
| FRANK Z0 | `fz_` | HDMI |
| FRANK Nano | `fn_` | HDMI |
| Olimex RP2350pc | `ol_` | HDMI |

Οι ακροδέκτες προέρχονται από τα αρχεία πλακετών του frank-sdk. Τα πρόσθετα του FRANK PGA (η μονάδα δικτύου ESP-01, ο κονέκτορας επέκτασης, η είσοδος κασέτας, οι ακροδέκτες RTC του) ανήκουν στο M2· αλλού οι αντίστοιχες κλήσεις λένε ότι το εξάρτημα λείπει (η είσοδος κασέτας του FRANK Next είναι δική του). Στη flash των 4 MB του Murmulator 1.x το frank-dev παίρνει τα τελευταία 2 MB, και ένα firmware που εκκινείται τα υπόλοιπα.

## Εγκατάσταση

1. Γράψτε το firmware: κρατήστε πατημένο το BOOTSEL, συνδέστε την πλακέτα και αντιγράψτε το image της (`m2_frank-dev_A_BB.uf2` και τα υπόλοιπα, από το `./release.sh`) στη μονάδα που εμφανίζει (ή `picotool load -x`).
2. Βάλτε τα αρχεία της κάρτας σε μια κάρτα microSD FAT32: το `tools/sdcard.sh` τα φτιάχνει στο `sdcard/` (οι γλώσσες και τα παραδείγματά τους, τα παραδείγματα C και Lua, τα DOOM και Prince of Persia έτοιμα και ο κώδικάς τους, το `cc1.elf` του gcc), με τη διάταξη του ριζικού καταλόγου της κάρτας: αντιγράψτε εκεί τα περιεχόμενά του, ή ανεβάστε τα με το `tools/card.sh` με συνδεδεμένη την πλακέτα. (Μια έκδοση έχει τα ίδια ως `frank-dev_A_BB_sdcard.zip`: αποσυμπιέστε το στην κάρτα.) Τα δεδομένα παιχνιδιών δεν περιλαμβάνονται: το DOOM θέλει ένα WAD στο `/idtech1`, το Prince of Persia τα αρχεία του στο `/prince` ([examples/prince](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md)).
3. Εκκινήστε. Ο commander ανοίγει στην κάρτα (`C:`· ένα στικ USB στη θύρα host είναι το `D:`)· το F1 δείχνει τα πλήκτρα, το `HELP` τις εντολές.

Δύο build: το build ανάπτυξης έχει τη θύρα USB ως κονσόλα (και πληκτρολόγιο PS/2)· το build έκδοσης (`-uart`) δέχεται πληκτρολόγια και ποντίκια USB και έχει την κονσόλα στο UART.

## Build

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

Το `-pio` στέλνει την εικόνα μέσω του οδηγού PIO HDMI του frank-sdk (`hdmi_pio`), αυτού που χρειάζονται οι πλακέτες που το HSTX δεν φτάνει τους ακροδέκτες HDMI τους (Murmulator 1.x, Waveshare RP2350-PiZero). Δείχνει μόνο 640x480: το κείμενο και τις λειτουργίες 1, 2 και 4 bit σε 16 χρώματα (η γραμματοσειρά χωρίς την απαλή σκίασή της), 320x240 σε 256· όχι 800x600, 640x480 στα 8 bit ή τις λειτουργίες 16 bit. Ο ήχος μπαίνει στα data islands του HDMI, όπως με το HSTX.

Το `-vga` οδηγεί οθόνη VGA μέσω του οδηγού PIO VGA του frank-sdk (`vga_pio`, οι ακροδέκτες VGA της πλακέτας: δύο bit για το καθένα από κόκκινο, πράσινο και μπλε, άρα 64 χρώματα). Δείχνει 640x480: το κείμενο, 320x240 στα 4, 8 και 16 bit και 640x480 στα 1, 2, 4 και 8· όχι 800x600. Τα χρώματα μιας παλέτας βγαίνουν στο πλησιέστερο από τα 64, και τα pixel των 16 bit στο δικό τους. Δεν υπάρχει ήχος: το VGA δεν μεταφέρει.

Χρειάζεται το Pico SDK (`PICO_SDK_PATH`, προεπιλογή `~/pico/pico-sdk`), το Arm GNU toolchain και CMake με Ninja. Το `./flash.sh PGA` γράφει στην πλακέτα που ονομάζεται στο `~/.config/frank/bench.yaml` μέσω της κονσόλας του firmware, χωρίς κουμπί.

## Πώς λειτουργεί

Ο πυρήνας 1 σχεδιάζει την οθόνη: η λειτουργία κειμένου αποδίδει 80x30 (640x480) ή 100x37 (800x600) κελιά με χαρακτήρες 8x16, παντού UTF-8, σε δύο γραμματοσειρές· οι λειτουργίες γραφικών προέρχονται από frame buffer στη SRAM ή, για τις μεγάλες, στην PSRAM, που ο πυρήνας 1 την αντιγράφει πριν από τη δέσμη σε μια cache γραμμών. Ο πυρήνας 0 εκτελεί όλα τα υπόλοιπα: τον commander, το IDE, τους μεταγλωττιστές και τα προγράμματα.

Ένα πρόγραμμα είναι η έξοδος του TinyCC (μεταγλωττίζεται στη μνήμη και εκτελείται) ή ένα επανατοποθετήσιμο αντικείμενο ELF (`.elf`) που συνδέεται όταν εκτελείται· σε κάθε περίπτωση συνδέεται με το firmware κατά όνομα, μέσω ενός πίνακα εξαγωγών, οπότε τα προγράμματα συνεχίζουν να λειτουργούν μετά από ενημερώσεις. Μια εκτέλεση είναι μια εμβέλεια: το heap, τα ανοιχτά αρχεία, οι ακροδέκτες και τα sockets, η οθόνη της, όλα επιστρέφονται όταν τελειώσει (`exit()`, Ctrl+C). Μια διακοπή χρονιστή σταματά ακόμη και βρόχο που δεν καλεί ποτέ το firmware· ένα σφάλμα επανεκκινεί την πλακέτα.

Ο ίδιος ο μεταγλωττιστής του gcc 2.95.3 (`cc1`) είναι ένα τέτοιο πρόγραμμα, 1.4 MB, στην κάρτα. Η εντολή `gcc` κάνει προεπεξεργασία με το TinyCC, εκτελεί το `cc1` με στοίβα 256 KB στην PSRAM, κάνει assemble με το fkas (ένας assembler Thumb-1 μέσα στο firmware, byte προς byte ίδιος με το GNU as στην έξοδο του gcc) και συνδέει με το TinyCC. Ο κώδικάς του τρέχει περίπου στο 85% της ταχύτητας του σημερινού gcc με `-O2` (timedemo του DOOM: 43 καρέ το δευτερόλεπτο έναντι 50)· στην πορεία το gcc 2.95 έμαθε τις δηλώσεις της C99, ανώνυμα μέλη struct και union και το `#pragma pack` ([third_party/gcc-2.95.3/PATCHES.md](https://github.com/rh1tech/frank-dev/blob/main/third_party/gcc-2.95.3/PATCHES.md)).

Το `uf2` γράφει ένα πρόγραμμα ως firmware: έναν player (`src/player`) και μετά το πρόγραμμα. Οι player είναι firmware 650 KB χτισμένα μαζί με το frank-dev, με το περιβάλλον εκτέλεσής του και χωρίς commander, IDE ή μεταγλωττιστές: αυτός της C με τον linker του TinyCC, που συνδέει το αντικείμενο σε κάθε εκκίνηση όπως το `run`, και αυτός της Lua με Lua 5.4, που εκτελεί το script και τα modules που συσκευάστηκαν μαζί του. Το frank-dev κρατά και τους δύο στη flash του, συμπιεσμένους (`src/player/inflate.c`).

## Ανάπτυξη και δοκιμές

Η κονσόλα USB του build ανάπτυξης μιλά το πρωτόκολλο του frank-sdk: το `~BOOT~` επανεκκινεί σε BOOTSEL (το χρησιμοποιεί το `flash.sh`), το `~C name args~` εκτελεί μια εντολή: το `screen` δίνει την οθόνη κειμένου, τα `key` και `type` οδηγούν το πληκτρολόγιο, τα `put` και `get` μεταφέρουν αρχεία, το `prog` δείχνει ένα πρόγραμμα που τρέχει για έναν debugger ([docs/console.md](dev-console)). Το `tools/ui.py` χειρίζεται τον commander και το IDE από script και παίρνει καρέ HDMI.

Το `./build.sh HOST` χτίζει τον commander, το IDE και τη Lua για υπολογιστή (SDL2, ένας κατάλογος ως κάρτα) και εκτελεί το `tests/tests.c`: το έγγραφο του επεξεργαστή, τον χρωματισμό σύνταξης, UTF-8, τις ρυθμίσεις. Το `tests/fkas/compare.sh` ελέγχει το fkas απέναντι στο GNU as, byte προς byte. Το `tools/check-attribution.sh` (hooks στο `.githooks`, `tools/install-hooks.sh`) κρατά καθαρά τα μηνύματα commit.

## Συντελεστές

Το firmware
- **Mikhail Matveev** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): frank-dev: ο commander, το IDE, το κέλυφος, το API και το περιβάλλον εκτέλεσης, τα επίπεδα βίντεο και εισόδου, το δίκτυο, η μεταφορά του gcc 2.95.3 στην πλακέτα και οι αλλαγές του (δηλώσεις C99, ανώνυμα μέλη, το ABI), το fkas, οι μεταφορές των DOOM και Prince of Persia και τα παραδείγματα. Συγγενικά έργα: [frank-sdk](https://github.com/rh1tech/frank-sdk), [frank-diablo](https://github.com/rh1tech/frank-diablo), [frank-quake2](https://github.com/rh1tech/frank-quake2).

Μεταγλωττιστές και γλώσσες
- **Fabrice Bellard** και οι συνεισφέροντες του TinyCC: [TinyCC](https://bellard.org/tcc/) 0.9.27· **Erlend J. Sveen**: η παραγωγή κώδικα Thumb-2 του· **DnCraptor**: [pico-mm](https://github.com/DnCraptor/pico-mm) (fork του PicoMite), από όπου προέρχονται αυτό το TinyCC και ο σχεδιασμός της φιλοξενίας του στο RP2350
- **The Free Software Foundation** και οι συνεισφέροντες του GCC: [GCC](https://gcc.gnu.org) 2.95.3
- **Roberto Ierusalimschy, Waldemar Celes, Luiz Henrique de Figueiredo** (PUC-Rio): [Lua](https://www.lua.org) 5.4

PicoMite
- **Peter Mather**: τα φορτώσιμα προγράμματα του PicoMite V8: η μορφή αρχείου και οι υπηρεσίες τους (`loader/pmimg.h`) και το SDK τους (`tools/sdk`), MIT, στο `third_party/picomite`
- **Geoff Graham** και **Peter Mather**: [PicoMite](https://github.com/UKTailwind/PicoMite) και MMBasic, με βάση τις δυνατότητες της V8 του οποίου γράφτηκαν ο loader και οι υπηρεσίες, τα εφέ raster, τα ηχητικά εφέ, τα νήματα και το NTP του frank-dev (δεν χρησιμοποιείται κώδικας του MMBasic)

Βιβλιοθήκες
- **Sean Barrett**: [stb_image](https://github.com/nothings/stb)· **Rich Geldreich**: [picojpeg](https://github.com/richgel999/picojpeg)· **David Reid**: [dr_mp3, dr_flac, dr_wav](https://github.com/mackron/dr_libs)· **Jean-François Del Nero**: [HxCMod](https://github.com/jfdelnero/HxCModPlayer)· **Dave Gamble**: [cJSON](https://github.com/DaveGamble/cJSON)· **kokke**: [tiny-regex-c](https://github.com/kokke/tiny-regex-c)· **Howard Hinnant**: ο αλγόριθμος πολιτικών ημερομηνιών

Γραμματοσειρές
- **Dimitar Zhekov**: [Terminus](https://terminus-font.sourceforge.net)
- **Carrois Apostrophe και Mozilla**: Fira Mono
- οι χαρακτήρες IBM VGA όπως τους έχει η κονσόλα του [frank-linux](https://github.com/rh1tech/frank-linux)

Κώδικας πλακέτας
- [frank-sdk](https://github.com/rh1tech/frank-sdk): τα αρχεία πλακετών, τα ρολόγια, η PSRAM, η κονσόλα, η ανάκαμψη, το HDMI και ο ήχος του, I2S, η microSD, είσοδος PS/2 και USB, το RTC· οι δικοί του συντελεστές βρίσκονται στο README του
- **Raspberry Pi Ltd**: το [Pico SDK](https://github.com/raspberrypi/pico-sdk)
- frank-ecat (οι εντολές της κονσόλας), frank-dos (οι μεταφορτώσεις στην κάρτα), frank-test (το UART του ESP-01), frank-netcard (το firmware της μονάδας δικτύου)

Τα παραδείγματα
- DOOM: **id Software**, **Simon Howard** και οι συνεισφέροντες του [Chocolate Doom](https://www.chocolate-doom.org), **ozkl** ([doomgeneric](https://github.com/ozkl/doomgeneric))· η μουσική OPL: **Mitsutaka Okazaki** ([emu8950](https://github.com/digital-sound-antiques/emu8950)) και **Graham Sanderson** ([rp2040-doom](https://github.com/kilograham/rp2040-doom))
- Prince of Persia: **Jordan Mechner**· **David Nagy (NagyD)** και οι συνεισφέροντες του [SDLPoP](https://github.com/NagyD/SDLPoP)· η μεταφορά στην πλακέτα από το frank-prince ([frank-prince](https://github.com/rh1tech/frank-prince))· **Sean Barrett**: stb_image και stb_vorbis
- Το ZX Spectrum: [z80-core](https://github.com/rh1tech/z80-core) (το Z80), **Andre Weissflog** ([chips](https://github.com/floooh/chips)), FRANK OS

## Άδειες χρήσης

Το `THIRD-PARTY.md` παραθέτει ό,τι είναι ενσωματωμένο στο firmware, με την άδειά του· το `./release.sh` το βάζει μαζί με τα κείμενα των αδειών δίπλα στα image της έκδοσης.

- Ο κώδικας του ίδιου του frank-dev είναι **GPL-3.0-or-later** (`LICENSE`).
- `third_party/tcc`: TinyCC, **LGPL-2.1-or-later** (`third_party/tcc/COPYING`)· τι άλλαξε: `third_party/tcc/PATCHES.md`.
- `third_party/gcc-2.95.3`: ο ίδιος ο μεταγλωττιστής του gcc, **GPL-2.0-or-later** (`third_party/gcc-2.95.3/COPYING`), εκτελείται ως πρόγραμμα από την κάρτα· τι άλλαξε: `third_party/gcc-2.95.3/PATCHES.md`. Το `tools/gcc295` (η μεταφορά του) είναι επίσης GPL-2.0-or-later.
- `third_party/lua`: Lua 5.4, **MIT**.
- `third_party/picomite`: η κεφαλίδα του loader και το SDK του PicoMite, **MIT** (`third_party/picomite/LICENSE`).
- `third_party/media`: stb_image, picojpeg, dr_mp3, dr_flac, dr_wav, HxCMod, **κοινό κτήμα** (ή MIT/MIT-0 όπου προσφέρονται και τα δύο)· `third_party/cjson`: **MIT**· `third_party/regex`: **κοινό κτήμα**.
- `fonts/`: Terminus και Fira Mono, **SIL Open Font License 1.1** (`fonts/OFL-*.txt`).
- `frank-sdk` (το submodule): MIT· ο κώδικας τρίτων που περιέχει διατηρεί τις δικές του άδειες.
- Τα παραδείγματα διατηρούν τις άδειες του κώδικά τους: DOOM GPL-2.0-or-later (`examples/doom/LICENSE`), Prince of Persia GPL-3.0-or-later, τα μέρη του ZX Spectrum όπως αναφέρονται στο `examples/zxspectrum/README.md`.
- Τα δεδομένα παιχνιδιών (τα WAD του DOOM, τα αρχεία του Prince of Persia) δεν περιλαμβάνονται.
