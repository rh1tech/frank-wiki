---
title: frank-dev
description: Рабочее место программиста прямо на плате: файловый менеджер, IDE, компиляторы C, Lua и другие языки, и API <fk.h>.
source: 6d084e6abfe8
---

Рабочее место программиста для плат FRANK на RP2350. Оно запускается в
двухпанельный файловый менеджер в духе Volkov Commander, с IDE в стиле Turbo
Pascal, двумя компиляторами C, которые работают прямо на плате (TinyCC и
gcc 2.95.3 с оптимизацией под Thumb), Lua 5.4, другими языками с карты (BBC
BASIC, MicroPython, JavaScript, Lisp, Turbo Pascal, Forth, Wren, Perl, Tcl,
Berry, Scheme, Java, ассемблер) и единым API ко всей плате: текстовому
экрану и графическим режимам, звуку, клавишам, мыши и геймпадам, часам, сети
и разъёму расширения. Построено на [frank-sdk](https://github.com/rh1tech/frank-sdk);
разрабатывается на FRANK PGA (RP2350B, 8 МБ PSRAM).

Что оно умеет, с карты:

- просматривать, копировать, перемещать и удалять файлы; командная строка с небольшой оболочкой
- редактировать C и Lua в IDE и запускать их по Ctrl+F9 (TinyCC компилирует
  за доли секунды)
- другие языки с карты, перечисленные в `/frankdev/lang/languages.ini` (новый
  добавляется без новой прошивки): BBC BASIC, MicroPython, QuickJS (JavaScript),
  uLisp, Turbo Pascal (p2c и TinyCC; демо Borland работают), pForth, Wren,
  Perl 5, Tcl, Berry, Scheme, Java (miniJVM; javac на ПК) и ассемблер Thumb,
  каждый с API платы, своим приглашением и своими ошибками в IDE
  ([языки](dev/languages))
- `gcc @doom.gcc`: собрать DOOM (89 файлов) или Prince of Persia прямо на плате
  оптимизирующим компилятором и играть в них
- запускать программы, собранные на ПК (`tools/fkcc`), на полной скорости
- `uf2 game.c`, `uf2 game.lua`: сделать из любой программы отдельную прошивку
  (скрипт Lua вместе с его модулями), которая запускается из менеджера или
  записывается picotool
- выходить в интернет через ESP-01 (Wi-Fi, DNS, TCP, TLS, UDP, HTTP)
- запускать загружаемые программы PicoMite V8 (`.app`) как есть: программы из
  релизов PicoMite (MicroPython, эмуляторы, игры, zip, SQLite, curl,
  интернет-радио) работают с карты без изменений
- показывать картинки (PNG, JPEG, BMP, GIF) и играть музыку (MP3, FLAC, WAV, MOD)
  в менеджере или в фоне, пока вы работаете
- в программах: картинки, фоновая музыка и звуковые эффекты с повтором и
  панорамой, растровые эффекты (дорога, пол Mode 7, rotozoom, рябь), потоки,
  JSON и регулярные выражения, время из интернета

![Менеджер](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/commander.png)
![IDE с исходником Tetris](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/ide.png)
![gcc 2.95.3 собирает программу на плате и запускает её](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/gcc.png)
![Tetris, скомпилированный и запущенный из IDE](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/tetris.png)
![Демо plasma, 320x240 в 256 цветах](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/plasma.png)
![DOOM](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/doom.png)
![Prince of Persia, собранный на плате gcc](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/prince.png)

## Документация

| | |
|---|---|
| [Работа с frank-dev](dev/usage) | менеджер, оболочка, IDE, проекты, Lua, сеть, программы PicoMite, настройки, клавиши |
| [Как писать программы](dev/programming) | TinyCC и gcc на плате, программы, собранные на ПК, библиотека C, ограничения |
| [API: <fk.h>](dev/api) | `<fk.h>` целиком, для C и для Lua |
| [Языки](dev/languages) | языки на карте: BBC BASIC, Python, JavaScript, Lisp, Pascal, Forth, Wren, Perl, Tcl, Berry, Scheme, Java, ассемблер; как добавить свой |
| [Консоль разработки](dev/console) | консоль разработки и инструменты стенда |
| [Примеры](dev/examples) | игры (от Tetris до DOOM), демо, скрипты Lua, утилиты |

## Платы

| Плата | Образ | Видео |
|---|---|---|
| FRANK M2 (раскладка Murmulator 2.0: FRANK, FRANK PGA, MegaFRANK, miniFRANK) | `m2_`, `m2-pio_`, `m2-vga_` | HDMI (HSTX или PIO), VGA |
| Murmulator 1.x с Pico 2 (M1P2) | `m1_`, `m1-vga_` | HDMI (PIO), VGA |
| FRANK Next ревизии A | `na_` | HDMI |
| Waveshare RP2350-PiZero | `z0_` | HDMI (PIO) |
| FRANK Z0 | `fz_` | HDMI |
| FRANK Nano | `fn_` | HDMI |
| Olimex RP2350pc | `ol_` | HDMI |

Выводы берутся из файлов плат frank-sdk. Дополнения FRANK PGA (сетевой модуль
ESP-01, разъём расширения, магнитофонный вход, выводы его часов) относятся к
M2; на других платах эти вызовы сообщают, что детали нет (у FRANK Next свой
магнитофонный вход). На флеш-памяти 4 МБ у Murmulator 1.x frank-dev занимает
верхние 2 МБ, а запущенная прошивка — остальное.

## Установка

1. Прошейте плату: удерживая BOOTSEL, подключите её и скопируйте образ для неё
   (`m2_frank-dev_A_BB.uf2` и остальные, из `./release.sh`) на появившийся
   диск (или `picotool load -x`).
2. Положите файлы карты на карту microSD в FAT32: `tools/sdcard.sh` собирает
   их в `sdcard/` (языки и их примеры, примеры на C и Lua, собранные DOOM и
   Prince of Persia с исходниками, `cc1.elf` для gcc) в виде корня карты:
   скопируйте его содержимое туда или загрузите `tools/card.sh` при подключённой
   плате. (В релизе то же самое лежит в `frank-dev_A_BB_sdcard.zip`: распакуйте
   его на карту.) Данных игр там нет: DOOM нужен WAD в `/idtech1`, Prince of
   Persia — его файлы в `/prince` ([examples/prince](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md)).
3. Загрузитесь. Менеджер открывается на карте (`C:`; USB-флешка в порту хоста —
   `D:`); F1 показывает клавиши, `HELP` — команды.

Две сборки: в сборке для разработки порт USB служит консолью (и клавиатура
PS/2); релизная сборка (`-uart`) принимает USB-клавиатуры и мыши, а консоль
у неё на UART.

## Сборка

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

`-pio` выводит изображение через драйвер PIO HDMI из frank-sdk (`hdmi_pio`),
который нужен платам, чьи выводы HDMI недоступны HSTX (Murmulator 1.x,
Waveshare RP2350-PiZero). Он показывает только 640x480: текст и режимы 1, 2
и 4 бита в 16 цветах (шрифт без мягкого сглаживания), 320x240 в 256; но не
800x600, 640x480 при 8 битах и не 16-битные режимы. Звук идёт в островах
данных HDMI, как и с HSTX.

`-vga` работает с монитором VGA через драйвер PIO VGA из frank-sdk (`vga_pio`,
выводы VGA платы: по два бита на красный, зелёный и синий, то есть 64 цвета).
Он показывает 640x480: текст, 320x240 при 4, 8 и 16 битах и 640x480 при 1, 2,
4 и 8; но не 800x600. Цвета палитры выводятся ближайшими из 64, и 16-битные
пиксели тоже. Звука нет: VGA его не передаёт.

Нужны Pico SDK (`PICO_SDK_PATH`, по умолчанию `~/pico/pico-sdk`), набор
инструментов Arm GNU и CMake с Ninja. `./flash.sh PGA` прошивает плату, указанную
в `~/.config/frank/bench.yaml`, через консоль прошивки, без кнопки.

## Как это устроено

Ядро 1 рисует экран: текстовый режим выводит 80x30 (640x480) или 100x37
(800x600) знакомест по 8x16 точек, везде UTF-8, двумя шрифтами; графические
режимы берутся из кадрового буфера в SRAM или, для больших, в PSRAM, который
ядро 1 копирует с опережением луча в строчный кэш. Ядро 0 выполняет всё
остальное: менеджер, IDE, компиляторы и программы.

Программа — это результат TinyCC (скомпилированный в памяти и запущенный) или
перемещаемый объект ELF (`.elf`), который компонуется при запуске; в обоих
случаях она связывается с прошивкой по именам, через одну таблицу экспорта,
поэтому программы продолжают работать после обновлений прошивки. Запуск — это
область видимости: её куча, открытые файлы, выводы и сокеты, экран
возвращаются, когда она завершается (`exit()`, Ctrl+C). Прерывание таймера
останавливает даже цикл, который ни разу не обращается к прошивке; сбой
перезапускает плату.

Сам компилятор gcc 2.95.3 (`cc1`) — тоже такая программа, 1,4 МБ, на карте.
Команда `gcc` выполняет препроцессор TinyCC, запускает `cc1` на стеке 256 КБ в
PSRAM, ассемблирует fkas (ассемблер Thumb-1 в прошивке, байт в байт как GNU as
на выводе gcc) и компонует TinyCC. Его код работает примерно на 85% скорости
нынешнего gcc с `-O2` (timedemo DOOM: 43 кадра в секунду против 50); по пути
gcc 2.95 научили объявлениям C99, безымянным членам struct и union и
`#pragma pack`
([third_party/gcc-2.95.3/PATCHES.md](https://github.com/rh1tech/frank-dev/blob/main/third_party/gcc-2.95.3/PATCHES.md)).

`uf2` записывает программу как прошивку: плеер (`src/player`), а после него
программу. Плееры — прошивки по 650 КБ, собранные вместе с frank-dev, с его
средой выполнения, но без менеджера, IDE и компиляторов: плеер C с
компоновщиком TinyCC, который компонует объект при каждом запуске, как `run`,
и плеер Lua с Lua 5.4, который запускает скрипт и упакованные с ним модули.
frank-dev хранит оба в своей флеш-памяти в сжатом виде (`src/player/inflate.c`).

## Разработка и тестирование

USB-консоль сборки для разработки говорит на протоколе frank-sdk: `~BOOT~`
перезагружает в BOOTSEL (им пользуется `flash.sh`), `~C name args~` выполняет
команду: `screen` выводит текстовый экран, `key` и `type` управляют клавиатурой,
`put` и `get` передают файлы, `prog` показывает запущенную программу для отладчика
([консоль разработки](dev/console)). `tools/ui.py` управляет менеджером и IDE
по сценарию и снимает кадры HDMI.

`./build.sh HOST` собирает менеджер, IDE и Lua для компьютера (SDL2, каталог
вместо карты) и запускает `tests/tests.c`: документ редактора, подсветку,
UTF-8, настройки. `tests/fkas/compare.sh` сверяет fkas с GNU as байт в байт.
`tools/check-attribution.sh` (хуки в `.githooks`, `tools/install-hooks.sh`)
следит за сообщениями коммитов.

## Авторы

Прошивка
- **Михаил Матвеев** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): frank-dev:
  менеджер, IDE, оболочка, API и среда выполнения, видео и ввод, сеть, перенос
  gcc 2.95.3 на плату и его изменения (объявления C99, безымянные члены, ABI),
  fkas, порты DOOM и Prince of Persia и примеры. Родственные проекты:
  [frank-sdk](https://github.com/rh1tech/frank-sdk),
  [frank-diablo](https://github.com/rh1tech/frank-diablo),
  [frank-quake2](https://github.com/rh1tech/frank-quake2).

Компиляторы и языки
- **Fabrice Bellard** и участники TinyCC: [TinyCC](https://bellard.org/tcc/) 0.9.27;
  **Erlend J. Sveen**: его генератор кода Thumb-2; **DnCraptor**:
  [pico-mm](https://github.com/DnCraptor/pico-mm) (форк PicoMite), откуда этот
  TinyCC и устройство его среды на RP2350
- **The Free Software Foundation** и участники GCC: [GCC](https://gcc.gnu.org) 2.95.3
- **Roberto Ierusalimschy, Waldemar Celes, Luiz Henrique de Figueiredo**
  (PUC-Rio): [Lua](https://www.lua.org) 5.4

PicoMite
- **Peter Mather**: загружаемые программы PicoMite V8: их формат файла и
  сервисы (`loader/pmimg.h`) и их SDK (`tools/sdk`), MIT, в `third_party/picomite`
- **Geoff Graham** и **Peter Mather**: [PicoMite](https://github.com/UKTailwind/PicoMite)
  и MMBasic, по возможностям V8 которых написаны загрузчик и сервисы frank-dev,
  растровые и звуковые эффекты, потоки и NTP (кода MMBasic нет)

Библиотеки
- **Sean Barrett**: [stb_image](https://github.com/nothings/stb); **Rich
  Geldreich**: [picojpeg](https://github.com/richgel999/picojpeg); **David
  Reid**: [dr_mp3, dr_flac, dr_wav](https://github.com/mackron/dr_libs);
  **Jean-François Del Nero**: [HxCMod](https://github.com/jfdelnero/HxCModPlayer);
  **Dave Gamble**: [cJSON](https://github.com/DaveGamble/cJSON); **kokke**:
  [tiny-regex-c](https://github.com/kokke/tiny-regex-c); **Howard Hinnant**:
  алгоритм гражданских дат

Шрифты
- **Dimitar Zhekov**: [Terminus](https://terminus-font.sourceforge.net)
- **Carrois Apostrophe и Mozilla**: Fira Mono
- глифы IBM VGA в том виде, в каком они есть в консоли [frank-linux](https://github.com/rh1tech/frank-linux)

Код плат
- [frank-sdk](https://github.com/rh1tech/frank-sdk): файлы плат, тактирование,
  PSRAM, консоль, восстановление, HDMI и его звук, I2S, microSD, ввод PS/2 и
  USB, часы; его собственные благодарности — в его README
- **Raspberry Pi Ltd**: [Pico SDK](https://github.com/raspberrypi/pico-sdk)
- frank-ecat (команды консоли), frank-dos (загрузка на карту),
  frank-test (UART ESP-01), frank-netcard (прошивка сетевого модуля)

Примеры
- DOOM: **id Software**, **Simon Howard** и участники
  [Chocolate Doom](https://www.chocolate-doom.org), **ozkl**
  ([doomgeneric](https://github.com/ozkl/doomgeneric)); музыка OPL:
  **Mitsutaka Okazaki** ([emu8950](https://github.com/digital-sound-antiques/emu8950))
  и **Graham Sanderson** ([rp2040-doom](https://github.com/kilograham/rp2040-doom))
- Prince of Persia: **Jordan Mechner**; **David Nagy (NagyD)** и участники
  [SDLPoP](https://github.com/NagyD/SDLPoP); перенос на плату из
  [frank-prince](https://github.com/rh1tech/frank-prince); **Sean Barrett**:
  stb_image и stb_vorbis
- ZX Spectrum: **Marat Fayzullin** (ядро Z80), **Andre Weissflog**
  ([chips](https://github.com/floooh/chips)), FRANK OS (диспетчер Thumb-2)

## Лицензии

`THIRD-PARTY.md` перечисляет всё, что встроено в прошивку, с лицензиями;
`./release.sh` кладёт его и тексты лицензий рядом с образами релиза.

- Собственный код frank-dev — **GPL-3.0-or-later** (`LICENSE`).
- `third_party/tcc`: TinyCC, **LGPL-2.1-or-later** (`third_party/tcc/COPYING`);
  что изменено: `third_party/tcc/PATCHES.md`.
- `third_party/gcc-2.95.3`: сам компилятор gcc, **GPL-2.0-or-later**
  (`third_party/gcc-2.95.3/COPYING`), запускается как программа с карты; что
  изменено: `third_party/gcc-2.95.3/PATCHES.md`. `tools/gcc295` (его перенос) —
  тоже GPL-2.0-or-later.
- `third_party/lua`: Lua 5.4, **MIT**.
- `third_party/picomite`: заголовок загрузчика и SDK PicoMite, **MIT** (`third_party/picomite/LICENSE`).
- `third_party/media`: stb_image, picojpeg, dr_mp3, dr_flac, dr_wav, HxCMod, **общественное достояние**
  (или MIT/MIT-0, где они предлагают оба варианта); `third_party/cjson`: **MIT**; `third_party/regex`: **общественное достояние**.
- `fonts/`: Terminus и Fira Mono, **SIL Open Font License 1.1** (`fonts/OFL-*.txt`).
- `frank-sdk` (подмодуль): MIT; его сторонний код сохраняет свои лицензии.
- Примеры сохраняют лицензии своих исходников: DOOM — GPL-2.0-or-later
  (`examples/doom/LICENSE`), Prince of Persia — GPL-3.0-or-later, части ZX
  Spectrum — как перечислено в `examples/zxspectrum/README.md`.
- Данных игр (WAD-файлов DOOM, файлов Prince of Persia) нет.
