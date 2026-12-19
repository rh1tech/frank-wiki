---
title: frank-dev
description: Робоче місце програміста просто на платі: файловий менеджер, IDE, компілятори C, Lua та інші мови, і API <fk.h>.
source: 6d084e6abfe8
---

Робоче місце програміста для плат FRANK на RP2350. Воно запускається у
двопанельний файловий менеджер у дусі Volkov Commander, з IDE у стилі Turbo
Pascal, двома компіляторами C, що працюють просто на платі (TinyCC і
gcc 2.95.3 з оптимізацією під Thumb), Lua 5.4, іншими мовами з картки (BBC
BASIC, MicroPython, JavaScript, Lisp, Turbo Pascal, Forth, Wren, Perl, Tcl,
Berry, Scheme, Java, асемблер) і єдиним API до всієї плати: текстового
екрана й графічних режимів, звуку, клавіш, миші та геймпадів, годинника,
мережі й роз'єму розширення. Побудовано на [frank-sdk](https://github.com/rh1tech/frank-sdk);
розробляється на FRANK PGA (RP2350B, 8 МБ PSRAM).

Що воно вміє, з картки:

- переглядати, копіювати, переміщувати й видаляти файли; командний рядок з невеликою оболонкою
- редагувати C і Lua в IDE та запускати їх через Ctrl+F9 (TinyCC компілює
  за частки секунди)
- інші мови з картки, перелічені в `/frankdev/lang/languages.ini` (нова
  додається без нової прошивки): BBC BASIC, MicroPython, QuickJS (JavaScript),
  uLisp, Turbo Pascal (p2c і TinyCC; демо Borland працюють), pForth, Wren,
  Perl 5, Tcl, Berry, Scheme, Java (miniJVM; javac на ПК) і асемблер Thumb,
  кожна з API плати, своїм запрошенням і своїми помилками в IDE
  ([мови](dev/languages))
- `gcc @doom.gcc`: зібрати DOOM (89 файлів) або Prince of Persia просто на платі
  оптимізувальним компілятором і грати в них
- запускати програми, зібрані на ПК (`tools/fkcc`), на повній швидкості
- `uf2 game.c`, `uf2 game.lua`: зробити з будь-якої програми окрему прошивку
  (скрипт Lua разом з його модулями), яка запускається з менеджера або
  записується picotool
- виходити в інтернет через ESP-01 (Wi-Fi, DNS, TCP, TLS, UDP, HTTP)
- запускати завантажувані програми PicoMite V8 (`.app`) як є: програми з
  релізів PicoMite (MicroPython, емулятори, ігри, zip, SQLite, curl,
  інтернет-радіо) працюють з картки без змін
- показувати зображення (PNG, JPEG, BMP, GIF) і грати музику (MP3, FLAC, WAV, MOD)
  у менеджері або у фоні, поки ви працюєте
- у програмах: зображення, фонова музика та звукові ефекти з повтором і
  панорамою, растрові ефекти (дорога, підлога Mode 7, rotozoom, брижі), потоки,
  JSON і регулярні вирази, час з інтернету

![Менеджер](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/commander.png)
![IDE з сирцем Tetris](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/ide.png)
![gcc 2.95.3 збирає програму на платі й запускає її](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/gcc.png)
![Tetris, скомпільований і запущений з IDE](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/tetris.png)
![Демо plasma, 320x240 у 256 кольорах](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/plasma.png)
![DOOM](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/doom.png)
![Prince of Persia, зібраний на платі gcc](https://raw.githubusercontent.com/rh1tech/frank-dev/main/screenshots/prince.png)

## Документація

| | |
|---|---|
| [Робота з frank-dev](dev/usage) | менеджер, оболонка, IDE, проєкти, Lua, мережа, програми PicoMite, налаштування, клавіші |
| [Як писати програми](dev/programming) | TinyCC і gcc на платі, програми, зібрані на ПК, бібліотека C, обмеження |
| [API: <fk.h>](dev/api) | `<fk.h>` повністю, для C і для Lua |
| [Мови](dev/languages) | мови на картці: BBC BASIC, Python, JavaScript, Lisp, Pascal, Forth, Wren, Perl, Tcl, Berry, Scheme, Java, асемблер; як додати свою |
| [Консоль розробки](dev/console) | консоль розробки та інструменти стенда |
| [Приклади](dev/examples) | ігри (від Tetris до DOOM), демо, скрипти Lua, утиліти |

## Плати

| Плата | Образ | Відео |
|---|---|---|
| FRANK M2 (розкладка Murmulator 2.0: FRANK, FRANK PGA, MegaFRANK, miniFRANK) | `m2_`, `m2-pio_`, `m2-vga_` | HDMI (HSTX або PIO), VGA |
| Murmulator 1.x з Pico 2 (M1P2) | `m1_`, `m1-vga_` | HDMI (PIO), VGA |
| FRANK Next ревізії A | `na_` | HDMI |
| Waveshare RP2350-PiZero | `z0_` | HDMI (PIO) |
| FRANK Z0 | `fz_` | HDMI |
| FRANK Nano | `fn_` | HDMI |
| Olimex RP2350pc | `ol_` | HDMI |

Виводи беруться з файлів плат frank-sdk. Доповнення FRANK PGA (мережевий модуль
ESP-01, роз'єм розширення, магнітофонний вхід, виводи його годинника) належать до
M2; на інших платах ці виклики повідомляють, що деталі немає (у FRANK Next свій
магнітофонний вхід). На флеш-пам'яті 4 МБ у Murmulator 1.x frank-dev займає
верхні 2 МБ, а запущена прошивка — решту.

## Встановлення

1. Прошийте плату: утримуючи BOOTSEL, під'єднайте її та скопіюйте образ для неї
   (`m2_frank-dev_A_BB.uf2` та інші, з `./release.sh`) на диск, що з'явився
   (або `picotool load -x`).
2. Покладіть файли картки на картку microSD у FAT32: `tools/sdcard.sh` збирає
   їх у `sdcard/` (мови та їхні приклади, приклади на C і Lua, зібрані DOOM і
   Prince of Persia з сирцями, `cc1.elf` для gcc) у вигляді кореня картки:
   скопіюйте його вміст туди або завантажте `tools/card.sh` при під'єднаній
   платі. (У релізі те саме лежить у `frank-dev_A_BB_sdcard.zip`: розпакуйте
   його на картку.) Даних ігор там немає: DOOM потрібен WAD у `/idtech1`, Prince of
   Persia — його файли в `/prince` ([examples/prince](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md)).
3. Завантажтеся. Менеджер відкривається на картці (`C:`; USB-флешка в порту хоста —
   `D:`); F1 показує клавіші, `HELP` — команди.

Дві збірки: у збірці для розробки порт USB служить консоллю (і клавіатура
PS/2); релізна збірка (`-uart`) приймає USB-клавіатури та миші, а консоль
у неї на UART.

## Збирання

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

`-pio` виводить зображення через драйвер PIO HDMI з frank-sdk (`hdmi_pio`),
потрібний платам, чиї виводи HDMI недоступні HSTX (Murmulator 1.x,
Waveshare RP2350-PiZero). Він показує лише 640x480: текст і режими 1, 2
та 4 біти в 16 кольорах (шрифт без м'якого згладжування), 320x240 у 256; але не
800x600, 640x480 при 8 бітах і не 16-бітні режими. Звук іде в островах
даних HDMI, як і з HSTX.

`-vga` працює з монітором VGA через драйвер PIO VGA з frank-sdk (`vga_pio`,
виводи VGA плати: по два біти на червоний, зелений і синій, тобто 64 кольори).
Він показує 640x480: текст, 320x240 при 4, 8 і 16 бітах і 640x480 при 1, 2,
4 і 8; але не 800x600. Кольори палітри виводяться найближчими з 64, і 16-бітні
пікселі теж. Звуку немає: VGA його не передає.

Потрібні Pico SDK (`PICO_SDK_PATH`, типово `~/pico/pico-sdk`), набір
інструментів Arm GNU і CMake з Ninja. `./flash.sh PGA` прошиває плату, вказану
в `~/.config/frank/bench.yaml`, через консоль прошивки, без кнопки.

## Як це влаштовано

Ядро 1 малює екран: текстовий режим виводить 80x30 (640x480) або 100x37
(800x600) знакомісць по 8x16 точок, скрізь UTF-8, двома шрифтами; графічні
режими беруться з кадрового буфера в SRAM або, для великих, у PSRAM, який
ядро 1 копіює з випередженням променя в рядковий кеш. Ядро 0 виконує все
інше: менеджер, IDE, компілятори й програми.

Програма — це результат TinyCC (скомпільований у пам'яті й запущений) або
переміщуваний об'єкт ELF (`.elf`), що компонується під час запуску; в обох
випадках вона зв'язується з прошивкою за іменами, через одну таблицю експорту,
тому програми продовжують працювати після оновлень прошивки. Запуск — це
область видимості: її купа, відкриті файли, виводи й сокети, екран
повертаються, коли вона завершується (`exit()`, Ctrl+C). Переривання таймера
зупиняє навіть цикл, який жодного разу не звертається до прошивки; збій
перезапускає плату.

Сам компілятор gcc 2.95.3 (`cc1`) — теж така програма, 1,4 МБ, на картці.
Команда `gcc` виконує препроцесор TinyCC, запускає `cc1` на стеку 256 КБ у
PSRAM, асемблює fkas (асемблер Thumb-1 у прошивці, байт у байт як GNU as
на виводі gcc) і компонує TinyCC. Його код працює приблизно на 85% швидкості
нинішнього gcc з `-O2` (timedemo DOOM: 43 кадри на секунду проти 50); дорогою
gcc 2.95 навчили оголошень C99, безіменних членів struct і union та
`#pragma pack`
([third_party/gcc-2.95.3/PATCHES.md](https://github.com/rh1tech/frank-dev/blob/main/third_party/gcc-2.95.3/PATCHES.md)).

`uf2` записує програму як прошивку: плеєр (`src/player`), а після нього
програму. Плеєри — прошивки по 650 КБ, зібрані разом з frank-dev, з його
середовищем виконання, але без менеджера, IDE і компіляторів: плеєр C з
компонувальником TinyCC, який компонує об'єкт при кожному запуску, як `run`,
і плеєр Lua з Lua 5.4, який запускає скрипт і запаковані з ним модулі.
frank-dev зберігає обидва у своїй флеш-пам'яті в стиснутому вигляді (`src/player/inflate.c`).

## Розробка й тестування

USB-консоль збірки для розробки говорить протоколом frank-sdk: `~BOOT~`
перезавантажує в BOOTSEL (ним користується `flash.sh`), `~C name args~` виконує
команду: `screen` виводить текстовий екран, `key` і `type` керують клавіатурою,
`put` і `get` передають файли, `prog` показує запущену програму для налагоджувача
([консоль розробки](dev/console)). `tools/ui.py` керує менеджером і IDE
за сценарієм і знімає кадри HDMI.

`./build.sh HOST` збирає менеджер, IDE і Lua для комп'ютера (SDL2, каталог
замість картки) і запускає `tests/tests.c`: документ редактора, підсвічування,
UTF-8, налаштування. `tests/fkas/compare.sh` звіряє fkas з GNU as байт у байт.
`tools/check-attribution.sh` (хуки в `.githooks`, `tools/install-hooks.sh`)
стежить за повідомленнями комітів.

## Автори

Прошивка
- **Михайло Матвєєв** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): frank-dev:
  менеджер, IDE, оболонка, API і середовище виконання, відео та введення, мережа, перенесення
  gcc 2.95.3 на плату і його зміни (оголошення C99, безіменні члени, ABI),
  fkas, порти DOOM і Prince of Persia та приклади. Споріднені проєкти:
  [frank-sdk](https://github.com/rh1tech/frank-sdk),
  [frank-diablo](https://github.com/rh1tech/frank-diablo),
  [frank-quake2](https://github.com/rh1tech/frank-quake2).

Компілятори й мови
- **Fabrice Bellard** і учасники TinyCC: [TinyCC](https://bellard.org/tcc/) 0.9.27;
  **Erlend J. Sveen**: його генератор коду Thumb-2; **DnCraptor**:
  [pico-mm](https://github.com/DnCraptor/pico-mm) (форк PicoMite), звідки цей
  TinyCC і устрій його середовища на RP2350
- **The Free Software Foundation** і учасники GCC: [GCC](https://gcc.gnu.org) 2.95.3
- **Roberto Ierusalimschy, Waldemar Celes, Luiz Henrique de Figueiredo**
  (PUC-Rio): [Lua](https://www.lua.org) 5.4

PicoMite
- **Peter Mather**: завантажувані програми PicoMite V8: їхній формат файлу й
  сервіси (`loader/pmimg.h`) та їхній SDK (`tools/sdk`), MIT, у `third_party/picomite`
- **Geoff Graham** і **Peter Mather**: [PicoMite](https://github.com/UKTailwind/PicoMite)
  і MMBasic, за можливостями V8 яких написано завантажувач і сервіси frank-dev,
  растрові та звукові ефекти, потоки й NTP (коду MMBasic немає)

Бібліотеки
- **Sean Barrett**: [stb_image](https://github.com/nothings/stb); **Rich
  Geldreich**: [picojpeg](https://github.com/richgel999/picojpeg); **David
  Reid**: [dr_mp3, dr_flac, dr_wav](https://github.com/mackron/dr_libs);
  **Jean-François Del Nero**: [HxCMod](https://github.com/jfdelnero/HxCModPlayer);
  **Dave Gamble**: [cJSON](https://github.com/DaveGamble/cJSON); **kokke**:
  [tiny-regex-c](https://github.com/kokke/tiny-regex-c); **Howard Hinnant**:
  алгоритм цивільних дат

Шрифти
- **Dimitar Zhekov**: [Terminus](https://terminus-font.sourceforge.net)
- **Carrois Apostrophe і Mozilla**: Fira Mono
- гліфи IBM VGA в тому вигляді, в якому вони є в консолі [frank-linux](https://github.com/rh1tech/frank-linux)

Код плат
- [frank-sdk](https://github.com/rh1tech/frank-sdk): файли плат, тактування,
  PSRAM, консоль, відновлення, HDMI і його звук, I2S, microSD, введення PS/2 і
  USB, годинник; його власні подяки — в його README
- **Raspberry Pi Ltd**: [Pico SDK](https://github.com/raspberrypi/pico-sdk)
- frank-ecat (команди консолі), frank-dos (завантаження на картку),
  frank-test (UART ESP-01), frank-netcard (прошивка мережевого модуля)

Приклади
- DOOM: **id Software**, **Simon Howard** і учасники
  [Chocolate Doom](https://www.chocolate-doom.org), **ozkl**
  ([doomgeneric](https://github.com/ozkl/doomgeneric)); музика OPL:
  **Mitsutaka Okazaki** ([emu8950](https://github.com/digital-sound-antiques/emu8950))
  і **Graham Sanderson** ([rp2040-doom](https://github.com/kilograham/rp2040-doom))
- Prince of Persia: **Jordan Mechner**; **David Nagy (NagyD)** і учасники
  [SDLPoP](https://github.com/NagyD/SDLPoP); перенесення на плату з
  [frank-prince](https://github.com/rh1tech/frank-prince); **Sean Barrett**:
  stb_image і stb_vorbis
- ZX Spectrum: **Marat Fayzullin** (ядро Z80), **Andre Weissflog**
  ([chips](https://github.com/floooh/chips)), FRANK OS (диспетчер Thumb-2)

## Ліцензії

`THIRD-PARTY.md` перелічує все, що вбудовано в прошивку, з ліцензіями;
`./release.sh` кладе його й тексти ліцензій поруч з образами релізу.

- Власний код frank-dev — **GPL-3.0-or-later** (`LICENSE`).
- `third_party/tcc`: TinyCC, **LGPL-2.1-or-later** (`third_party/tcc/COPYING`);
  що змінено: `third_party/tcc/PATCHES.md`.
- `third_party/gcc-2.95.3`: сам компілятор gcc, **GPL-2.0-or-later**
  (`third_party/gcc-2.95.3/COPYING`), запускається як програма з картки; що
  змінено: `third_party/gcc-2.95.3/PATCHES.md`. `tools/gcc295` (його перенесення) —
  теж GPL-2.0-or-later.
- `third_party/lua`: Lua 5.4, **MIT**.
- `third_party/picomite`: заголовок завантажувача та SDK PicoMite, **MIT** (`third_party/picomite/LICENSE`).
- `third_party/media`: stb_image, picojpeg, dr_mp3, dr_flac, dr_wav, HxCMod, **суспільне надбання**
  (або MIT/MIT-0, де вони пропонують обидва варіанти); `third_party/cjson`: **MIT**; `third_party/regex`: **суспільне надбання**.
- `fonts/`: Terminus і Fira Mono, **SIL Open Font License 1.1** (`fonts/OFL-*.txt`).
- `frank-sdk` (підмодуль): MIT; його сторонній код зберігає свої ліцензії.
- Приклади зберігають ліцензії своїх сирців: DOOM — GPL-2.0-or-later
  (`examples/doom/LICENSE`), Prince of Persia — GPL-3.0-or-later, частини ZX
  Spectrum — як перелічено в `examples/zxspectrum/README.md`.
- Даних ігор (WAD-файлів DOOM, файлів Prince of Persia) немає.
