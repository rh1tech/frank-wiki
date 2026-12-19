---
title: Мовы
source: 3bbcda1e4220
---

Акрамя C (TinyCC, gcc 2.95, `tools/fkcc`) і Lua, убудаваных у прашыўку,
frank-dev запускае мовы, інтэрпрэтатары якіх — праграмы на карце, у
`/frankdev/lang`. Кожная пазначана ў `/frankdev/lang/languages.ini`, таму мова
дадаецца, абнаўляецца або прыбіраецца без новай прашыўкі.

| Каманда | Мова | Файлы | Інтэрпрэтатар | Рэшата* |
|---|---|---|---|---|
| `basic` | BBC BASIC (Р. Т. Расэла, BASIC V са структурамі, 64-бітнымі цэлымі, асэмблерам ARM) | `.bas` `.bbc` | `bbcbasic.elf`, 208 КБ | 3130 мс |
| `python` | MicroPython 1.30 (Python 3.4 і больш) | `.py` | `micropython.elf`, 434 КБ | 599 мс |
| `js` | QuickJS (ES2023: класы, BigInt, праміс, модулі) | `.js` `.mjs` | `quickjs.elf`, 784 КБ | 322 мс |
| `lisp` | uLisp 4.9c (падмноства Common Lisp) | `.lsp` `.lisp` | `ulisp.elf`, 190 КБ | 5711 мс |
| `pascal` | Turbo Pascal 5.5 (p2c перакладае ў C, TinyCC кампілюе) | `.pas` `.pp` | `p2c.elf`, 540 КБ | 30 мс |
| `forth` | pForth (ANS Forth) | `.fth` `.fs` `.4th` | `pforth.elf`, 54 КБ | 277 мс |
| `wren` | Wren 0.4 (класы, файберы) | `.wren` | `wren.elf`, 153 КБ | 845 мс |
| `perl` | Perl 5.40 (miniperl: мова цалкам, модулі, напісаныя на Perl) | `.pl` `.pm` | `perl.elf`, 3,1 МБ, і `perl/lib` | 1144 мс |
| `tcl` | Tcl (Jim Tcl 0.84) | `.tcl` | `tcl.elf`, 235 КБ | 3314 мс |
| `berry` | Berry (класы, замыканні, маленькая хуткая VM) | `.be` | `berry.elf`, 261 КБ, і `berry/fk.be` | 2018 мс |
| `scheme` | Scheme (s7: R7RS і больш) | `.scm` `.ss` | `scheme.elf`, 1,5 МБ | 4805 мс |
| `java` | Java 8 (miniJVM; javac на ПК) | `.java` `.class` `.jar` | `java.elf`, 398 КБ, і `java/minijvm_rt.jar` | 208 мс |
| `asm` | Асэмблер ARM Thumb (fkas, з прашыўкі) | `.s` `.asm` | `gcc` прашыўкі | — |

\* `examples/<lang>/bench.*`: простыя лікі да 8190, дзесяць разоў, на PGA пры
504 МГц. Тое ж на C (TinyCC) займае 18 мс, на Lua — 593 мс.

## Як іх запускаць

- `run hello.py`, `python hello.py` або Enter на файле ў менеджары.
- `python` (`basic`, `js`, `lisp`, `forth`, `wren`) без аргументаў — запрашэнне мовы.
- `lang` выводзіць мовы і кажа, якіх няма на карце.
- У IDE Ctrl+F9 запускае файл у акне. Памылка вяртаецца ў панэль Messages
  з радком, і курсор пераходзіць туды (Alt+F8 — наступная). Ключавыя словы
  расфарбаваны так, як пералічаны ў `languages.ini`.
- Ctrl+C (Ctrl+Break) спыняе любую з іх; памяць, файлы і экран
  вяртаюцца, як у любой праграмы.

`tools/sdcard.sh` кладзе інтэрпрэтатары (у `lang/`) і `examples/<lang>` (як
`<lang>/`) у `sdcard/frankdev`, каб скапіяваць на карту (`tools/card.sh`
загружае яе); `tools/langs.sh` збірае толькі інтэрпрэтатары.

## API платы

Кожная мова дабіраецца да `<fk.h>` ([API](dev/api)): тэкставы экран, графіка,
клавішы, мыш і геймпады, гук, сетка, гадзіннік, раз'ём пашырэння. Узор —
табліца `fk` у Lua; `lang/common/fkapi.py` робіць простую частку кожнай прывязкі
з самога `fk.h`, так што яны ідуць за API, калі ён расце.

| Мова | Як | Прыклад |
|---|---|---|
| BBC BASIC | уласны VDU (`MODE`, `PLOT`, `DRAW`, `CIRCLE`, `GCOL`, `COLOUR`) і `SYS` па імені | `SYS "fk_gfx_line", 0, 0, 319, 239, 15` |
| Python | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| JavaScript | глабальны `fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| uLisp | графічныя словы uLisp на выяве (320x240, колеры RGB565) | `(draw-line 0 0 319 239 #xffff)` |
| Pascal | модулі `Crt`, `Graph` (BGI), `Dos` | `Line(0, 0, 639, 479)` |
| Forth | любая функцыя па імені: `FK-SYM`, `CALL0`..`CALL7` | `FK: fk_gfx_line LINE  0 0 319 239 15 LINE CALL5 DROP` |
| Wren | `import "fk" for Gfx, Text, Fk` | `Gfx.line(0, 0, 319, 239, 15)` |
| Perl | пакет `FK`: `FK::Gfx::line`, `FK::Text::puts`, `FK::beep`... | `FK::Gfx::line(0, 0, 319, 239, 15)` |
| Tcl | каманды `fk::gfx::line`, `fk::text::puts`, `fk::beep`... | `fk::gfx::line 0 0 319 239 15` |
| Berry | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| Scheme | функцыі `fk-gfx-line`, `fk-text-puts`, `fk-beep`... | `(fk-gfx-line 0 0 319 239 15)` |
| Java | пакет `fk`: `fk.Fk`, `fk.Gfx`, `fk.Text`... | `Gfx.line(0, 0, 319, 239, 15)` |
| Асэмблер | `bl` на любую функцыю | `bl fk_gfx_line` |

## Кожная мова

### BBC BASIC

BBC BASIC Р. Т. Расэла (інтэрпрэтатар BBCSDL, з вылічальнікам выразаў на
малым стэку і асэмблерам ARMv8-M з PicoBB). Праграма ў тэксце (`.bas`)
такенізуецца пры загрузцы; `.bbc` — уласны фармат BBC BASIC. Яна
запускаецца на тэкставым экране frank-dev (80x30, шрыфт экрана, UTF-8;
`MODE 127` вяртае да яго), дзе выведзенае застаецца пасля яе завяршэння.
`MODE 0`..`15` — рэжымы BBC Micro і BBC BASIC for Windows на выяве 640x480
(старыя — у сваіх памерах, у рамцы); `MODE 16` — 640x480 у 16 колерах, `17` —
у 256, `18` — 320x240 у 256, `19` — 320x240 у 16 з буйным тэкстам, `20` —
640x240 у 256. `SYS "name", args TO r%` выклікае любую функцыю [API](dev/api)
або бібліятэкі C па імені. Escape спыняе праграму з памылкай 17 BBC
BASIC. Рэкурсія сягае прыкладна 600 узроўняў (стэк 512 КБ у PSRAM); далей
— «Recursion too deep», а не збой. `SOUND` і `ENVELOPE` — як у BBC Micro
(`lang/bbcbasic/bbsound.c`): тры каналы прамавугольнай хвалі і адзін шумавы
яго гукавой мікрасхемы, з:
- вышынёй у чвэрцях паўтону (53 — до першай актавы);
- працягласцю ў дваццатых долях секунды;
- чаргой з чатырох нот на кожным канале, SOUND у поўную чаргу чакае;
- сцяжкамі ўтрымання, сінхранізацыі і скіду ў нумары канала (`&HSFN`);
- участкамі вышыні і атакай, спадам, падтрымкай і згасаннем у `ENVELOPE`.

`SOUND OFF` глушыць усё, а `ADVAL(-5..-8)` — вольнае месца ў чарзе
кожнага канала (`examples/bbcbasic/sound.bas`). Пакуль няма: каманд `*`, якім
патрэбны DOS.

### MicroPython

Порт `lang/micropython` («frank»): Python 3.4 з вялікімі цэлымі, float падвойнай
дакладнасці, `@micropython.native` і `@micropython.viper` (код Thumb-2, які ствараецца
падчас працы), REPL з рэдактарам радка і дапаўненнем па Tab. Модулі:
`fk` (з `fk.gfx.fb()`, байтамі выявы як `memoryview`, на якім можа
маляваць `framebuf.FrameBuffer`), `os` і `open()` на карце, `time`, `math`,
`json`, `re`, `random`, `struct`, `array`, `binascii`, `heapq`, `framebuf`,
`uctypes`. Куча — да 4 МБ PSRAM. `import x` знаходзіць `x.py` у каталогу скрыпта
і ў `/frankdev/lang/micropython/lib`. Файл закрываецца, калі яго збірае
зборшчык смецця: закрыйце яго (`with open(...)`), перш чым выдаляць або
перайменоўваць.

### QuickJS

QuickJS Фабрыса Белара: ES2023 з BigInt, `async`, модулямі (`.mjs` або файл з
`import` ці `export`: `import "x.js"` з карты). Акрамя мовы: `print`,
`console.log` і іншыя, `setTimeout`, `setInterval` (выконваюцца пасля
скрыпта, як цыкл падзей), `scriptArgs`, `fs` (`read`, `write`, `list`,
`remove`, `mkdir`, `exists`, `cwd`, `chdir`) і `fk`, у якога `fk.gfx.fb()` —
выява як `ArrayBuffer` (`new Uint8Array(fk.gfx.fb())`). Модуляў `std` і
`os` няма (уласныя модулі QuickJS — POSIX), Atomics таксама.

### uLisp

uLisp для ARM Дэвіда Джонсана-Дэвіса, 4.9c, з працоўнай вобласцю на 250 000
аб'ектаў у PSRAM, яго рэдактарам радка (Tab дапаўняе імя, дужкі
падсвечваюцца), яго графічнымі словамі (`draw-line`, `fill-circle`,
`with-gfx`...) на выяве 320x240 у колерах RGB565, `with-sd-card` і
`save-image` на карце, вывадамі раз'ёму пашырэння, I2C і SPI. Выява
застаецца да націскання клавішы, потым вяртаецца запрашэнне. Каментарыі ў
файле ідуць да канца радка (уласны чытач uLisp прапускае да
наступнай дужкі); памылка паведамляе радок, дзе пачынаецца яе форма.
Асэмблер Thumb (`defcode`) ёсць.

### Turbo Pascal

Дыялект Turbo Pascal 5.5, які перакладаецца ў C праграмай p2c Дэйва Гілеспі проста
на плаце, кампілюецца TinyCC і кампануецца з асяроддзем выканання p2c і
модулямі: `Crt` (колеры тэкставага экрана, акно, курсор, `ReadKey` са
скан-кодамі ПК, `Sound`), `Graph` і `Dos` (`GetTime`, `GetDate`, `FSplit`).

`Graph` — гэта BGI:
- VGA 640x480 у 16 колерах, стылі ліній, шаблоны заліўкі, `FloodFill`,
  `PieSlice`, `GetImage`/`PutImage`;
- тэкст шрыфтам ПК 8x8 (кодавая старонка 437, усе 256 знакаў, як BGI браў
  яго з ПЗП) і вектарнымі шрыфтамі BGI, любога памеру і ў абодвух
  кірунках: Triplex, Small, Sans Serif, Gothic і шрыфты Turbo Pascal 7
  Script, Simplex, Triplex Script, Complex, European і Bold.

Вектарныя шрыфты — расшыфроўка файлаў `.CHR` Borland з SDL_bgi. Яны ляжаць у
`/frankdev/lang/pascal/bgi` і чытаюцца, калі праграма ўпершыню запытвае
шрыфт, як BGI чытаў свае файлы. `ARTY.PAS` і `BGIDEMO.PAS` ад Borland працуюць
як ёсць.

Пераклад — `/frankdev/lang/out/NAME.c`. Памылка, якую бачыць p2c, паказвае на
радок Pascal; памылка, якую бачыць толькі кампілятар C (невядомае імя),
паказвае ў гэты файл C.

### pForth

pForth Філа Бёрка, ANS Forth з float, лакальнымі зменнымі і `SEE`. Першы
запуск будуе слоўнік (`/frankdev/lang/forth/pforth.dic`) з зыходнікаў у
`/frankdev/lang/forth/fth`, каля секунды; выдаліце файл, каб пабудаваць
нанова. API платы па імені: `S" fk_beep" FK-SYM` дае адрас функцыі,
`CALL0`..`CALL7` выклікаюць яе з такой колькасцю аргументаў і пакідаюць вынік,
`FK: fk_beep BEEP` робіць канстанту, `FK-Z ( c-addr u -- z )` — радок C.

### Wren

Wren 0.4 Роберта Ністрама з модулямі `meta` і `random`; `import "x"` чытае
`x.wren` з каталога скрыпта або `/frankdev/lang/wren`. `import "fk" for Fk,
Gfx, Text, Audio, Music, Sound, Net, Rtc, Gpio...`: статычныя метады,
названыя як у [API](dev/api) (`Gfx.line`, `Text.put`, `Fk.beep`,
`Fk.time_us`), `Fk.key()` як `[code, char, mods, hid]` або `null`, канстанты
як `Fk.KEY_UP` і падобныя. Запрашэнне прымае радкі, пакуль не закрыюцца
фігурныя дужкі.

### Асэмблер

`gcc` прашыўкі асэмбліруе файл fkas, кампануе яго TinyCC з бібліятэкай C і
`fk_*` і запускае (`/frankdev/lang/out/NAME.elf`). fkas прымае Thumb-1 у
сінтаксісе «divided», як піша gcc 2.95: `mov`, `add`, `ldr rX, label` з пула
літаралаў (без `=value`), `bl`, `push`/`pop`, дырэктывы `.text .data .bss
.align .global .thumb_func .word .short .byte .ascii .asciz .space .comm`.
У BBC BASIC і uLisp свае асэмблеры Thumb-2.

### Perl

Perl 5.40 як miniperl: мова цалкам (рэгулярныя выразы, спасылкі, замыканні,
`local`, фарматы, `sprintf`, `pack`, `sort`, радкі Unicode) з 64-бітнымі
цэлымі і модулямі, напісанымі на Perl:
- прагмы: `strict`, `warnings`, `constant`, `overload`, `parent`, `utf8`,
  `feature`, `lib`;
- `Carp`, `Exporter`, `Data::Dumper`, `JSON::PP`, `Getopt::Long`,
  `Time::Local`, модулі `Text::`, `Term::ANSIColor`, `Math::BigInt`,
  `Math::Complex`, `Benchmark`;
- `List::Util` і `Scalar::Util`, перапісаныя на Perl, бо іх
  уласныя — кампіляваныя.

Яны ляжаць у `/frankdev/lang/perl/lib`; свае кладзіце ў `/frankdev/lang/perl/site`
або побач са скрыптам (`use lib`). Кампіляваных модуляў (`POSIX`, `Socket`,
`Storable`) няма. Працэсаў таксама: frank-dev выконвае адну праграму за раз,
таму `fork`, `system`, каналы і адваротныя двукоссі не працуюць (`$?` роўна
-1). Файлы, `%ENV` (на час запуску), `stat`, `opendir` і `$!{ENOENT}`
працуюць.

API платы — пакет `FK`, даступны з самага пачатку; `use FK` дадае
канстанты:
- функцыі, названыя як у [API](dev/api): `FK::Gfx::line`, `FK::Text::puts`,
  `FK::beep`, `FK::time_us`;
- `FK::key()` як `(code, mods, hid)` або пусты спіс;
- канстанты накшталт `FK::KEY_UP`.

`die`, якую не перахапіў ніводны `eval`, або сінтаксічная памылка
трапляе ў IDE з радком. `perl` без аргументаў — запрашэнне: радок
выконваецца, і яго значэнне друкуецца. Запуск займае каля 2 с, бо
інтэрпрэтатар — 3 МБ.

### Tcl

Jim Tcl Стыва Бенэта: мова Tcl 8.5 (спісы, слоўнікі, `proc`, `upvar`,
`uplevel`, `apply`, `lmap`, `try`, `regexp`), з:
- масівамі, `clock`, `glob`, `file`;
- файламі праз `open`, `gets` і `puts`;
- 64-бітнымі цэлымі.

`exec` не працуе, бо працэсаў няма. API платы — каманды
(`fk::gfx::line 0 0 319 239 15`, `fk::text::puts`, `fk::beep 440 100`);
`fk::key` дае `{code mods hid}` або `{}`, а канстанты — зменныя накшталт
`$::fk::KEY_UP`. `tcl` без аргументаў — запрашэнне jimsh.

### Berry

Berry, скрыптовая мова Tasmota: класы, замыканні, слоўнікі, спісы, дыяпазоны,
`bytes` і модулі `string`, `math`, `json`, `os`, `time`, `introspect`.
`import fk` — API платы:
- функцыі: `fk.gfx.line(0, 0, 319, 239, 15)`, `fk.text.puts`, `fk.beep(440, 100)`;
- `fk.key()` як `[code, mods, hid]` або `nil`;
- канстанты накшталт `fk.KEY_UP`.

`fk.be` у `/frankdev/lang/berry` усё гэта ладкуе; свае модулі кладзіце туды
або побач са скрыптам. `berry` без аргументаў — яго запрашэнне.

### Scheme

s7 Біла Шотштэдта: R7RS з:
- хэш-табліцамі і вектарамі ўсіх відаў, ужывальнымі як функцыі;
- `define-macro`, асяроддзямі як значэннямі, `format`;
- дакладнымі рацыянальнымі лікамі і 64-бітнымі цэлымі.

Без камплексных лікаў і без вялікіх цэлых. API платы — функцыі:
`(fk-gfx-line 0 0 319 239 15)`, `(fk-text-puts ...)`, `(fk-beep 440 100)`;
`(fk-key)` дае `(code mods hid)` або `#f`, а канстанты выглядаюць як
`fk-KEY-UP`. `scheme` без аргументаў — запрашэнне, якое прымае радкі,
пакуль не закрыюцца дужкі.

Усе тры дзеляць з Perl `lang/common/posix`: дэскрыптары файлаў па-над файламі
платы, stat, асяроддзе і тое, чаго няма ў бібліятэцы C. Іх памылкі трапляюць у IDE
з радком, а Ctrl+C іх спыняе.

### Java

miniJVM ад Gust: Java 8 (класы, абагульненні, лямбды, выключэнні, патокі,
калекцыі `java.util`, `StringBuilder`, `Math`), якая інтэрпрэтуецца з файлаў
класаў. Плата не кампілюе Java: `javac --release 8` на ПК супраць
`build-lang/minijvm_rt.jar` (`examples/java/build.sh`), затым `.class` на карту.
`java Hello.class`, Enter або Ctrl+F9 на `Hello.java` запускае клас побач з
ім; `java app.jar Main` — jar. API платы — пакет `fk` (`import fk.Gfx;`):
статычныя метады, названыя як у [API](dev/api) (`Gfx.line`, `Text.puts`,
`Fk.beep`, `Fk.time_us`; `Text.gotoXY` і `Gfx.doubleBuffer`, бо `goto` і
`double` — словы Java), `Fk.key()` як `int[] {code, mods, hid}` або `null`,
канстанты як `Fk.KEY_UP`. Выключэнне, якое ніхто не перахапіў, трапляе ў
панэль Messages IDE з радком уласнага кода праграмы, адкуль яно прыйшло.
Запуск займае каля 4 с (з jar чытаецца каля 290 класаў). Памяць JVM —
блок 6,2 МБ PSRAM: Hello займае 4,6 МБ, праграма з лямбдамі, патокам і
`String.format` — 5,5 МБ; звыш гэтага запуск завяршаецца з «out of memory».
Як порт прымусілі працаваць — у `lang/java/NOTES.md`.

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

`output = c` робіць праграму перакладчыкам (`elf SCRIPT OUT.c`), чый C запускае
TinyCC, з `cflags` перад ім (Pascal). У `build = gcc` няма інтэрпрэтатара: файл
збірае gcc прашыўкі (асэмблер). Радок, які пачынаецца з `;` або `#`, —
каментарый; такі ж пасля значэння адносіцца да значэння.

## Як дадаць мову

1. Збярыце яе інтэрпрэтатар як праграму `tools/fkcc` (C або C++, `-c` для
   бібліятэкі): `main(argc, argv)` атрымлівае скрыпт як `argv[1]`, бібліятэка C
   — платы (`src/cc/include`), і `fkcc` адкідае сімвал, якога няма ў
   прашыўцы. C++ — без выключэнняў, RTTI і статычных канструктараў.
2. Бярыце памяць з `malloc` (PSRAM), чытайце дно стэка з `MSPLIM`, калі яна
   правярае глыбіню, час ад часу выклікайце `fk_yield()` са свайго цыкла
   і `fk_error_at(file, line, text)`, калі скрыпт падае.
3. Прывяжыце API: у `lang/common/fkapi.py` ёсць генератары для MicroPython,
   QuickJS і Wren, якія можна ўзяць за ўзор; мова, якая выклікае C па
   адрасе, можа карыстацца `fk_sym(name)`.
4. Пакладзіце `.elf` у `/frankdev/lang` і дадайце раздзел у `languages.ini`.

Порты тут і ёсць прыкладамі: у `lang/<lang>/` — скрыпт зборкі і частка frank-dev
кожнага; у `third_party/<lang>/` — яго зыходнікі, змены пазначаны.
