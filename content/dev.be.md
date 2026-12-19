---
title: frank-dev
description: Працоўнае месца праграміста проста на плаце: файлавы менеджар, IDE, кампілятары C, Lua і іншыя мовы, і API <fk.h>.
source: 6d084e6abfe8
---

Працоўнае месца праграміста для плат FRANK на RP2350. Яно запускаецца ў
двухпанэльны файлавы менеджар у духу Volkov Commander, з IDE ў стылі Turbo
Pascal, двума кампілятарамі C, якія працуюць проста на плаце (TinyCC і
gcc 2.95.3 з аптымізацыяй пад Thumb), Lua 5.4, іншымі мовамі з карты (BBC
BASIC, MicroPython, JavaScript, Lisp, Turbo Pascal, Forth, Wren, Perl, Tcl,
Berry, Scheme, Java, асэмблер) і адзіным API да ўсёй платы: тэкставага
экрана і графічных рэжымаў, гуку, клавіш, мышы і геймпадаў, гадзінніка,
сеткі і раз'ёму пашырэння. Пабудавана на [frank-sdk](https://github.com/rh1tech/frank-sdk);
распрацоўваецца на FRANK PGA (RP2350B, 8 МБ PSRAM).

Што яно ўмее, з карты:

- праглядаць, капіяваць, перамяшчаць і выдаляць файлы; камандны радок з невялікай абалонкай
- рэдагаваць C і Lua ў IDE і запускаць іх па Ctrl+F9 (TinyCC кампілюе
  за долі секунды)
- іншыя мовы з карты, пералічаныя ў `/frankdev/lang/languages.ini` (новая
  дадаецца без новай прашыўкі): BBC BASIC, MicroPython, QuickJS (JavaScript),
  uLisp, Turbo Pascal (p2c і TinyCC; дэма Borland працуюць), pForth, Wren,
  Perl 5, Tcl, Berry, Scheme, Java (miniJVM; javac на ПК) і асэмблер Thumb,
  кожная з API платы, сваім запрашэннем і сваімі памылкамі ў IDE
  ([мовы](dev/languages))
- `gcc @doom.gcc`: сабраць DOOM (89 файлаў) або Prince of Persia проста на плаце
  аптымізавальным кампілятарам і гуляць у іх
- запускаць праграмы, сабраныя на ПК (`tools/fkcc`), на поўнай хуткасці
- `uf2 game.c`, `uf2 game.lua`: зрабіць з любой праграмы асобную прашыўку
  (скрыпт Lua разам з яго модулямі), якая запускаецца з менеджара або
  запісваецца picotool
- выходзіць у інтэрнэт праз ESP-01 (Wi-Fi, DNS, TCP, TLS, UDP, HTTP)
- запускаць загружальныя праграмы PicoMite V8 (`.app`) як ёсць: праграмы з
  рэлізаў PicoMite (MicroPython, эмулятары, гульні, zip, SQLite, curl,
  інтэрнэт-радыё) працуюць з карты без змен
- паказваць выявы (PNG, JPEG, BMP, GIF) і граць музыку (MP3, FLAC, WAV, MOD)
  у менеджары або ў фоне, пакуль вы працуеце
- у праграмах: выявы, фонавая музыка і гукавыя эфекты з паўторам і
  панарамай, растравыя эфекты (дарога, падлога Mode 7, rotozoom, рабізна), патокі,
  JSON і рэгулярныя выразы, час з інтэрнэту

![Менеджар](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/commander.png)
![IDE з зыходнікам Tetris](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/ide.png)
![gcc 2.95.3 збірае праграму на плаце і запускае яе](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/gcc.png)
![Tetris, скампіляваны і запушчаны з IDE](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/tetris.png)
![Дэма plasma, 320x240 у 256 колерах](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/plasma.png)
![DOOM](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/doom.png)
![Prince of Persia, сабраны на плаце gcc](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/prince.png)

## Дакументацыя

| | |
|---|---|
| [Праца з frank-dev](dev/usage) | менеджар, абалонка, IDE, праекты, Lua, сетка, праграмы PicoMite, налады, клавішы |
| [Як пісаць праграмы](dev/programming) | TinyCC і gcc на плаце, праграмы, сабраныя на ПК, бібліятэка C, абмежаванні |
| [API: <fk.h>](dev/api) | `<fk.h>` цалкам, для C і для Lua |
| [Мовы](dev/languages) | мовы на карце: BBC BASIC, Python, JavaScript, Lisp, Pascal, Forth, Wren, Perl, Tcl, Berry, Scheme, Java, асэмблер; як дадаць сваю |
| [Кансоль распрацоўкі](dev/console) | кансоль распрацоўкі і інструменты стэнда |
| [Прыклады](dev/examples) | гульні (ад Tetris да DOOM), дэма, скрыпты Lua, утыліты |

## Платы

| Плата | Вобраз | Відэа |
|---|---|---|
| FRANK M2 (раскладка Murmulator 2.0: FRANK, FRANK PGA, MegaFRANK, miniFRANK) | `m2_`, `m2-pio_`, `m2-vga_` | HDMI (HSTX або PIO), VGA |
| Murmulator 1.x з Pico 2 (M1P2) | `m1_`, `m1-vga_` | HDMI (PIO), VGA |
| FRANK Next рэвізіі A | `na_` | HDMI |
| Waveshare RP2350-PiZero | `z0_` | HDMI (PIO) |
| FRANK Z0 | `fz_` | HDMI |
| FRANK Nano | `fn_` | HDMI |
| Olimex RP2350pc | `ol_` | HDMI |

Вывады бяруцца з файлаў плат frank-sdk. Дапаўненні FRANK PGA (сеткавы модуль
ESP-01, раз'ём пашырэння, магнітафонны ўваход, вывады яго гадзінніка) адносяцца да
M2; на іншых платах гэтыя выклікі паведамляюць, што дэталі няма (у FRANK Next свой
магнітафонны ўваход). На флэш-памяці 4 МБ у Murmulator 1.x frank-dev займае
верхнія 2 МБ, а запушчаная прашыўка — астатняе.

## Усталёўка

1. Прашыйце плату: утрымліваючы BOOTSEL, падключыце яе і скапіюйце вобраз для яе
   (`m2_frank-dev_A_BB.uf2` і астатнія, з `./release.sh`) на дыск, які з'явіўся
   (або `picotool load -x`).
2. Пакладзіце файлы карты на карту microSD у FAT32: `tools/sdcard.sh` збірае
   іх у `sdcard/` (мовы і іх прыклады, прыклады на C і Lua, сабраныя DOOM і
   Prince of Persia з зыходнікамі, `cc1.elf` для gcc) у выглядзе кораня карты:
   скапіюйце яго змесціва туды або загрузіце `tools/card.sh` пры падключанай
   плаце. (У рэлізе тое ж самае ляжыць у `frank-dev_A_BB_sdcard.zip`: распакуйце
   яго на карту.) Даных гульняў там няма: DOOM патрэбны WAD у `/idtech1`, Prince of
   Persia — яго файлы ў `/prince` ([examples/prince](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md)).
3. Загрузіцеся. Менеджар адкрываецца на карце (`C:`; USB-флэшка ў порце хаста —
   `D:`); F1 паказвае клавішы, `HELP` — каманды.

Дзве зборкі: у зборцы для распрацоўкі порт USB служыць кансоллю (і клавіятура
PS/2); рэлізная зборка (`-uart`) прымае USB-клавіятуры і мышы, а кансоль
у яе на UART.

## Зборка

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

`-pio` выводзіць выяву праз драйвер PIO HDMI з frank-sdk (`hdmi_pio`),
патрэбны платам, чые вывады HDMI недаступныя HSTX (Murmulator 1.x,
Waveshare RP2350-PiZero). Ён паказвае толькі 640x480: тэкст і рэжымы 1, 2
і 4 біты ў 16 колерах (шрыфт без мяккага згладжвання), 320x240 у 256; але не
800x600, 640x480 пры 8 бітах і не 16-бітныя рэжымы. Гук ідзе ў астравах
даных HDMI, як і з HSTX.

`-vga` працуе з маніторам VGA праз драйвер PIO VGA з frank-sdk (`vga_pio`,
вывады VGA платы: па два біты на чырвоны, зялёны і сіні, гэта значыць 64 колеры).
Ён паказвае 640x480: тэкст, 320x240 пры 4, 8 і 16 бітах і 640x480 пры 1, 2,
4 і 8; але не 800x600. Колеры палітры выводзяцца найбліжэйшымі з 64, і 16-бітныя
пікселі таксама. Гуку няма: VGA яго не перадае.

Патрэбныя Pico SDK (`PICO_SDK_PATH`, па змаўчанні `~/pico/pico-sdk`), набор
інструментаў Arm GNU і CMake з Ninja. `./flash.sh PGA` прашывае плату, указаную
ў `~/.config/frank/bench.yaml`, праз кансоль прашыўкі, без кнопкі.

## Як гэта ўладкавана

Ядро 1 малюе экран: тэкставы рэжым выводзіць 80x30 (640x480) або 100x37
(800x600) знакамесцаў па 8x16 кропак, усюды UTF-8, двума шрыфтамі; графічныя
рэжымы бяруцца з кадравага буфера ў SRAM або, для вялікіх, у PSRAM, які
ядро 1 капіюе з апярэджаннем праменя ў радковы кэш. Ядро 0 выконвае ўсё
астатняе: менеджар, IDE, кампілятары і праграмы.

Праграма — гэта вынік TinyCC (скампіляваны ў памяці і запушчаны) або
перамяшчальны аб'ект ELF (`.elf`), які кампануецца пры запуску; у абодвух
выпадках яна звязваецца з прашыўкай па імёнах, праз адну табліцу экспарту,
таму праграмы працягваюць працаваць пасля абнаўленняў прашыўкі. Запуск — гэта
вобласць бачнасці: яе куча, адкрытыя файлы, вывады і сокеты, экран
вяртаюцца, калі яна завяршаецца (`exit()`, Ctrl+C). Перапыненне таймера
спыняе нават цыкл, які ні разу не звяртаецца да прашыўкі; збой
перазапускае плату.

Сам кампілятар gcc 2.95.3 (`cc1`) — таксама такая праграма, 1,4 МБ, на карце.
Каманда `gcc` выконвае прэпрацэсар TinyCC, запускае `cc1` на стэку 256 КБ у
PSRAM, асэмбліруе fkas (асэмблер Thumb-1 у прашыўцы, байт у байт як GNU as
на вывадзе gcc) і кампануе TinyCC. Яго код працуе прыкладна на 85% хуткасці
цяперашняга gcc з `-O2` (timedemo DOOM: 43 кадры ў секунду супраць 50); па дарозе
gcc 2.95 навучылі аб'явам C99, безыменным членам struct і union і
`#pragma pack`
([third_party/gcc-2.95.3/PATCHES.md](https://github.com/rh1tech/frank-dev/blob/main/third_party/gcc-2.95.3/PATCHES.md)).

`uf2` запісвае праграму як прашыўку: плэер (`src/player`), а пасля яго
праграму. Плэеры — прашыўкі па 650 КБ, сабраныя разам з frank-dev, з яго
асяроддзем выканання, але без менеджара, IDE і кампілятараў: плэер C з
кампаноўшчыкам TinyCC, які кампануе аб'ект пры кожным запуску, як `run`,
і плэер Lua з Lua 5.4, які запускае скрыпт і запакаваныя з ім модулі.
frank-dev захоўвае абодва ў сваёй флэш-памяці ў сціснутым выглядзе (`src/player/inflate.c`).

## Распрацоўка і тэставанне

USB-кансоль зборкі для распрацоўкі гаворыць на пратаколе frank-sdk: `~BOOT~`
перазагружае ў BOOTSEL (ім карыстаецца `flash.sh`), `~C name args~` выконвае
каманду: `screen` выводзіць тэкставы экран, `key` і `type` кіруюць клавіятурай,
`put` і `get` перадаюць файлы, `prog` паказвае запушчаную праграму для адладчыка
([кансоль распрацоўкі](dev/console)). `tools/ui.py` кіруе менеджарам і IDE
па сцэнарыі і здымае кадры HDMI.

`./build.sh HOST` збірае менеджар, IDE і Lua для камп'ютара (SDL2, каталог
замест карты) і запускае `tests/tests.c`: дакумент рэдактара, падсвятленне,
UTF-8, налады. `tests/fkas/compare.sh` звярае fkas з GNU as байт у байт.
`tools/check-attribution.sh` (хукі ў `.githooks`, `tools/install-hooks.sh`)
сочыць за паведамленнямі камітаў.

## Аўтары

Прашыўка
- **Міхаіл Мацвееў** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): frank-dev:
  менеджар, IDE, абалонка, API і асяроддзе выканання, відэа і ўвод, сетка, перанос
  gcc 2.95.3 на плату і яго змены (аб'явы C99, безыменныя члены, ABI),
  fkas, порты DOOM і Prince of Persia і прыклады. Роднасныя праекты:
  [frank-sdk](https://github.com/rh1tech/frank-sdk),
  [frank-diablo](https://github.com/rh1tech/frank-diablo),
  [frank-quake2](https://github.com/rh1tech/frank-quake2).

Кампілятары і мовы
- **Fabrice Bellard** і ўдзельнікі TinyCC: [TinyCC](https://bellard.org/tcc/) 0.9.27;
  **Erlend J. Sveen**: яго генератар кода Thumb-2; **DnCraptor**:
  [pico-mm](https://github.com/DnCraptor/pico-mm) (форк PicoMite), адкуль гэты
  TinyCC і ўладкаванне яго асяроддзя на RP2350
- **The Free Software Foundation** і ўдзельнікі GCC: [GCC](https://gcc.gnu.org) 2.95.3
- **Roberto Ierusalimschy, Waldemar Celes, Luiz Henrique de Figueiredo**
  (PUC-Rio): [Lua](https://www.lua.org) 5.4

PicoMite
- **Peter Mather**: загружальныя праграмы PicoMite V8: іх фармат файла і
  сэрвісы (`loader/pmimg.h`) і іх SDK (`tools/sdk`), MIT, у `third_party/picomite`
- **Geoff Graham** і **Peter Mather**: [PicoMite](https://github.com/UKTailwind/PicoMite)
  і MMBasic, па магчымасцях V8 якіх напісаны загрузчык і сэрвісы frank-dev,
  растравыя і гукавыя эфекты, патокі і NTP (кода MMBasic няма)

Бібліятэкі
- **Sean Barrett**: [stb_image](https://github.com/nothings/stb); **Rich
  Geldreich**: [picojpeg](https://github.com/richgel999/picojpeg); **David
  Reid**: [dr_mp3, dr_flac, dr_wav](https://github.com/mackron/dr_libs);
  **Jean-François Del Nero**: [HxCMod](https://github.com/jfdelnero/HxCModPlayer);
  **Dave Gamble**: [cJSON](https://github.com/DaveGamble/cJSON); **kokke**:
  [tiny-regex-c](https://github.com/kokke/tiny-regex-c); **Howard Hinnant**:
  алгарытм грамадзянскіх дат

Шрыфты
- **Dimitar Zhekov**: [Terminus](https://terminus-font.sourceforge.net)
- **Carrois Apostrophe і Mozilla**: Fira Mono
- гліфы IBM VGA ў тым выглядзе, у якім яны ёсць у кансолі [frank-linux](https://github.com/rh1tech/frank-linux)

Код плат
- [frank-sdk](https://github.com/rh1tech/frank-sdk): файлы плат, тактаванне,
  PSRAM, кансоль, аднаўленне, HDMI і яго гук, I2S, microSD, увод PS/2 і
  USB, гадзіннік; яго ўласныя падзякі — у яго README
- **Raspberry Pi Ltd**: [Pico SDK](https://github.com/raspberrypi/pico-sdk)
- frank-ecat (каманды кансолі), frank-dos (загрузка на карту),
  frank-test (UART ESP-01), frank-netcard (прашыўка сеткавага модуля)

Прыклады
- DOOM: **id Software**, **Simon Howard** і ўдзельнікі
  [Chocolate Doom](https://www.chocolate-doom.org), **ozkl**
  ([doomgeneric](https://github.com/ozkl/doomgeneric)); музыка OPL:
  **Mitsutaka Okazaki** ([emu8950](https://github.com/digital-sound-antiques/emu8950))
  і **Graham Sanderson** ([rp2040-doom](https://github.com/kilograham/rp2040-doom))
- Prince of Persia: **Jordan Mechner**; **David Nagy (NagyD)** і ўдзельнікі
  [SDLPoP](https://github.com/NagyD/SDLPoP); перанос на плату з
  [frank-prince](https://github.com/rh1tech/frank-prince); **Sean Barrett**:
  stb_image і stb_vorbis
- ZX Spectrum: **Marat Fayzullin** (ядро Z80), **Andre Weissflog**
  ([chips](https://github.com/floooh/chips)), FRANK OS (дыспетчар Thumb-2)

## Ліцэнзіі

`THIRD-PARTY.md` пералічвае ўсё, што ўбудавана ў прашыўку, з ліцэнзіямі;
`./release.sh` кладзе яго і тэксты ліцэнзій побач з вобразамі рэлізу.

- Уласны код frank-dev — **GPL-3.0-or-later** (`LICENSE`).
- `third_party/tcc`: TinyCC, **LGPL-2.1-or-later** (`third_party/tcc/COPYING`);
  што зменена: `third_party/tcc/PATCHES.md`.
- `third_party/gcc-2.95.3`: сам кампілятар gcc, **GPL-2.0-or-later**
  (`third_party/gcc-2.95.3/COPYING`), запускаецца як праграма з карты; што
  зменена: `third_party/gcc-2.95.3/PATCHES.md`. `tools/gcc295` (яго перанос) —
  таксама GPL-2.0-or-later.
- `third_party/lua`: Lua 5.4, **MIT**.
- `third_party/picomite`: загаловак загрузчыка і SDK PicoMite, **MIT** (`third_party/picomite/LICENSE`).
- `third_party/media`: stb_image, picojpeg, dr_mp3, dr_flac, dr_wav, HxCMod, **грамадскі набытак**
  (або MIT/MIT-0, дзе яны прапануюць абодва варыянты); `third_party/cjson`: **MIT**; `third_party/regex`: **грамадскі набытак**.
- `fonts/`: Terminus і Fira Mono, **SIL Open Font License 1.1** (`fonts/OFL-*.txt`).
- `frank-sdk` (падмодуль): MIT; яго старонні код захоўвае свае ліцэнзіі.
- Прыклады захоўваюць ліцэнзіі сваіх зыходнікаў: DOOM — GPL-2.0-or-later
  (`examples/doom/LICENSE`), Prince of Persia — GPL-3.0-or-later, часткі ZX
  Spectrum — як пералічана ў `examples/zxspectrum/README.md`.
- Даных гульняў (WAD-файлаў DOOM, файлаў Prince of Persia) няма.
