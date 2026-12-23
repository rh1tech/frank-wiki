---
title: Παραδείγματα
source: 513e747955d6
---

Προγράμματα για να τα διαβάσετε και να τα τρέξετε στην πλακέτα, το καθένα με ολόκληρο τον πηγαίο κώδικά του.

| Πρόγραμμα | Τι δείχνει |
|---|---|
| [`hello.c`](examples/hello-c) | Η βιβλιοθήκη της C και η Lua: printf, UTF-8, αριθμοί 64 bit, αρχεία, το ρολόι. |
| [`fkdemo.c`](examples/fkdemo-c) | Η οθόνη κειμένου και τα πλήκτρα του <fk.h>. |
| [`gfx.c`](examples/gfx-c) | Όλες οι λειτουργίες γραφικών με τη σειρά. |
| [`gfx.lua`](examples/gfx-lua) | Όλες οι λειτουργίες γραφικών με τη σειρά, από τη Lua. |
| [`devices.c`](examples/devices-c) | Το ρολόι, χειριστήρια, ποντίκι, ένα μπιπ, ο κονέκτορας επέκτασης: GPIO, PWM, I2C, SPI. |
| [`net.c`](examples/net-c) | Κατάσταση Wi-Fi, DNS, μια σελίδα HTTP, ένα TCP socket με το χέρι. |
| [`threads.c`](examples/threads-c) | Τρία νήματα που μετρούν με τον δικό τους ρυθμό, ενώ η main περιμένει ένα πλήκτρο. |
| [`music.c`](examples/music-c) | MP3, FLAC, WAV ή MOD στο παρασκήνιο, με ένα εφέ από πάνω. |
| [`demos/fire.c`](examples/demos-fire-c) | Η φωτιά της demoscene, 320x240 σε 256 χρώματα. |
| [`demos/plasma.c`](examples/demos-plasma-c) | Αθροισμένα ημιτονοειδή κύματα με παλέτα που περιστρέφεται. |
| [`demos/stars.c`](examples/demos-stars-c) | Πτήση ανάμεσα σε 900 αστέρια στα 640x480. |
| [`demos/rotozoom.c`](examples/demos-rotozoom-c) | Μια εικόνα που περιστρέφεται, μεγεθύνεται και κυματίζει σαν νερό. |
| [`demos/mode7.c`](examples/demos-mode7-c) | Ένα δάπεδο σε προοπτική που περιστρέφεται. |
| [`demos/road.c`](examples/demos-road-c) | Ένας αγωνιστικός δρόμος με στροφές και λωρίδες. |
| [`games/tetris.c`](examples/games-tetris-c) | Τουβλάκια που πέφτουν σε λειτουργία κειμένου, με επίπεδα και ήχο. |
| [`games/snake.c`](examples/games-snake-c) | Το φίδι μεγαλώνει με τα μήλα και επιταχύνει. |
| [`games/breakout.c`](examples/games-breakout-c) | Ρακέτα, μπάλα και χρωματιστά τούβλα στα 320x240 με δύο buffer. |
| [`lua/life.lua`](examples/lua-life-lua) | Το Παιχνίδι της Ζωής του Conway. |
| [`utils/hexdump.c`](examples/utils-hexdump-c) | Ένα αρχείο σε δεκαεξαδικό, μία οθόνη τη φορά. |
| [`bbcbasic/mandel.bas`](examples/bbcbasic-mandel-bas) | Το σύνολο Mandelbrot σε BBC BASIC. |

Όλα εδώ τρέχουν στην πλακέτα όπως είναι: Enter πάνω σε ένα αρχείο στον commander, `run FILE [args]` στη γραμμή εντολών, ή Ctrl+F9 στο IDE. Ο κώδικας C μεταγλωττίζεται στην πλακέτα από το TinyCC σε κλάσμα του δευτερολέπτου· τα scripts Lua τρέχουν σε Lua 5.4. Το `tools/sdcard.sh` τα βάζει όλα στο `sdcard/frankdev`, για αντιγραφή στην κάρτα (το `tools/card.sh` τα ανεβάζει).

## Οι άλλες γλώσσες (`/frankdev/<lang>`)

`hello`, `gfx` (γραφικά μέσω του API της πλακέτας), `bench` (το κόσκινο με το οποίο χρονομετρούνται οι γλώσσες) και `error` (ένα σφάλμα στο οποίο πηγαίνει το IDE) για την καθεμία: `bbcbasic/` (με `mandel`, `lines`, `sys`, `deep`, `sound`), `python/`, `js/`, `lisp/`, `pascal/` (`graph.pas`: το BGI), `forth/`, `wren/`, `perl/` (`modules.pl`: τα modules της ίδιας της Perl), `tcl/`, `berry/`, `scheme/`, `asm/`, `java/` (`Stars`, `Bench`, `Oops`· οι κλάσεις τους φτιάχνονται σε υπολογιστή με το `java/build.sh`) ([docs/languages.md](languages)).

## Παιχνίδια (`/frankdev/games`)

Ένα παιχνίδι ενός αρχείου βρίσκεται εδώ ως πηγαίος κώδικας· ένα μεγαλύτερο ως `.elf`, με τον κώδικά του στο `/frankdev/src/NAME`.

| | |
|---|---|
| `tetris.c` | Τουβλάκια που πέφτουν σε λειτουργία κειμένου: επόμενο κομμάτι, επίπεδα, ήχος. Βέλη, το Space ρίχνει, το P κάνει παύση. |
| `snake.c` | Το φίδι μεγαλώνει με τα μήλα και επιταχύνει. Τα βέλη το κατευθύνουν. |
| `breakout.c` | Ρακέτα, μπάλα και χρωματιστά τούβλα, με σπίθες, στα 320x240 με δύο buffer. Κρατημένα βέλη, το Space εκτοξεύει. |
| `zopa.elf` | *Dangerous Dev in the Z0PA Factory*: παιχνίδι πλατφόρμας στο ύφος του Dangerous Dave 2, δύο επίπεδα και ένα boss, με γραφικά, εφέ και μουσική που τα φτιάχνει όλα ο κώδικας C στην εκκίνηση (`run zopa.elf`, `run zopa.elf music 0..9` για τα τραγούδια· ο κώδικάς του στο `/frankdev/src/zopa`, όπου το `run zopa.rsp` τον μεταγλωττίζει στην πλακέτα). Τα βέλη περπατούν, Πάνω και Κάτω σημαδεύουν, το Space πηδά, το Ctrl πυροβολεί, το Z γονατίζει, το R γεμίζει, το D στον τίτλο δείχνει demo, το F τον ρυθμό καρέ. |
| `prince.elf` | Prince of Persia, ολόκληρο το παιχνίδι έγχρωμο με τον ήχο του ([prince/](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md): SDLPoP όπως το τρέχει το frank-prince, χτισμένο με `fkcc` ή στην πλακέτα με `gcc @prince.gcc`· τα αρχεία του μπαίνουν στο `/prince`). |
| `doom.elf` | DOOM, με τα ηχητικά εφέ και τη μουσική OPL του ([doom/](https://github.com/rh1tech/frank-dev/blob/main/examples/doom/README.md): doomgeneric, χτισμένο με `fkcc` ή στην πλακέτα με `gcc @doom.gcc`· ένα WAD μπαίνει στο `/idtech1`). |

## Demo (`/frankdev/demos`)

| | |
|---|---|
| `fire.c` | Η φωτιά της demoscene, 320x240 σε 256 χρώματα, περίπου 80 καρέ το δευτερόλεπτο. |
| `plasma.c` | Αθροισμένα ημιτονοειδή κύματα με παλέτα που περιστρέφεται, 60 καρέ το δευτερόλεπτο. |
| `stars.c` | Πτήση ανάμεσα σε 900 αστέρια στα 640x480· τα βέλη στρίβουν. |
| `clock.c` | Αναλογικό ρολόι από το RTC της πλακέτας, με τικ. |
| `matrix.c` | Η ψηφιακή βροχή, με λατινικά, ελληνικά και κυριλλικά. |
| `piano.c` | Δύο οκτάβες στο πληκτρολόγιο, οκτώ νότες ταυτόχρονα, τέσσερις ήχοι (F1-F4). |
| `road.c` | Ένας αγωνιστικός δρόμος με στροφές και λωρίδες, κάθε γραμμή από το `fk_gfx_warp_h`. Αριστερά και δεξιά στρίβουν. |
| `mode7.c` | Ένα δάπεδο σε προοπτική που περιστρέφεται, με το `fk_gfx_span`. Τα βέλη κινούν και στρίβουν. |
| `rotozoom.c` | Μια εικόνα που περιστρέφεται και μεγεθύνεται (`fk_gfx_rotozoom`), Space: κυματίζει σαν νερό (`fk_gfx_warp_v`). |

## Lua (`/frankdev/lua`)

| | |
|---|---|
| `life.lua` | Το Παιχνίδι της Ζωής του Conway· Space: νέος κόσμος, G: ένα glider gun. |
| `weather.lua` | `run weather.lua London`: ο καιρός από το wttr.in, μέσω HTTPS. |

## Βοηθητικά προγράμματα (`/frankdev/utils`)

| | |
|---|---|
| `hexdump.c` | `run hexdump.c FILE`: ένα αρχείο σε δεκαεξαδικό, μία οθόνη τη φορά. |
| `grep.lua` | `lua grep.lua PATTERN FILE...`: οι γραμμές που ταιριάζουν, με χρωματισμένη την αντιστοιχία. |

## Το API, ένα κομμάτι τη φορά (`/frankdev/examples`)

| | |
|---|---|
| `hello.c`, `hello.lua` | Η βιβλιοθήκη της C και η Lua: printf, UTF-8, αριθμοί 64 bit, αρχεία, το ρολόι. |
| `fkdemo.c` | Η οθόνη κειμένου και τα πλήκτρα του `<fk.h>`. |
| `gfx.c`, `gfx.lua` | Όλες οι λειτουργίες γραφικών με τη σειρά (`run gfx.c auto`). |
| `devices.c` | Το ρολόι, χειριστήρια, ποντίκι, ένα μπιπ, και GPIO, PWM, I2C, SPI του κονέκτορα επέκτασης. |
| `net.c`, `net.lua` | Κατάσταση Wi-Fi, DNS, μια σελίδα HTTP, ένα TCP socket με το χέρι. |
| `tape.c` | Τα μέτωπα και ο τόνος της εισόδου κασέτας. |
| `music.c` | `run music.c SONG [EFFECT.wav]`: MP3, FLAC, WAV ή MOD στο παρασκήνιο, με ένα εφέ από πάνω με pan, ταχύτητα και επανάληψη. |
| `media.lua` | `run media.lua PICTURE SONG [EFFECT.wav]`: μια εικόνα, μουσική και εφέ από τη Lua. |
| `threads.c` | Τρία νήματα που μετρούν με τον δικό τους ρυθμό, ενώ η main περιμένει ένα πλήκτρο. |
| `json.c` | cJSON και tiny-regex-c, και τα δύο ενσωματωμένα. |
| `mandel.c`, `sieve.c` | Ταχύτητα κινητής υποδιαστολής και ακεραίων (συγκρίνετε με τα build του `tools/fkcc -O2`). |
| `spin.c`, `loop.lua` | Ένας βρόχος που δεν καλεί ποτέ το firmware: το Ctrl+C τον σταματά και πάλι. |
| `bad.c` | Ένα σφάλμα μεταγλώττισης, για το πλαίσιο Messages του IDE. |

## Μεγαλύτερα

`zxspectrum/`: ο εξομοιωτής ZX Spectrum 48K του FRANK OS, χτισμένος στην πλακέτα από το `zx.rsp` (Ctrl+F9 στο IDE, στο `/frankdev/src/zx`) ή σε υπολογιστή με το `build.sh` (`/frankdev/games/zx.elf`).
