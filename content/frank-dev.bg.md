---
title: frank-dev
description: Работно място за програмиране на самата платка: файлов мениджър, IDE, компилатори за C, Lua и други езици и API <fk.h>.
source: 1c2bf2ecd5f7
---

Работна станция за програмиране за платките FRANK с RP2350. Стартира във файлов мениджър с два панела в духа на Volkov Commander, с IDE в стила на Turbo Pascal, два компилатора на C, които работят на самата платка (TinyCC и gcc 2.95.3 с оптимизация за Thumb), Lua 5.4, още езици от картата (BBC BASIC, MicroPython, JavaScript, Lisp, Turbo Pascal, Forth, Wren, Perl, Tcl, Berry, Scheme, Java, асемблер) и един API за цялата платка: текстовия екран и графичните режими, звука, клавишите, мишката и геймпадовете, часовника, мрежата и разширителния конектор. Изградена върху [frank-sdk](https://github.com/rh1tech/frank-sdk); разработена на FRANK PGA (RP2350B, 8 MB PSRAM).

Какво може, от картата:

- разглеждане, преглед, копиране, местене и изтриване на файлове; команден ред с малка обвивка
- редактиране на C и Lua в IDE и изпълнение с Ctrl+F9 (TinyCC компилира за част от секундата)
- още езици от картата, изброени в `/frankdev/lang/languages.ini` (нов се добавя без нов фърмуер): BBC BASIC, MicroPython, QuickJS (JavaScript), uLisp, Turbo Pascal (p2c и TinyCC; демонстрациите на Borland вървят), pForth, Wren, Perl 5, Tcl, Berry, Scheme, Java (miniJVM; javac на компютър) и асемблер Thumb, всеки с API на платката, собствен ред за въвеждане и грешките си в IDE ([docs/languages.md](languages))
- `gcc @doom.gcc`: компилирайте DOOM (89 файла) или Prince of Persia на платката с оптимизиращ компилатор и ги играйте
- изпълнение на програми, компилирани на компютър (`tools/fkcc`), с пълна скорост
- `uf2 game.c`, `uf2 game.lua`: превърнете всяка програма в самостоятелен фърмуер (скрипт на Lua – заедно с модулите му), който се стартира от файловия мениджър или се записва с picotool
- връзка с интернет през ESP-01 (Wi-Fi, DNS, TCP, TLS, UDP, HTTP)
- изпълнение на зареждаемите програми на PicoMite V8 (`.app`), както са: тези от версиите на PicoMite (MicroPython, емулатори, игри, zip, SQLite, curl, интернет радио) вървят от картата без промяна
- показване на изображения (PNG, JPEG, BMP, GIF) и музика (MP3, FLAC, WAV, MOD) във файловия мениджър или на заден план, докато работите
- в програмите: изображения, фонова музика и звукови ефекти с повторение и панорама, растерни ефекти (път, под Mode 7, rotozoom, трептене), нишки, JSON и регулярни изрази, сверяване на часовника от интернет

![Файловият мениджър](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/commander.png)
![IDE с изходния код на Tetris](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/ide.png)
![gcc 2.95.3 компилира програма на платката и я изпълнява](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/gcc.png)
![Tetris, компилиран и стартиран от IDE](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/tetris.png)
![Демонстрацията plasma, 320x240 в 256 цвята](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/plasma.png)
![DOOM](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/doom.png)
![Prince of Persia, компилиран на платката с gcc](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/prince.png)

## Документация

| | |
|---|---|
| [docs/usage.md](using-frank-dev) | файловият мениджър, обвивката, IDE, проектите, Lua, мрежата, програмите на PicoMite, настройките, клавишите |
| [docs/programming.md](writing-programs) | писане на програми: TinyCC и gcc на платката, програми, компилирани на компютър, библиотеката на C, ограниченията |
| [docs/api.md](fk-api) | целият `<fk.h>`, за C и за Lua |
| [docs/languages.md](languages) | езиците на картата: BBC BASIC, Python, JavaScript, Lisp, Pascal, Forth, Wren, Perl, Tcl, Berry, Scheme, Java, асемблер; добавяне на нов |
| [docs/console.md](dev-console) | конзолата за разработка и инструментите за стенда |
| [examples/README.md](examples) | игри (от Tetris до DOOM), демонстрации, скриптове на Lua, помощни програми |

## Платки

| Платка | Образ | Видео |
|---|---|---|
| FRANK M2 (разпределение Murmulator 2.0: FRANK, FRANK PGA, MegaFRANK, miniFRANK) | `m2_`, `m2-pio_`, `m2-vga_` | HDMI (HSTX или PIO), VGA |
| Murmulator 1.x с Pico 2 (M1P2) | `m1_`, `m1-vga_` | HDMI (PIO), VGA |
| FRANK Next рев. A | `na_` | HDMI |
| Waveshare RP2350-PiZero | `z0_` | HDMI (PIO) |
| FRANK Z0 | `fz_` | HDMI |
| FRANK Nano | `fn_` | HDMI |
| Olimex RP2350pc | `ol_` | HDMI |

Изводите идват от файловете на платките във frank-sdk. Допълненията на FRANK PGA (мрежовият модул ESP-01, разширителният конектор, касетъчният вход, изводите на RTC) важат за M2; на другите платки тези извиквания съобщават, че частта липсва (FRANK Next има собствен касетъчен вход). На Murmulator 1.x с 4 MB флаш памет frank-dev заема горните 2 MB, а стартираният фърмуер – останалото.

## Инсталиране

1. Запишете фърмуера: задръжте BOOTSEL, включете платката и копирайте образа за нея (`m2_frank-dev_A_BB.uf2` и останалите, от `./release.sh`) на появилото се устройство (или `picotool load -x`).
2. Поставете файловете за картата на microSD карта с FAT32: `tools/sdcard.sh` ги създава в `sdcard/` (езиците и примерите им, примерите на C и Lua, компилираните DOOM и Prince of Persia заедно с изходния код, `cc1.elf` на gcc), подредени като основната директория на картата: копирайте съдържанието там или го качете с `tools/card.sh` при свързана платка. (Във всяка версия същото е `frank-dev_A_BB_sdcard.zip`: разархивирайте го на картата.) Данните на игрите не са включени: DOOM иска WAD файл в `/idtech1`, Prince of Persia – файловете си в `/prince` ([examples/prince](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md)).
3. Стартирайте. Файловият мениджър се отваря на картата (`C:`; USB паметта в хост порта е `D:`); F1 показва клавишите, `HELP` – командите.

Има две версии: при тази за разработка USB портът е конзола (а клавиатурата е PS/2); при тази за разпространение (`-uart`) се включват USB клавиатури и мишки, а конзолата е по UART.

## Компилиране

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

`-pio` извежда изображението през PIO HDMI драйвера на frank-sdk (`hdmi_pio`), нужен за платките, до чиито HDMI изводи HSTX не достига (Murmulator 1.x, Waveshare RP2350-PiZero). Показва само 640x480: текста и режимите с 1, 2 и 4 бита в 16 цвята (шрифтът е без меките преходи), 320x240 в 256; без 800x600, без 640x480 при 8 бита и без 16-битовите режими. Звукът върви в data island на HDMI, както при HSTX.

`-vga` управлява VGA монитор през PIO VGA драйвера на frank-sdk (`vga_pio`, VGA изводите на платката: по два бита за червено, зелено и синьо, тоест 64 цвята). Показва 640x480: текста, 320x240 при 4, 8 и 16 бита и 640x480 при 1, 2, 4 и 8; без 800x600. Цветовете от палитрата и 16-битовите пиксели се свеждат до най-близкия от 64-те. Звук няма: VGA не го пренася.

Нужни са Pico SDK (`PICO_SDK_PATH`, по подразбиране `~/pico/pico-sdk`), инструментите Arm GNU и CMake с Ninja. `./flash.sh PGA` записва на платката, посочена в `~/.config/frank/bench.yaml`, през конзолата на фърмуера, без бутони.

## Как работи

Ядро 1 рисува екрана: текстовият режим изгражда 80x30 (640x480) или 100x37 (800x600) клетки със знаци 8x16, навсякъде UTF-8, с два шрифта; графичните режими идват от кадров буфер в SRAM или, за големите, в PSRAM, който ядро 1 копира пред лъча в кеш за редове. Ядро 0 изпълнява всичко останало: файловия мениджър, IDE, компилаторите и програмите.

Програмата е резултат от TinyCC (компилиран в паметта и изпълнен) или преместваем ELF обект (`.elf`), който се свързва при изпълнението; и в двата случая тя се свързва с фърмуера по име, през една таблица с експортирани функции, затова програмите продължават да работят след обновяване. Всяко изпълнение е затворена област: хийпът, отворените файлове, изводите, сокетите и екранът се връщат, когато то приключи (`exit()`, Ctrl+C). Прекъсване от таймер спира дори цикъл, който никога не извиква фърмуера; при срив платката се рестартира.

Самият компилатор на gcc 2.95.3 (`cc1`) също е такава програма, 1,4 MB, на картата. Командата `gcc` минава през препроцесора на TinyCC, изпълнява `cc1` със стек от 256 KB в PSRAM, асемблира с fkas (асемблер Thumb-1 във фърмуера, който върху изхода на gcc съвпада байт по байт с GNU as) и свързва с TinyCC. Кодът му работи с около 85% от скоростта на днешния gcc при `-O2` (timedemo на DOOM: 43 кадъра в секунда срещу 50); покрай това gcc 2.95 беше научен на декларациите от C99, безименните членове на struct и union и `#pragma pack` ([third_party/gcc-2.95.3/PATCHES.md](https://github.com/rh1tech/frank-dev/blob/main/third_party/gcc-2.95.3/PATCHES.md)).

`uf2` записва програма като фърмуер: плейър (`src/player`), а след него програмата. Плейърите са фърмуери от по 650 KB, компилирани заедно с frank-dev, със средата му за изпълнение, но без файлов мениджър, IDE и компилатори: този за C е с линкера на TinyCC, който свързва обекта при всяко стартиране, както го прави `run`, а този за Lua е с Lua 5.4, която изпълнява скрипта и включените към него модули. frank-dev пази и двата във флаш паметта си, компресирани (`src/player/inflate.c`).

## Разработка и проверка

USB конзолата на версията за разработка говори протокола на frank-sdk: `~BOOT~` рестартира в BOOTSEL (използва го `flash.sh`), `~C name args~` изпълнява команда: `screen` извежда текстовия екран, `key` и `type` управляват клавиатурата, `put` и `get` прехвърлят файлове, `prog` показва работещата програма на дебъгер ([docs/console.md](dev-console)). `tools/ui.py` управлява файловия мениджър и IDE по сценарий и заснема HDMI кадри.

`./build.sh HOST` компилира файловия мениджър, IDE и Lua за настолен компютър (SDL2, директория вместо картата) и изпълнява `tests/tests.c`: документа на редактора, оцветяването, UTF-8, настройките. `tests/fkas/compare.sh` сравнява fkas с GNU as байт по байт. `tools/check-attribution.sh` (hooks в `.githooks`, `tools/install-hooks.sh`) следи съобщенията на комитите да са чисти.

## Благодарности

Фърмуерът
- **Mikhail Matveev** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): frank-dev: файловият мениджър, IDE, обвивката, API и средата за изпълнение, видеото и входът, мрежата, портът на gcc 2.95.3 за платката и промените в него (декларациите от C99, безименните членове, ABI), fkas, портовете на DOOM и Prince of Persia и примерите. Сродни проекти: [frank-sdk](https://github.com/rh1tech/frank-sdk), [frank-diablo](https://github.com/rh1tech/frank-diablo), [frank-quake2](https://github.com/rh1tech/frank-quake2).

Компилатори и езици
- **Fabrice Bellard** и сътрудниците на TinyCC: [TinyCC](https://bellard.org/tcc/) 0.9.27; **Erlend J. Sveen**: генераторът му на код за Thumb-2; **DnCraptor**: [pico-mm](https://github.com/DnCraptor/pico-mm) (разклонение на PicoMite), откъдето идват този TinyCC и устройството на средата му за RP2350
- **The Free Software Foundation** и сътрудниците на GCC: [GCC](https://gcc.gnu.org) 2.95.3
- **Roberto Ierusalimschy, Waldemar Celes, Luiz Henrique de Figueiredo** (PUC-Rio): [Lua](https://www.lua.org) 5.4

PicoMite
- **Peter Mather**: зареждаемите програми на PicoMite V8: файловият им формат и услугите (`loader/pmimg.h`) и техният SDK (`tools/sdk`), MIT, в `third_party/picomite`
- **Geoff Graham** и **Peter Mather**: [PicoMite](https://github.com/UKTailwind/PicoMite) и MMBasic; по възможностите на V8 са направени зареждането и услугите, растерните ефекти, звуковите ефекти, нишките и NTP във frank-dev (код от MMBasic не е използван)

Библиотеки
- **Sean Barrett**: [stb_image](https://github.com/nothings/stb); **Rich Geldreich**: [picojpeg](https://github.com/richgel999/picojpeg); **David Reid**: [dr_mp3, dr_flac, dr_wav](https://github.com/mackron/dr_libs); **Jean-François Del Nero**: [HxCMod](https://github.com/jfdelnero/HxCModPlayer); **Dave Gamble**: [cJSON](https://github.com/DaveGamble/cJSON); **kokke**: [tiny-regex-c](https://github.com/kokke/tiny-regex-c); **Howard Hinnant**: алгоритъмът за граждански дати

Шрифтове
- **Dimitar Zhekov**: [Terminus](https://terminus-font.sourceforge.net)
- **Carrois Apostrophe и Mozilla**: Fira Mono
- знаците на IBM VGA, каквито са в конзолата на [frank-linux](https://github.com/rh1tech/frank-linux)

Код за платките
- [frank-sdk](https://github.com/rh1tech/frank-sdk): файловете на платките, тактовите честоти, PSRAM, конзолата, възстановяването, HDMI със звука, I2S, microSD, входът от PS/2 и USB, RTC; благодарностите му са в неговия README
- **Raspberry Pi Ltd**: [Pico SDK](https://github.com/raspberrypi/pico-sdk)
- frank-ecat (командите на конзолата), frank-dos (качването на картата), frank-test (UART на ESP-01), frank-netcard (фърмуерът на мрежовия модул)

Примерите
- DOOM: **id Software**, **Simon Howard** и сътрудниците на [Chocolate Doom](https://www.chocolate-doom.org), **ozkl** ([doomgeneric](https://github.com/ozkl/doomgeneric)); OPL музиката: **Mitsutaka Okazaki** ([emu8950](https://github.com/digital-sound-antiques/emu8950)) и **Graham Sanderson** ([rp2040-doom](https://github.com/kilograham/rp2040-doom))
- Prince of Persia: **Jordan Mechner**; **David Nagy (NagyD)** и сътрудниците на [SDLPoP](https://github.com/NagyD/SDLPoP); портът за платката от frank-prince ([frank-prince](https://github.com/rh1tech/frank-prince)); **Sean Barrett**: stb_image и stb_vorbis
- ZX Spectrum: [z80-core](https://github.com/rh1tech/z80-core) (Z80), **Andre Weissflog** ([chips](https://github.com/floooh/chips)), FRANK OS

## Лицензи

`THIRD-PARTY.md` изброява какво е вградено във фърмуера и с какъв лиценз; `./release.sh` го поставя заедно с текстовете на лицензите до образите на версията.

- Собственият код на frank-dev е под **GPL-3.0-or-later** (`LICENSE`).
- `third_party/tcc`: TinyCC, **LGPL-2.1-or-later** (`third_party/tcc/COPYING`); какво е променено: `third_party/tcc/PATCHES.md`.
- `third_party/gcc-2.95.3`: самият компилатор на gcc, **GPL-2.0-or-later** (`third_party/gcc-2.95.3/COPYING`), изпълнява се като програма от картата; какво е променено: `third_party/gcc-2.95.3/PATCHES.md`. `tools/gcc295` (портът му) също е под GPL-2.0-or-later.
- `third_party/lua`: Lua 5.4, **MIT**.
- `third_party/picomite`: заглавният файл за зареждане и SDK на PicoMite, **MIT** (`third_party/picomite/LICENSE`).
- `third_party/media`: stb_image, picojpeg, dr_mp3, dr_flac, dr_wav, HxCMod, **обществено достояние** (или MIT/MIT-0, където предлагат и двете); `third_party/cjson`: **MIT**; `third_party/regex`: **обществено достояние**.
- `fonts/`: Terminus и Fira Mono, **SIL Open Font License 1.1** (`fonts/OFL-*.txt`).
- `frank-sdk` (подмодулът): MIT; кодът от трети страни в него запазва собствените си лицензи.
- Примерите запазват лицензите на източниците си: DOOM GPL-2.0-or-later (`examples/doom/LICENSE`), Prince of Persia GPL-3.0-or-later, частите на ZX Spectrum – според `examples/zxspectrum/README.md`.
- Данните на игрите (WAD файловете на DOOM, файловете на Prince of Persia) не са включени.
