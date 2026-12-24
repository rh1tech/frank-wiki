---
title: Οι γλώσσες
source: 634cc54e3e6a
---

Εκτός από τη C (TinyCC, gcc 2.95, `tools/fkcc`) και τη Lua, που βρίσκονται μέσα στο firmware, το frank-dev εκτελεί γλώσσες που οι διερμηνευτές τους είναι προγράμματα στην κάρτα, στο `/frankdev/lang`. Καθεμία δηλώνεται στο `/frankdev/lang/languages.ini`, οπότε μια γλώσσα προστίθεται, ενημερώνεται ή αφαιρείται χωρίς νέο firmware.

| Εντολή | Γλώσσα | Αρχεία | Διερμηνευτής | Κόσκινο* |
|---|---|---|---|---|
| `basic` | BBC BASIC (του R. T. Russell, BASIC V με δομές, ακέραιοι 64 bit, assembler ARM) | `.bas` `.bbc` | `bbcbasic.elf`, 208 KB | 3130 ms |
| `python` | MicroPython 1.30 (Python 3.4 και παραπάνω) | `.py` | `micropython.elf`, 434 KB | 599 ms |
| `js` | QuickJS (ES2023: κλάσεις, BigInt, promises, modules) | `.js` `.mjs` | `quickjs.elf`, 784 KB | 322 ms |
| `lisp` | uLisp 4.9c (υποσύνολο της Common Lisp) | `.lsp` `.lisp` | `ulisp.elf`, 190 KB | 5711 ms |
| `pascal` | Turbo Pascal 5.5 (p2c σε C, το TinyCC τη μεταγλωττίζει) | `.pas` `.pp` | `p2c.elf`, 540 KB | 30 ms |
| `forth` | pForth (ANS Forth) | `.fth` `.fs` `.4th` | `pforth.elf`, 54 KB | 277 ms |
| `wren` | Wren 0.4 (κλάσεις, fibers) | `.wren` | `wren.elf`, 153 KB | 845 ms |
| `perl` | Perl 5.40 (miniperl: ολόκληρη η γλώσσα, τα modules που είναι γραμμένα σε Perl) | `.pl` `.pm` | `perl.elf`, 3,1 MB, και `perl/lib` | 1144 ms |
| `tcl` | Tcl (Jim Tcl 0.84) | `.tcl` | `tcl.elf`, 235 KB | 3314 ms |
| `berry` | Berry (κλάσεις, closures, μια μικρή γρήγορη VM) | `.be` | `berry.elf`, 261 KB, και `berry/fk.be` | 2018 ms |
| `scheme` | Scheme (s7: R7RS και παραπάνω) | `.scm` `.ss` | `scheme.elf`, 1,5 MB | 4805 ms |
| `java` | Java 8 (miniJVM· javac σε υπολογιστή) | `.java` `.class` `.jar` | `java.elf`, 398 KB, και `java/minijvm_rt.jar` | 208 ms |
| `asm` | Assembly ARM Thumb (fkas, του firmware) | `.s` `.asm` | το `gcc` του firmware | — |

\* `examples/<lang>/bench.*`: οι πρώτοι αριθμοί έως το 8190, δέκα φορές, στο PGA στα 504 MHz. Το ίδιο σε C (TinyCC) θέλει 18 ms, σε Lua 593 ms.

## Εκτέλεση

- `run hello.py`, `python hello.py`, ή Enter πάνω στο αρχείο στον commander.
- Σκέτο `python` (`basic`, `js`, `lisp`, `forth`, `wren`): η γραμμή εντολών της γλώσσας.
- Το `lang` παραθέτει τις γλώσσες και λέει ποιες λείπουν από την κάρτα.
- Στο IDE, το Ctrl+F9 εκτελεί το αρχείο του παραθύρου. Ένα σφάλμα επιστρέφει στο πλαίσιο Messages με τη γραμμή του, και ο δείκτης πηγαίνει εκεί (Alt+F8 για το επόμενο). Οι λέξεις-κλειδιά χρωματίζονται όπως τις παραθέτει το `languages.ini`.
- Το Ctrl+C (Ctrl+Break) σταματά οποιαδήποτε· η μνήμη, τα αρχεία και η οθόνη επιστρέφουν όπως με κάθε πρόγραμμα.

Το `tools/sdcard.sh` βάζει τους διερμηνευτές (στο `lang/`) και τα `examples/<lang>` (ως `<lang>/`) στο `sdcard/frankdev`, για αντιγραφή στην κάρτα (το `tools/card.sh` τα ανεβάζει)· το `tools/langs.sh` χτίζει μόνο τους διερμηνευτές.

## Το API της πλακέτας

Κάθε γλώσσα φτάνει στο `<fk.h>` ([api.md](fk-api)): οθόνη κειμένου, γραφικά, πλήκτρα, ποντίκι και χειριστήρια, ήχος, δίκτυο, ρολόι, κονέκτορας επέκτασης. Υπόδειγμα είναι ο πίνακας `fk` της Lua· το `lang/common/fkapi.py` φτιάχνει το απλό μέρος κάθε σύνδεσης από το ίδιο το `fk.h`, οπότε ακολουθούν το API καθώς μεγαλώνει.

| Γλώσσα | Πώς | Παράδειγμα |
|---|---|---|
| BBC BASIC | το δικό της VDU (`MODE`, `PLOT`, `DRAW`, `CIRCLE`, `GCOL`, `COLOUR`) και `SYS` κατά όνομα | `SYS "fk_gfx_line", 0, 0, 319, 239, 15` |
| Python | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| JavaScript | το καθολικό `fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| uLisp | οι λέξεις γραφικών της uLisp πάνω στην εικόνα (320x240, χρώματα RGB565) | `(draw-line 0 0 319 239 #xffff)` |
| Pascal | οι μονάδες `Crt`, `Graph` (το BGI), `Dos` | `Line(0, 0, 639, 479)` |
| Forth | οποιαδήποτε συνάρτηση κατά όνομα: `FK-SYM`, `CALL0`..`CALL7` | `FK: fk_gfx_line LINE  0 0 319 239 15 LINE CALL5 DROP` |
| Wren | `import "fk" for Gfx, Text, Fk` | `Gfx.line(0, 0, 319, 239, 15)` |
| Perl | το πακέτο `FK`: `FK::Gfx::line`, `FK::Text::puts`, `FK::beep`... | `FK::Gfx::line(0, 0, 319, 239, 15)` |
| Tcl | εντολές `fk::gfx::line`, `fk::text::puts`, `fk::beep`... | `fk::gfx::line 0 0 319 239 15` |
| Berry | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| Scheme | συναρτήσεις `fk-gfx-line`, `fk-text-puts`, `fk-beep`... | `(fk-gfx-line 0 0 319 239 15)` |
| Java | το πακέτο `fk`: `fk.Fk`, `fk.Gfx`, `fk.Text`... | `Gfx.line(0, 0, 319, 239, 15)` |
| Assembly | `bl` προς οποιαδήποτε συνάρτηση | `bl fk_gfx_line` |

## Κάθε γλώσσα

### BBC BASIC

Η BBC BASIC του R. T. Russell (ο διερμηνευτής της BBCSDL, με τον αποτιμητή χαμηλής στοίβας και τον assembler ARMv8-M του PicoBB). Ένα πρόγραμμα σε κείμενο (`.bas`) μετατρέπεται σε tokens καθώς φορτώνεται· το `.bbc` είναι η μορφή της ίδιας της BBC BASIC. Ξεκινά στην οθόνη κειμένου του frank-dev (80x30, η γραμματοσειρά της οθόνης, UTF-8· το `MODE 127` επιστρέφει σε αυτήν), όπου ό,τι τυπώνει μένει και μετά το τέλος. Τα `MODE 0`..`15` είναι οι λειτουργίες του BBC Micro και της BBC BASIC for Windows σε εικόνα 640x480 (οι παλιές στο μέγεθός τους, μέσα σε περίγραμμα)· το `MODE 16` είναι 640x480 σε 16 χρώματα, το `17` σε 256, το `18` 320x240 σε 256, το `19` 320x240 σε 16 με μεγάλο κείμενο, το `20` 640x240 σε 256. Το `SYS "name", args TO r%` καλεί οποιαδήποτε συνάρτηση του [api.md](fk-api) ή της βιβλιοθήκης της C με το όνομά της. Το Escape σταματά ένα πρόγραμμα με το σφάλμα 17 της BBC BASIC. Η αναδρομή φτάνει περίπου σε βάθος 600 (στοίβα 512 KB στην PSRAM)· πέρα από αυτό εμφανίζεται "Recursion too deep" αντί για κατάρρευση. Τα `SOUND` και `ENVELOPE` είναι του BBC Micro (`lang/bbcbasic/bbsound.c`): τα τρία κανάλια τετραγωνικού κύματος του τσιπ ήχου του και ένα θορύβου, με:
- τονικά ύψη σε τέταρτα του ημιτονίου (το 53 είναι το μεσαίο ντο)·
- διάρκειες σε εικοστά του δευτερολέπτου·
- τέσσερις νότες στην ουρά κάθε καναλιού, με το SOUND να περιμένει αν η ουρά είναι γεμάτη·
- τις σημαίες hold, sync και flush του αριθμού καναλιού (`&HSFN`)·
- τα τμήματα τονικού ύψους του `ENVELOPE` και τα attack, decay, sustain και release.

Το `SOUND OFF` σιγεί τα πάντα, και το `ADVAL(-5..-8)` είναι ο χώρος στην ουρά κάθε καναλιού (`examples/bbcbasic/sound.bas`). Δεν υπάρχουν ακόμη: οι εντολές `*` που χρειάζονται DOS.

### MicroPython

Η μεταφορά `lang/micropython` ("frank"): Python 3.4 με μεγάλους ακεραίους, αριθμούς κινητής υποδιαστολής διπλής ακρίβειας, `@micropython.native` και `@micropython.viper` (κώδικας Thumb-2 που παράγεται κατά την εκτέλεση), το REPL με τον επεξεργαστή γραμμής και τη συμπλήρωση με Tab. Modules: `fk` (με `fk.gfx.fb()`, τα byte της εικόνας ως `memoryview`, πάνω στο οποίο μπορεί να σχεδιάσει το `framebuf.FrameBuffer`), `os` και `open()` στην κάρτα, `time`, `math`, `json`, `re`, `random`, `struct`, `array`, `binascii`, `heapq`, `framebuf`, `uctypes`. Το heap φτάνει τα 4 MB PSRAM. Το `import x` βρίσκει το `x.py` στον κατάλογο του script και στο `/frankdev/lang/micropython/lib`. Ένα αρχείο κλείνει όταν το μαζέψει ο garbage collector: κλείστε το (`with open(...)`) πριν το αφαιρέσετε ή το μετονομάσετε.

### QuickJS

Το QuickJS του Fabrice Bellard: ES2023 με BigInt, `async`, modules (`.mjs`, ή αρχείο με `import` ή `export`: `import "x.js"` από την κάρτα). Εκτός από τη γλώσσα: `print`, `console.log` και τα υπόλοιπα, `setTimeout`, `setInterval` (εκτελούνται μετά το script, ως βρόχος συμβάντων), `scriptArgs`, `fs` (`read`, `write`, `list`, `remove`, `mkdir`, `exists`, `cwd`, `chdir`) και `fk`, όπου το `fk.gfx.fb()` είναι η εικόνα ως `ArrayBuffer` (`new Uint8Array(fk.gfx.fb())`). Χωρίς τα modules `std` και `os` (του ίδιου του QuickJS, για POSIX), χωρίς Atomics.

### uLisp

Η uLisp του David Johnson-Davies για ARM, 4.9c, με χώρο εργασίας 250.000 αντικειμένων στην PSRAM, τον επεξεργαστή γραμμής της (το Tab συμπληρώνει ένα όνομα, οι παρενθέσεις επισημαίνονται), τις λέξεις γραφικών της (`draw-line`, `fill-circle`, `with-gfx`...) σε εικόνα 320x240 με χρώματα RGB565, `with-sd-card` και `save-image` στην κάρτα, τους ακροδέκτες του κονέκτορα επέκτασης, I2C και SPI. Μια εικόνα μένει μέχρι να πατηθεί πλήκτρο και μετά επιστρέφει η γραμμή εντολών. Τα σχόλια ενός αρχείου φτάνουν ως το τέλος της γραμμής (ο αναγνώστης της ίδιας της uLisp πηδά στην επόμενη παρένθεση)· ένα σφάλμα αναφέρει τη γραμμή όπου αρχίζει η φόρμα του. Υπάρχει και ο assembler Thumb (`defcode`).

### Turbo Pascal

Η διάλεκτος του Turbo Pascal 5.5, μεταφρασμένη σε C στην πλακέτα από το p2c του Dave Gillespie, μεταγλωττισμένη από το TinyCC και συνδεδεμένη με το περιβάλλον εκτέλεσης του p2c και τις μονάδες: `Crt` (χρώματα, παράθυρο και δείκτης της οθόνης κειμένου, `ReadKey` με τους κωδικούς σάρωσης του PC, `Sound`), `Graph` και `Dos` (`GetTime`, `GetDate`, `FSplit`).

Το `Graph` είναι το BGI:
- VGA 640x480 σε 16 χρώματα, στυλ γραμμών, τα μοτίβα γεμίσματος, `FloodFill`, `PieSlice`, `GetImage`/`PutImage`·
- κείμενο στη γραμματοσειρά 8x8 του PC (κωδικοσελίδα 437, και οι 256 χαρακτήρες, όπως τους έπαιρνε το BGI από τη ROM) και στις διανυσματικές γραμματοσειρές του BGI, σε κάθε μέγεθος και στις δύο κατευθύνσεις: Triplex, Small, Sans Serif, Gothic, και οι Script, Simplex, Triplex Script, Complex, European και Bold του Turbo Pascal 7.

Οι διανυσματικές γραμματοσειρές είναι η αποκωδικοποίηση των αρχείων `.CHR` της Borland από το SDL_bgi. Βρίσκονται στο `/frankdev/lang/pascal/bgi` και διαβάζονται όταν ένα πρόγραμμα ζητήσει πρώτη φορά κάποια, όπως διάβαζε το BGI τα αρχεία του. Τα `ARTY.PAS` και `BGIDEMO.PAS` της Borland τρέχουν όπως είναι.

Η μετάφραση είναι το `/frankdev/lang/out/NAME.c`. Ένα λάθος που βλέπει το p2c έχει τη γραμμή του σε Pascal· ένα που βλέπει μόνο ο μεταγλωττιστής C (ένα άγνωστο όνομα) δείχνει μέσα σε εκείνο το αρχείο C.

### pForth

Η pForth του Phil Burk, ANS Forth με αριθμούς κινητής υποδιαστολής, τοπικές μεταβλητές και `SEE`. Η πρώτη εκτέλεση χτίζει το λεξικό της (`/frankdev/lang/forth/pforth.dic`) από τον κώδικα στο `/frankdev/lang/forth/fth`, σε περίπου ένα δευτερόλεπτο· διαγράψτε το αρχείο για να χτιστεί ξανά. Το API της πλακέτας κατά όνομα: το `S" fk_beep" FK-SYM` δίνει τη διεύθυνση μιας συνάρτησης, τα `CALL0`..`CALL7` την καλούν με τόσα ορίσματα και αφήνουν το αποτέλεσμά της, το `FK: fk_beep BEEP` φτιάχνει μια σταθερά, το `FK-Z ( c-addr u -- z )` μια συμβολοσειρά C.

### Wren

Η Wren 0.4 του Robert Nystrom με τα modules `meta` και `random`· το `import "x"` διαβάζει το `x.wren` από τον κατάλογο του script ή το `/frankdev/lang/wren`. `import "fk" for Fk, Gfx, Text, Audio, Music, Sound, Net, Rtc, Gpio...`: στατικές μέθοδοι με ονόματα όπως στο [api.md](fk-api) (`Gfx.line`, `Text.put`, `Fk.beep`, `Fk.time_us`), το `Fk.key()` ως `[code, char, mods, hid]` ή `null`, οι σταθερές ως `Fk.KEY_UP` και παρόμοια. Η γραμμή εντολών δέχεται γραμμές μέχρι να κλείσουν τα άγκιστρα.

### Assembly

Το `gcc` του firmware κάνει assemble το αρχείο με το fkas, το συνδέει με το TinyCC στη βιβλιοθήκη της C και στα `fk_*`, και το εκτελεί (`/frankdev/lang/out/NAME.elf`). Το fkas δέχεται Thumb-1 σε σύνταξη "divided", όπως τη γράφει το gcc 2.95: `mov`, `add`, `ldr rX, label` από literal pool (χωρίς `=value`), `bl`, `push`/`pop`, τις οδηγίες `.text .data .bss .align .global .thumb_func .word .short .byte .ascii .asciz .space .comm`. Οι BBC BASIC και uLisp έχουν δικούς τους assembler Thumb-2.

### Perl

Perl 5.40 ως miniperl: ολόκληρη η γλώσσα (κανονικές εκφράσεις, αναφορές, closures, `local`, formats, `sprintf`, `pack`, `sort`, συμβολοσειρές Unicode) με ακεραίους 64 bit, και τα modules που είναι γραμμένα σε Perl:
- pragmas: `strict`, `warnings`, `constant`, `overload`, `parent`, `utf8`, `feature`, `lib`·
- `Carp`, `Exporter`, `Data::Dumper`, `JSON::PP`, `Getopt::Long`, `Time::Local`, τα modules `Text::`, `Term::ANSIColor`, `Math::BigInt`, `Math::Complex`, `Benchmark`·
- `List::Util` και `Scalar::Util`, ξαναγραμμένα σε Perl, αφού τα αρχικά είναι μεταγλωττισμένα.

Βρίσκονται στο `/frankdev/lang/perl/lib`· τα δικά σας μπαίνουν στο `/frankdev/lang/perl/site` ή δίπλα στο script (`use lib`). Μεταγλωττισμένα modules (`POSIX`, `Socket`, `Storable`) δεν υπάρχουν. Ούτε διεργασίες: το frank-dev εκτελεί ένα πρόγραμμα τη φορά, οπότε `fork`, `system`, pipes και backticks αποτυγχάνουν (το `$?` είναι -1). Αρχεία, `%ENV` (για την εκτέλεση), `stat`, `opendir` και `$!{ENOENT}` λειτουργούν.

Το API της πλακέτας είναι το πακέτο `FK`, διαθέσιμο από την αρχή· το `use FK` προσθέτει τις σταθερές:
- συναρτήσεις με ονόματα όπως στο [api.md](fk-api): `FK::Gfx::line`, `FK::Text::puts`, `FK::beep`, `FK::time_us`·
- `FK::key()` ως `(code, mods, hid)` ή κενή λίστα·
- σταθερές όπως `FK::KEY_UP`.

Ένα `die` που δεν πιάνει κανένα `eval`, ή ένα συντακτικό σφάλμα, πηγαίνει στο IDE με τη γραμμή του. Σκέτο `perl` είναι γραμμή εντολών: μια γραμμή εκτελείται και τυπώνεται η τιμή της. Η εκκίνηση παίρνει περίπου 2 s, αφού ο διερμηνευτής είναι 3 MB.

### Tcl

Η Jim Tcl του Steve Bennett: η γλώσσα της Tcl 8.5 (λίστες, dict, `proc`, `upvar`, `uplevel`, `apply`, `lmap`, `try`, `regexp`), με:
- πίνακες, `clock`, `glob`, `file`·
- αρχεία μέσω `open`, `gets` και `puts`·
- ακεραίους 64 bit.

Το `exec` αποτυγχάνει, αφού δεν υπάρχουν διεργασίες. Το API της πλακέτας είναι εντολές (`fk::gfx::line 0 0 319 239 15`, `fk::text::puts`, `fk::beep 440 100`)· το `fk::key` δίνει `{code mods hid}` ή `{}`, και οι σταθερές είναι μεταβλητές όπως `$::fk::KEY_UP`. Σκέτο `tcl` είναι η γραμμή εντολών του jimsh.

### Berry

Η Berry, η γλώσσα script του Tasmota: κλάσεις, closures, maps, λίστες, ranges, `bytes`, και τα modules `string`, `math`, `json`, `os`, `time`, `introspect`. Το `import fk` είναι το API της πλακέτας:
- συναρτήσεις: `fk.gfx.line(0, 0, 319, 239, 15)`, `fk.text.puts`, `fk.beep(440, 100)`·
- `fk.key()` ως `[code, mods, hid]` ή `nil`·
- σταθερές όπως `fk.KEY_UP`.

Το διαμορφώνει το `fk.be` στο `/frankdev/lang/berry`· τα δικά σας modules μπαίνουν εκεί ή δίπλα στο script. Σκέτο `berry` είναι η γραμμή εντολών της.

### Scheme

Η s7 του Bill Schottstaedt: R7RS με:
- πίνακες κατακερματισμού και διανύσματα κάθε είδους, που καλούνται ως συναρτήσεις·
- `define-macro`, περιβάλλοντα πρώτης τάξης, `format`·
- ακριβείς ρητούς αριθμούς και ακεραίους 64 bit.

Χωρίς μιγαδικούς αριθμούς, χωρίς μεγάλους ακεραίους. Το API της πλακέτας είναι συναρτήσεις: `(fk-gfx-line 0 0 319 239 15)`, `(fk-text-puts ...)`, `(fk-beep 440 100)`· το `(fk-key)` δίνει `(code mods hid)` ή `#f`, και οι σταθερές έχουν μορφή `fk-KEY-UP`. Σκέτο `scheme` είναι γραμμή εντολών που δέχεται γραμμές μέχρι να κλείσουν οι παρενθέσεις.

Οι τρεις μοιράζονται με την Perl το `lang/common/posix`: περιγραφείς αρχείων πάνω στα αρχεία της πλακέτας, stat, ένα περιβάλλον, και ό,τι παραλείπει η βιβλιοθήκη της C. Τα σφάλματά τους πηγαίνουν στο IDE με τη γραμμή τους, και το Ctrl+C τις σταματά.

### Java

Η miniJVM του Gust: Java 8 (κλάσεις, generics, lambdas, εξαιρέσεις, νήματα, οι συλλογές του `java.util`, `StringBuilder`, `Math`) που διερμηνεύεται από αρχεία class. Η πλακέτα δεν μεταγλωττίζει Java: `javac --release 8` σε υπολογιστή με το `build-lang/minijvm_rt.jar` (`examples/java/build.sh`), και μετά το `.class` στην κάρτα. Το `java Hello.class`, ή Enter ή Ctrl+F9 στο `Hello.java`, εκτελεί την κλάση που βρίσκεται δίπλα του· το `java app.jar Main` ένα jar. Το API της πλακέτας είναι το πακέτο `fk` (`import fk.Gfx;`): στατικές μέθοδοι με ονόματα όπως στο [api.md](fk-api) (`Gfx.line`, `Text.puts`, `Fk.beep`, `Fk.time_us`· `Text.gotoXY` και `Gfx.doubleBuffer`, αφού τα `goto` και `double` ανήκουν στη Java), το `Fk.key()` ως `int[] {code, mods, hid}` ή `null`, οι σταθερές ως `Fk.KEY_UP`. Μια εξαίρεση που δεν την πιάνει κανείς πηγαίνει στο πλαίσιο Messages του IDE με τη γραμμή του κώδικα του ίδιου του προγράμματος από όπου προήλθε. Η εκκίνηση παίρνει περίπου 4 s (περίπου 290 κλάσεις διαβάζονται από το jar). Η μνήμη της JVM είναι ένα μπλοκ 6,2 MB της PSRAM: το Hello χρησιμοποιεί 4,6 MB, ένα πρόγραμμα με lambdas, ένα νήμα και `String.format` 5,5 MB· πέρα από αυτό, η εκτέλεση τελειώνει με "out of memory". Το `lang/java/NOTES.md` περιγράφει πώς η μεταφορά έφτασε να τρέχει.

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

Το `output = c` κάνει το πρόγραμμα μεταφραστή (`elf SCRIPT OUT.c`) που την έξοδό του σε C την εκτελεί το TinyCC, με τα `cflags` μπροστά (Pascal). Το `build = gcc` δεν έχει διερμηνευτή: το gcc του firmware χτίζει το αρχείο (assembly). Μια γραμμή που αρχίζει με `;` ή `#` είναι σχόλιο· μετά από μια τιμή, ανήκει στην τιμή.

## Προσθήκη γλώσσας

1. Χτίστε τον διερμηνευτή της ως πρόγραμμα με το `tools/fkcc` (C ή C++, `-c` για βιβλιοθήκη): η `main(argc, argv)` παίρνει το script ως `argv[1]`, η βιβλιοθήκη της C είναι της πλακέτας (`src/cc/include`), και το `fkcc` απορρίπτει ένα σύμβολο που δεν έχει το firmware. Η C++ μένει χωρίς εξαιρέσεις, RTTI και στατικούς constructors.
2. Πάρτε τη μνήμη του από τη `malloc` (PSRAM), διαβάστε το κάτω όριο της στοίβας από το `MSPLIM` αν ελέγχει το βάθος του, καλείτε πότε πότε την `fk_yield()` από τον βρόχο του, και την `fk_error_at(file, line, text)` όταν αποτυγχάνει ένα script.
3. Συνδέστε το API: το `lang/common/fkapi.py` έχει γεννήτορες για MicroPython, QuickJS και Wren που μπορείτε να αντιγράψετε· μια γλώσσα που καλεί C με διεύθυνση μπορεί να χρησιμοποιήσει την `fk_sym(name)`.
4. Βάλτε το `.elf` στο `/frankdev/lang` και μια ενότητα στο `languages.ini`.

Παραδείγματα είναι οι μεταφορές που υπάρχουν ήδη εδώ: το `lang/<lang>/` έχει το script build της καθεμιάς και το κομμάτι του frank-dev· το `third_party/<lang>/` τον πηγαίο κώδικά της, με σημειωμένες τις αλλαγές.
