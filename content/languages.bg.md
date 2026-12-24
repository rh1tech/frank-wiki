---
title: Езиците
source: 634cc54e3e6a
---

Освен C (TinyCC, gcc 2.95, `tools/fkcc`) и Lua, които са във фърмуера, frank-dev изпълнява езици, чиито интерпретатори са програми на картата, в `/frankdev/lang`. Всеки е описан в `/frankdev/lang/languages.ini`, затова език се добавя, обновява или маха без нов фърмуер.

| Команда | Език | Файлове | Интерпретатор | Решето* |
|---|---|---|---|---|
| `basic` | BBC BASIC (на R. T. Russell, BASIC V със структури, 64-битови цели числа, ARM асемблер) | `.bas` `.bbc` | `bbcbasic.elf`, 208 KB | 3130 ms |
| `python` | MicroPython 1.30 (Python 3.4 и повече) | `.py` | `micropython.elf`, 434 KB | 599 ms |
| `js` | QuickJS (ES2023: класове, BigInt, promises, модули) | `.js` `.mjs` | `quickjs.elf`, 784 KB | 322 ms |
| `lisp` | uLisp 4.9c (подмножество на Common Lisp) | `.lsp` `.lisp` | `ulisp.elf`, 190 KB | 5711 ms |
| `pascal` | Turbo Pascal 5.5 (p2c към C, компилира го TinyCC) | `.pas` `.pp` | `p2c.elf`, 540 KB | 30 ms |
| `forth` | pForth (ANS Forth) | `.fth` `.fs` `.4th` | `pforth.elf`, 54 KB | 277 ms |
| `wren` | Wren 0.4 (класове, fibers) | `.wren` | `wren.elf`, 153 KB | 845 ms |
| `perl` | Perl 5.40 (miniperl: целият език и модулите, написани на Perl) | `.pl` `.pm` | `perl.elf`, 3,1 MB, и `perl/lib` | 1144 ms |
| `tcl` | Tcl (Jim Tcl 0.84) | `.tcl` | `tcl.elf`, 235 KB | 3314 ms |
| `berry` | Berry (класове, closures, малка бърза виртуална машина) | `.be` | `berry.elf`, 261 KB, и `berry/fk.be` | 2018 ms |
| `scheme` | Scheme (s7: R7RS и повече) | `.scm` `.ss` | `scheme.elf`, 1,5 MB | 4805 ms |
| `java` | Java 8 (miniJVM; javac на компютър) | `.java` `.class` `.jar` | `java.elf`, 398 KB, и `java/minijvm_rt.jar` | 208 ms |
| `asm` | Асемблер ARM Thumb (fkas, от фърмуера) | `.s` `.asm` | `gcc` от фърмуера | — |

\* `examples/<lang>/bench.*`: простите числа до 8190, десет пъти, на PGA при 504 MHz. Същото на C (TinyCC) отнема 18 ms, на Lua – 593 ms.

## Изпълнение

- `run hello.py`, `python hello.py` или Enter върху файла във файловия мениджър.
- Само `python` (`basic`, `js`, `lisp`, `forth`, `wren`): интерактивният режим на езика.
- `lang` изброява езиците и казва кои липсват на картата.
- В IDE Ctrl+F9 изпълнява файла от прозореца. Грешката се появява в панела Messages с реда си и курсорът отива там (Alt+F8 – следващата). Ключовите думи се оцветяват според `languages.ini`.
- Ctrl+C (Ctrl+Break) спира всеки от тях; паметта, файловете и екранът се връщат, както при всяка програма.

`tools/sdcard.sh` слага интерпретаторите (в `lang/`) и `examples/<lang>` (като `<lang>/`) в `sdcard/frankdev`, за да ги копирате на картата (`tools/card.sh` ги качва); `tools/langs.sh` компилира само интерпретаторите.

## API на платката

Всеки език стига до `<fk.h>` ([api.md](fk-api)): текстовия екран, графиката, клавишите, мишката и геймпадовете, звука, мрежата, часовника, разширителния конектор. Образецът е таблицата `fk` в Lua; `lang/common/fkapi.py` създава простата част на всяко свързване от самия `fk.h`, затова те растат заедно с API.

| Език | Как | Пример |
|---|---|---|
| BBC BASIC | собственият VDU (`MODE`, `PLOT`, `DRAW`, `CIRCLE`, `GCOL`, `COLOUR`) и `SYS` по име | `SYS "fk_gfx_line", 0, 0, 319, 239, 15` |
| Python | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| JavaScript | глобалният обект `fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| uLisp | графичните думи на uLisp върху изображението (320x240, цветове RGB565) | `(draw-line 0 0 319 239 #xffff)` |
| Pascal | модулите `Crt`, `Graph` (BGI), `Dos` | `Line(0, 0, 639, 479)` |
| Forth | всяка функция по име: `FK-SYM`, `CALL0`..`CALL7` | `FK: fk_gfx_line LINE  0 0 319 239 15 LINE CALL5 DROP` |
| Wren | `import "fk" for Gfx, Text, Fk` | `Gfx.line(0, 0, 319, 239, 15)` |
| Perl | пакетът `FK`: `FK::Gfx::line`, `FK::Text::puts`, `FK::beep`... | `FK::Gfx::line(0, 0, 319, 239, 15)` |
| Tcl | командите `fk::gfx::line`, `fk::text::puts`, `fk::beep`... | `fk::gfx::line 0 0 319 239 15` |
| Berry | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| Scheme | функциите `fk-gfx-line`, `fk-text-puts`, `fk-beep`... | `(fk-gfx-line 0 0 319 239 15)` |
| Java | пакетът `fk`: `fk.Fk`, `fk.Gfx`, `fk.Text`... | `Gfx.line(0, 0, 319, 239, 15)` |
| Асемблер | `bl` към всяка функция | `bl fk_gfx_line` |

## Поотделно за всеки език

### BBC BASIC

BBC BASIC на R. T. Russell (интерпретаторът на BBCSDL с пестящото стека изчисляване и ARMv8-M асемблера на PicoBB). Програма като текст (`.bas`) се превръща в лексеми при зареждане; `.bbc` е собственият формат на BBC BASIC. Тръгва на текстовия екран на frank-dev (80x30, шрифтът на екрана, UTF-8; `MODE 127` се връща към него) и отпечатаното остава там след края. `MODE 0`..`15` са режимите на BBC Micro и BBC BASIC for Windows върху изображение 640x480 (старите – в собствените си размери, с рамка); `MODE 16` е 640x480 в 16 цвята, `17` – в 256, `18` – 320x240 в 256, `19` – 320x240 в 16 с едър текст, `20` – 640x240 в 256. `SYS "name", args TO r%` извиква по име всяка функция от [api.md](fk-api) или от библиотеката на C. Escape спира програмата с грешка 17 на BBC BASIC. Рекурсията стига до около 600 нива (стек от 512 KB в PSRAM); след това има „Recursion too deep“ вместо срив. `SOUND` и `ENVELOPE` са като на BBC Micro (`lang/bbcbasic/bbsound.c`): трите канала с правоъгълен сигнал и шумовият канал на звуковия му чип, с:
- височини в четвъртини от полутона (53 е средното до);
- продължителности в двадесети от секундата;
- четири ноти в опашката на всеки канал; SOUND към пълна опашка чака;
- флаговете hold, sync и flush в номера на канала (`&HSFN`);
- секциите за височина на `ENVELOPE` и attack, decay, sustain и release.

`SOUND OFF` заглушава всичко, а `ADVAL(-5..-8)` дава свободното място в опашката на всеки канал (`examples/bbcbasic/sound.bas`). Още липсват: командите `*`, които се нуждаят от DOS.

### MicroPython

Портът `lang/micropython` („frank“): Python 3.4 с големи цели числа, дробни числа с двойна точност, `@micropython.native` и `@micropython.viper` (код Thumb-2, създаван по време на изпълнение), REPL с редактор на реда и допълване с Tab. Модули: `fk` (с `fk.gfx.fb()`, байтовете на изображението като `memoryview`, върху който може да рисува `framebuf.FrameBuffer`), `os` и `open()` за картата, `time`, `math`, `json`, `re`, `random`, `struct`, `array`, `binascii`, `heapq`, `framebuf`, `uctypes`. Хийпът е до 4 MB от PSRAM. `import x` намира `x.py` в директорията на скрипта и в `/frankdev/lang/micropython/lib`. Файлът се затваря, когато го събере garbage collector: затворете го (`with open(...)`), преди да го изтриете или преименувате.

### QuickJS

QuickJS на Fabrice Bellard: ES2023 с BigInt, `async`, модули (`.mjs` или файл с `import` или `export`: `import "x.js"` от картата). Освен езика: `print`, `console.log` и останалите, `setTimeout`, `setInterval` (изпълняват се след скрипта, като цикъл на събитията), `scriptArgs`, `fs` (`read`, `write`, `list`, `remove`, `mkdir`, `exists`, `cwd`, `chdir`) и `fk`, чиято `fk.gfx.fb()` е изображението като `ArrayBuffer` (`new Uint8Array(fk.gfx.fb())`). Няма модули `std` и `os` (тези на QuickJS са за POSIX), няма Atomics.

### uLisp

uLisp за ARM на David Johnson-Davies, 4.9c, с работна област от 250 000 обекта в PSRAM, редактора му за реда (Tab допълва име, скобите се открояват), графичните му думи (`draw-line`, `fill-circle`, `with-gfx`...) върху изображение 320x240 с цветове RGB565, `with-sd-card` и `save-image` на картата, изводите на разширителния конектор, I2C и SPI. Изображението остава до натискане на клавиш, после се връща интерактивният режим. Коментарите във файл стигат до края на реда (собственият четец на uLisp прескача до следващата скоба); грешката съобщава реда, на който започва изразът ѝ. Има го и асемблера Thumb (`defcode`).

### Turbo Pascal

Диалектът на Turbo Pascal 5.5, превеждан на C от p2c на Dave Gillespie на самата платка, компилиран от TinyCC и свързан със средата за изпълнение на p2c и модулите: `Crt` (цветовете, прозорецът и курсорът на текстовия екран, `ReadKey` със скан кодовете на PC, `Sound`), `Graph` и `Dos` (`GetTime`, `GetDate`, `FSplit`).

`Graph` е BGI:
- VGA 640x480 в 16 цвята, стилове на линиите, шарки за запълване, `FloodFill`, `PieSlice`, `GetImage`/`PutImage`;
- текст с шрифта 8x8 на PC (кодова таблица 437, всичките 256 знака, както BGI ги взема от ROM) и с векторните шрифтове на BGI, във всеки размер и в двете посоки: Triplex, Small, Sans Serif, Gothic, както и Script, Simplex, Triplex Script, Complex, European и Bold от Turbo Pascal 7.

Векторните шрифтове са файловете `.CHR` на Borland, декодирани от SDL_bgi. Намират се в `/frankdev/lang/pascal/bgi` и се четат, когато програма за пръв път поиска шрифт, както BGI чете своите файлове. `ARTY.PAS` и `BGIDEMO.PAS` на Borland вървят без промяна.

Преводът е `/frankdev/lang/out/NAME.c`. Грешка, която вижда p2c, е с реда си в Pascal; такава, която вижда само компилаторът на C (непознато име), сочи към този C файл.

### pForth

pForth на Phil Burk, ANS Forth с дробни числа, локални променливи и `SEE`. Първото стартиране изгражда речника му (`/frankdev/lang/forth/pforth.dic`) от изходния код в `/frankdev/lang/forth/fth` за около секунда; изтрийте файла, за да го изгради отново. API на платката по име: `S" fk_beep" FK-SYM` дава адреса на функция, `CALL0`..`CALL7` я извикват с толкова аргумента и оставят резултата, `FK: fk_beep BEEP` създава константа, `FK-Z ( c-addr u -- z )` – C низ.

### Wren

Wren 0.4 на Robert Nystrom с модулите `meta` и `random`; `import "x"` чете `x.wren` от директорията на скрипта или от `/frankdev/lang/wren`. `import "fk" for Fk, Gfx, Text, Audio, Music, Sound, Net, Rtc, Gpio...`: статични методи с имената от [api.md](fk-api) (`Gfx.line`, `Text.put`, `Fk.beep`, `Fk.time_us`), `Fk.key()` като `[code, char, mods, hid]` или `null`, константите като `Fk.KEY_UP` и подобни. Интерактивният режим приема редове, докато скобите се затворят.

### Assembly

`gcc` от фърмуера асемблира файла с fkas, свързва го чрез TinyCC с библиотеката на C и `fk_*` и го изпълнява (`/frankdev/lang/out/NAME.elf`). fkas приема Thumb-1 в „divided“ синтаксис, както го пише gcc 2.95: `mov`, `add`, `ldr rX, label` от област с константи (без `=value`), `bl`, `push`/`pop`, директивите `.text .data .bss .align .global .thumb_func .word .short .byte .ascii .asciz .space .comm`. BBC BASIC и uLisp имат собствени асемблери за Thumb-2.

### Perl

Perl 5.40 като miniperl: целият език (регулярни изрази, препратки, closures, `local`, формати, `sprintf`, `pack`, `sort`, Unicode низове) с 64-битови цели числа и модулите, написани на Perl:
- прагми: `strict`, `warnings`, `constant`, `overload`, `parent`, `utf8`, `feature`, `lib`;
- `Carp`, `Exporter`, `Data::Dumper`, `JSON::PP`, `Getopt::Long`, `Time::Local`, модулите `Text::`, `Term::ANSIColor`, `Math::BigInt`, `Math::Complex`, `Benchmark`;
- `List::Util` и `Scalar::Util`, написани наново на Perl, защото оригиналните са компилирани.

Те са в `/frankdev/lang/perl/lib`; вашите отиват в `/frankdev/lang/perl/site` или до скрипта (`use lib`). Компилираните модули (`POSIX`, `Socket`, `Storable`) ги няма. Няма и процеси: frank-dev изпълнява по една програма, затова `fork`, `system`, каналите и обратните апострофи се провалят (`$?` е -1). Файловете, `%ENV` (за изпълнението), `stat`, `opendir` и `$!{ENOENT}` работят.

API на платката е пакетът `FK`, наличен от самото начало; `use FK` добавя константите:
- функции с имената от [api.md](fk-api): `FK::Gfx::line`, `FK::Text::puts`, `FK::beep`, `FK::time_us`;
- `FK::key()` като `(code, mods, hid)` или празен списък;
- константи като `FK::KEY_UP`.

`die`, който никой `eval` не прихваща, или синтактична грешка отива в IDE с реда си. Само `perl` е интерактивен режим: редът се изпълнява и се отпечатва стойността му. Стартирането отнема около 2 s, защото интерпретаторът е 3 MB.

### Tcl

Jim Tcl на Steve Bennett: езикът на Tcl 8.5 (списъци, речници, `proc`, `upvar`, `uplevel`, `apply`, `lmap`, `try`, `regexp`), с:
- масиви, `clock`, `glob`, `file`;
- файлове чрез `open`, `gets` и `puts`;
- 64-битови цели числа.

`exec` се проваля, защото няма процеси. API на платката е от команди (`fk::gfx::line 0 0 319 239 15`, `fk::text::puts`, `fk::beep 440 100`); `fk::key` дава `{code mods hid}` или `{}`, а константите са променливи като `$::fk::KEY_UP`. Само `tcl` е интерактивният режим на jimsh.

### Berry

Berry, скриптовият език на Tasmota: класове, closures, карти, списъци, диапазони, `bytes` и модулите `string`, `math`, `json`, `os`, `time`, `introspect`. `import fk` е API на платката:
- функции: `fk.gfx.line(0, 0, 319, 239, 15)`, `fk.text.puts`, `fk.beep(440, 100)`;
- `fk.key()` като `[code, mods, hid]` или `nil`;
- константи като `fk.KEY_UP`.

Подрежда го `fk.be` в `/frankdev/lang/berry`; вашите модули отиват там или до скрипта. Само `berry` е интерактивният режим.

### Scheme

s7 на Bill Schottstaedt: R7RS с:
- хеш таблици и вектори от всякакъв вид, които се извикват като функции;
- `define-macro`, среди като пълноправни обекти, `format`;
- точни рационални числа и 64-битови цели числа.

Няма комплексни и големи цели числа. API на платката е от функции: `(fk-gfx-line 0 0 319 239 15)`, `(fk-text-puts ...)`, `(fk-beep 440 100)`; `(fk-key)` дава `(code mods hid)` или `#f`, а константите изглеждат така: `fk-KEY-UP`. Само `scheme` е интерактивен режим, който приема редове, докато скобите се затворят.

Трите споделят `lang/common/posix` с Perl: файлови дескриптори върху файловете на платката, stat, среда и онова, което липсва в библиотеката на C. Грешките им отиват в IDE с реда си, а Ctrl+C ги спира.

### Java

miniJVM на Gust: Java 8 (класове, generics, ламбда изрази, изключения, нишки, колекциите от `java.util`, `StringBuilder`, `Math`), интерпретирана от class файлове. Платката не компилира Java: `javac --release 8` на компютър срещу `build-lang/minijvm_rt.jar` (`examples/java/build.sh`), после `.class` файлът на картата. `java Hello.class`, Enter или Ctrl+F9 върху `Hello.java` изпълнява класа до него; `java app.jar Main` – jar файл. API на платката е пакетът `fk` (`import fk.Gfx;`): статични методи с имената от [api.md](fk-api) (`Gfx.line`, `Text.puts`, `Fk.beep`, `Fk.time_us`; `Text.gotoXY` и `Gfx.doubleBuffer`, защото `goto` и `double` са думи на Java), `Fk.key()` като `int[] {code, mods, hid}` или `null`, константите като `Fk.KEY_UP`. Изключение, което никой не прихваща, отива в панела Messages на IDE с реда от кода на програмата, от който идва. Стартирането отнема около 4 s (от jar файла се четат около 290 класа). Паметта на JVM е блок от 6,2 MB в PSRAM: Hello използва 4,6 MB, програма с ламбда изрази, нишка и `String.format` – 5,5 MB; над границата изпълнението завършва с „out of memory“. Как е пуснат портът, пише в `lang/java/NOTES.md`.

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

`output = c` прави програмата преводач (`elf SCRIPT OUT.c`), чийто C код се изпълнява от TinyCC, с `cflags` пред него (Pascal). `build = gcc` е без интерпретатор: файла компилира gcc от фърмуера (асемблер). Ред, който започва с `;` или `#`, е коментар; знак след стойност е част от стойността.

## Добавяне на език

1. Компилирайте интерпретатора му като програма с `tools/fkcc` (C или C++, `-c` за библиотека): `main(argc, argv)` получава скрипта като `argv[1]`, библиотеката на C е тази на платката (`src/cc/include`), а `fkcc` отказва символ, който фърмуерът няма. C++ е без изключения, RTTI и статични конструктори.
2. Вземайте паметта му от `malloc` (PSRAM), четете дъното на стека от `MSPLIM`, ако проверява дълбочината си, викайте `fk_yield()` от време на време от цикъла му и `fk_error_at(file, line, text)`, когато скрипт се провали.
3. Свържете API: в `lang/common/fkapi.py` има генератори за MicroPython, QuickJS и Wren, от които да копирате; език, който извиква C по адрес, може да използва `fk_sym(name)`.
4. Сложете `.elf` файла в `/frankdev/lang` и раздел в `languages.ini`.

Портовете тук са примерите: в `lang/<lang>/` са скриптът за компилиране и частта от frank-dev за всеки, а в `third_party/<lang>/` – изходният му код с отбелязани промени.
