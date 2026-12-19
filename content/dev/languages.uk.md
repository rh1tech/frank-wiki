---
title: Мови
source: 3bbcda1e4220
---

Крім C (TinyCC, gcc 2.95, `tools/fkcc`) і Lua, вбудованих у прошивку,
frank-dev запускає мови, інтерпретатори яких — програми на картці, у
`/frankdev/lang`. Кожну вказано в `/frankdev/lang/languages.ini`, тому мова
додається, оновлюється або прибирається без нової прошивки.

| Команда | Мова | Файли | Інтерпретатор | Решето* |
|---|---|---|---|---|
| `basic` | BBC BASIC (Р. Т. Рассела, BASIC V зі структурами, 64-бітними цілими, асемблером ARM) | `.bas` `.bbc` | `bbcbasic.elf`, 208 КБ | 3130 мс |
| `python` | MicroPython 1.30 (Python 3.4 і більше) | `.py` | `micropython.elf`, 434 КБ | 599 мс |
| `js` | QuickJS (ES2023: класи, BigInt, проміси, модулі) | `.js` `.mjs` | `quickjs.elf`, 784 КБ | 322 мс |
| `lisp` | uLisp 4.9c (підмножина Common Lisp) | `.lsp` `.lisp` | `ulisp.elf`, 190 КБ | 5711 мс |
| `pascal` | Turbo Pascal 5.5 (p2c перекладає в C, TinyCC компілює) | `.pas` `.pp` | `p2c.elf`, 540 КБ | 30 мс |
| `forth` | pForth (ANS Forth) | `.fth` `.fs` `.4th` | `pforth.elf`, 54 КБ | 277 мс |
| `wren` | Wren 0.4 (класи, файбери) | `.wren` | `wren.elf`, 153 КБ | 845 мс |
| `perl` | Perl 5.40 (miniperl: мова повністю, модулі, написані на Perl) | `.pl` `.pm` | `perl.elf`, 3,1 МБ, і `perl/lib` | 1144 мс |
| `tcl` | Tcl (Jim Tcl 0.84) | `.tcl` | `tcl.elf`, 235 КБ | 3314 мс |
| `berry` | Berry (класи, замикання, маленька швидка VM) | `.be` | `berry.elf`, 261 КБ, і `berry/fk.be` | 2018 мс |
| `scheme` | Scheme (s7: R7RS і більше) | `.scm` `.ss` | `scheme.elf`, 1,5 МБ | 4805 мс |
| `java` | Java 8 (miniJVM; javac на ПК) | `.java` `.class` `.jar` | `java.elf`, 398 КБ, і `java/minijvm_rt.jar` | 208 мс |
| `asm` | Асемблер ARM Thumb (fkas, з прошивки) | `.s` `.asm` | `gcc` прошивки | — |

\* `examples/<lang>/bench.*`: прості числа до 8190, десять разів, на PGA при
504 МГц. Те саме на C (TinyCC) триває 18 мс, на Lua — 593 мс.

## Як їх запускати

- `run hello.py`, `python hello.py` або Enter на файлі в менеджері.
- `python` (`basic`, `js`, `lisp`, `forth`, `wren`) без аргументів — запрошення мови.
- `lang` виводить мови й каже, яких немає на картці.
- В IDE Ctrl+F9 запускає файл у вікні. Помилка повертається в панель Messages
  з рядком, і курсор переходить туди (Alt+F8 — наступна). Ключові слова
  розфарбовано так, як їх перелічено в `languages.ini`.
- Ctrl+C (Ctrl+Break) зупиняє будь-яку з них; пам'ять, файли й екран
  повертаються, як у будь-якої програми.

`tools/sdcard.sh` кладе інтерпретатори (у `lang/`) і `examples/<lang>` (як
`<lang>/`) у `sdcard/frankdev`, щоб скопіювати на картку (`tools/card.sh`
завантажує її); `tools/langs.sh` збирає лише інтерпретатори.

## API плати

Кожна мова дістається до `<fk.h>` ([API](dev/api)): текстовий екран, графіка,
клавіші, миша й геймпади, звук, мережа, годинник, роз'єм розширення. Зразок —
таблиця `fk` у Lua; `lang/common/fkapi.py` робить просту частину кожної прив'язки
з самого `fk.h`, тож вони йдуть за API, коли він росте.

| Мова | Як | Приклад |
|---|---|---|
| BBC BASIC | власний VDU (`MODE`, `PLOT`, `DRAW`, `CIRCLE`, `GCOL`, `COLOUR`) і `SYS` за іменем | `SYS "fk_gfx_line", 0, 0, 319, 239, 15` |
| Python | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| JavaScript | глобальний `fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| uLisp | графічні слова uLisp на зображенні (320x240, кольори RGB565) | `(draw-line 0 0 319 239 #xffff)` |
| Pascal | модулі `Crt`, `Graph` (BGI), `Dos` | `Line(0, 0, 639, 479)` |
| Forth | будь-яка функція за іменем: `FK-SYM`, `CALL0`..`CALL7` | `FK: fk_gfx_line LINE  0 0 319 239 15 LINE CALL5 DROP` |
| Wren | `import "fk" for Gfx, Text, Fk` | `Gfx.line(0, 0, 319, 239, 15)` |
| Perl | пакет `FK`: `FK::Gfx::line`, `FK::Text::puts`, `FK::beep`... | `FK::Gfx::line(0, 0, 319, 239, 15)` |
| Tcl | команди `fk::gfx::line`, `fk::text::puts`, `fk::beep`... | `fk::gfx::line 0 0 319 239 15` |
| Berry | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| Scheme | функції `fk-gfx-line`, `fk-text-puts`, `fk-beep`... | `(fk-gfx-line 0 0 319 239 15)` |
| Java | пакет `fk`: `fk.Fk`, `fk.Gfx`, `fk.Text`... | `Gfx.line(0, 0, 319, 239, 15)` |
| Асемблер | `bl` на будь-яку функцію | `bl fk_gfx_line` |

## Кожна мова

### BBC BASIC

BBC BASIC Р. Т. Рассела (інтерпретатор BBCSDL, з обчислювачем виразів на
малому стеку й асемблером ARMv8-M з PicoBB). Програма в тексті (`.bas`)
токенізується під час завантаження; `.bbc` — власний формат BBC BASIC. Вона
запускається на текстовому екрані frank-dev (80x30, шрифт екрана, UTF-8;
`MODE 127` повертає до нього), де виведене лишається після її завершення.
`MODE 0`..`15` — режими BBC Micro й BBC BASIC for Windows на зображенні 640x480
(старі — у своїх розмірах, у рамці); `MODE 16` — 640x480 у 16 кольорах, `17` —
у 256, `18` — 320x240 у 256, `19` — 320x240 у 16 з великим текстом, `20` —
640x240 у 256. `SYS "name", args TO r%` викликає будь-яку функцію [API](dev/api)
або бібліотеки C за іменем. Escape зупиняє програму з помилкою 17 BBC
BASIC. Рекурсія сягає приблизно 600 рівнів (стек 512 КБ у PSRAM); далі
— «Recursion too deep», а не збій. `SOUND` і `ENVELOPE` — як у BBC Micro
(`lang/bbcbasic/bbsound.c`): три канали прямокутної хвилі й один шумовий
його звукової мікросхеми, з:
- висотою в чвертях півтону (53 — до першої октави);
- тривалістю у двадцятих частках секунди;
- чергою з чотирьох нот на кожному каналі, SOUND у повну чергу чекає;
- прапорцями утримання, синхронізації й скидання в номері каналу (`&HSFN`);
- ділянками висоти й атакою, спадом, підтримкою та згасанням в `ENVELOPE`.

`SOUND OFF` глушить усе, а `ADVAL(-5..-8)` — вільне місце в черзі
кожного каналу (`examples/bbcbasic/sound.bas`). Поки немає: команд `*`, яким
потрібен DOS.

### MicroPython

Порт `lang/micropython` («frank»): Python 3.4 з великими цілими, float подвійної
точності, `@micropython.native` і `@micropython.viper` (код Thumb-2, що створюється
під час роботи), REPL з редактором рядка й доповненням за Tab. Модулі:
`fk` (з `fk.gfx.fb()`, байтами зображення як `memoryview`, на якому може
малювати `framebuf.FrameBuffer`), `os` і `open()` на картці, `time`, `math`,
`json`, `re`, `random`, `struct`, `array`, `binascii`, `heapq`, `framebuf`,
`uctypes`. Купа — до 4 МБ PSRAM. `import x` знаходить `x.py` у каталозі скрипта
й у `/frankdev/lang/micropython/lib`. Файл закривається, коли його збирає
збирач сміття: закрийте його (`with open(...)`), перш ніж видаляти або
перейменовувати.

### QuickJS

QuickJS Фабріса Беллара: ES2023 з BigInt, `async`, модулями (`.mjs` або файл з
`import` чи `export`: `import "x.js"` з картки). Крім мови: `print`,
`console.log` та інші, `setTimeout`, `setInterval` (виконуються після
скрипта, як цикл подій), `scriptArgs`, `fs` (`read`, `write`, `list`,
`remove`, `mkdir`, `exists`, `cwd`, `chdir`) і `fk`, у якого `fk.gfx.fb()` —
зображення як `ArrayBuffer` (`new Uint8Array(fk.gfx.fb())`). Модулів `std` і
`os` немає (власні модулі QuickJS — POSIX), Atomics теж.

### uLisp

uLisp для ARM Девіда Джонсона-Девіса, 4.9c, з робочою областю на 250 000
об'єктів у PSRAM, його редактором рядка (Tab доповнює ім'я, дужки
підсвічуються), його графічними словами (`draw-line`, `fill-circle`,
`with-gfx`...) на зображенні 320x240 у кольорах RGB565, `with-sd-card` і
`save-image` на картці, виводами роз'єму розширення, I2C і SPI. Зображення
лишається до натискання клавіші, потім повертається запрошення. Коментарі у
файлі йдуть до кінця рядка (власний читач uLisp пропускає до
наступної дужки); помилка повідомляє рядок, де починається її форма.
Асемблер Thumb (`defcode`) є.

### Turbo Pascal

Діалект Turbo Pascal 5.5, що перекладається в C програмою p2c Дейва Гіллеспі просто
на платі, компілюється TinyCC і компонується із середовищем виконання p2c і
модулями: `Crt` (кольори текстового екрана, вікно, курсор, `ReadKey` зі
скан-кодами ПК, `Sound`), `Graph` і `Dos` (`GetTime`, `GetDate`, `FSplit`).

`Graph` — це BGI:
- VGA 640x480 у 16 кольорах, стилі ліній, шаблони заливки, `FloodFill`,
  `PieSlice`, `GetImage`/`PutImage`;
- текст шрифтом ПК 8x8 (кодова сторінка 437, усі 256 символів, як BGI брав
  його з ПЗП) і векторними шрифтами BGI, будь-якого розміру й в обох
  напрямках: Triplex, Small, Sans Serif, Gothic і шрифти Turbo Pascal 7
  Script, Simplex, Triplex Script, Complex, European і Bold.

Векторні шрифти — розшифровка файлів `.CHR` Borland з SDL_bgi. Вони лежать у
`/frankdev/lang/pascal/bgi` і читаються, коли програма вперше запитує
шрифт, як BGI читав свої файли. `ARTY.PAS` і `BGIDEMO.PAS` від Borland працюють
як є.

Переклад — `/frankdev/lang/out/NAME.c`. Помилка, яку бачить p2c, вказує на
рядок Pascal; помилка, яку бачить лише компілятор C (невідоме ім'я),
вказує в цей файл C.

### pForth

pForth Філа Берка, ANS Forth з float, локальними змінними й `SEE`. Перший
запуск будує словник (`/frankdev/lang/forth/pforth.dic`) із сирців у
`/frankdev/lang/forth/fth`, близько секунди; видаліть файл, щоб побудувати
заново. API плати за іменем: `S" fk_beep" FK-SYM` дає адресу функції,
`CALL0`..`CALL7` викликають її з такою кількістю аргументів і лишають результат,
`FK: fk_beep BEEP` робить константу, `FK-Z ( c-addr u -- z )` — рядок C.

### Wren

Wren 0.4 Роберта Ністрома з модулями `meta` і `random`; `import "x"` читає
`x.wren` з каталогу скрипта або `/frankdev/lang/wren`. `import "fk" for Fk,
Gfx, Text, Audio, Music, Sound, Net, Rtc, Gpio...`: статичні методи,
названі як в [API](dev/api) (`Gfx.line`, `Text.put`, `Fk.beep`,
`Fk.time_us`), `Fk.key()` як `[code, char, mods, hid]` або `null`, константи
як `Fk.KEY_UP` і подібні. Запрошення приймає рядки, доки не закриються
фігурні дужки.

### Асемблер

`gcc` прошивки асемблює файл fkas, компонує його TinyCC з бібліотекою C і
`fk_*` і запускає (`/frankdev/lang/out/NAME.elf`). fkas приймає Thumb-1 у
синтаксисі «divided», як пише gcc 2.95: `mov`, `add`, `ldr rX, label` з пулу
літералів (без `=value`), `bl`, `push`/`pop`, директиви `.text .data .bss
.align .global .thumb_func .word .short .byte .ascii .asciz .space .comm`.
У BBC BASIC і uLisp свої асемблери Thumb-2.

### Perl

Perl 5.40 як miniperl: мова повністю (регулярні вирази, посилання, замикання,
`local`, формати, `sprintf`, `pack`, `sort`, рядки Unicode) з 64-бітними
цілими й модулями, написаними на Perl:
- прагми: `strict`, `warnings`, `constant`, `overload`, `parent`, `utf8`,
  `feature`, `lib`;
- `Carp`, `Exporter`, `Data::Dumper`, `JSON::PP`, `Getopt::Long`,
  `Time::Local`, модулі `Text::`, `Term::ANSIColor`, `Math::BigInt`,
  `Math::Complex`, `Benchmark`;
- `List::Util` і `Scalar::Util`, переписані на Perl, оскільки їхні
  власні — компільовані.

Вони лежать у `/frankdev/lang/perl/lib`; свої кладіть у `/frankdev/lang/perl/site`
або поруч зі скриптом (`use lib`). Компільованих модулів (`POSIX`, `Socket`,
`Storable`) немає. Процесів теж: frank-dev виконує одну програму за раз,
тому `fork`, `system`, канали й зворотні лапки не працюють (`$?` дорівнює
-1). Файли, `%ENV` (на час запуску), `stat`, `opendir` і `$!{ENOENT}`
працюють.

API плати — пакет `FK`, доступний від самого початку; `use FK` додає
константи:
- функції, названі як в [API](dev/api): `FK::Gfx::line`, `FK::Text::puts`,
  `FK::beep`, `FK::time_us`;
- `FK::key()` як `(code, mods, hid)` або порожній список;
- константи на зразок `FK::KEY_UP`.

`die`, яку не перехопив жоден `eval`, або синтаксична помилка
потрапляє в IDE з рядком. `perl` без аргументів — запрошення: рядок
виконується, і його значення друкується. Запуск триває близько 2 с, адже
інтерпретатор — 3 МБ.

### Tcl

Jim Tcl Стіва Беннетта: мова Tcl 8.5 (списки, словники, `proc`, `upvar`,
`uplevel`, `apply`, `lmap`, `try`, `regexp`), з:
- масивами, `clock`, `glob`, `file`;
- файлами через `open`, `gets` і `puts`;
- 64-бітними цілими.

`exec` не працює, бо процесів немає. API плати — команди
(`fk::gfx::line 0 0 319 239 15`, `fk::text::puts`, `fk::beep 440 100`);
`fk::key` дає `{code mods hid}` або `{}`, а константи — змінні на зразок
`$::fk::KEY_UP`. `tcl` без аргументів — запрошення jimsh.

### Berry

Berry, скриптова мова Tasmota: класи, замикання, словники, списки, діапазони,
`bytes` і модулі `string`, `math`, `json`, `os`, `time`, `introspect`.
`import fk` — API плати:
- функції: `fk.gfx.line(0, 0, 319, 239, 15)`, `fk.text.puts`, `fk.beep(440, 100)`;
- `fk.key()` як `[code, mods, hid]` або `nil`;
- константи на зразок `fk.KEY_UP`.

`fk.be` у `/frankdev/lang/berry` усе це влаштовує; свої модулі кладіть туди
або поруч зі скриптом. `berry` без аргументів — його запрошення.

### Scheme

s7 Білла Шоттштедта: R7RS з:
- геш-таблицями й векторами всіх видів, застосовними як функції;
- `define-macro`, оточеннями як значеннями, `format`;
- точними раціональними числами й 64-бітними цілими.

Без комплексних чисел і без великих цілих. API плати — функції:
`(fk-gfx-line 0 0 319 239 15)`, `(fk-text-puts ...)`, `(fk-beep 440 100)`;
`(fk-key)` дає `(code mods hid)` або `#f`, а константи мають вигляд
`fk-KEY-UP`. `scheme` без аргументів — запрошення, що приймає рядки,
доки не закриються дужки.

Усі три ділять з Perl `lang/common/posix`: дескриптори файлів поверх файлів
плати, stat, оточення й те, чого немає в бібліотеці C. Їхні помилки потрапляють в IDE
з рядком, а Ctrl+C їх зупиняє.

### Java

miniJVM від Gust: Java 8 (класи, узагальнення, лямбди, винятки, потоки,
колекції `java.util`, `StringBuilder`, `Math`), що інтерпретується з файлів
класів. Плата не компілює Java: `javac --release 8` на ПК проти
`build-lang/minijvm_rt.jar` (`examples/java/build.sh`), потім `.class` на картку.
`java Hello.class`, Enter або Ctrl+F9 на `Hello.java` запускає клас поруч з
ним; `java app.jar Main` — jar. API плати — пакет `fk` (`import fk.Gfx;`):
статичні методи, названі як в [API](dev/api) (`Gfx.line`, `Text.puts`,
`Fk.beep`, `Fk.time_us`; `Text.gotoXY` і `Gfx.doubleBuffer`, бо `goto` і
`double` — слова Java), `Fk.key()` як `int[] {code, mods, hid}` або `null`,
константи як `Fk.KEY_UP`. Виняток, який ніхто не перехопив, потрапляє в
панель Messages IDE з рядком власного коду програми, звідки він прийшов.
Запуск триває близько 4 с (з jar читається близько 290 класів). Пам'ять JVM —
блок 6,2 МБ PSRAM: Hello займає 4,6 МБ, програма з лямбдами, потоком і
`String.format` — 5,5 МБ; понад це запуск завершується з «out of memory».
Як порт змусили працювати — у `lang/java/NOTES.md`.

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

`output = c` робить програму перекладачем (`elf SCRIPT OUT.c`), чий C запускає
TinyCC, з `cflags` перед ним (Pascal). У `build = gcc` немає інтерпретатора: файл
збирає gcc прошивки (асемблер). Рядок, що починається з `;` або `#`, —
коментар; такий самий після значення належить до значення.

## Як додати мову

1. Зберіть її інтерпретатор як програму `tools/fkcc` (C або C++, `-c` для
   бібліотеки): `main(argc, argv)` отримує скрипт як `argv[1]`, бібліотека C
   — плати (`src/cc/include`), і `fkcc` відкидає символ, якого немає в
   прошивці. C++ — без винятків, RTTI і статичних конструкторів.
2. Беріть пам'ять з `malloc` (PSRAM), читайте дно стека з `MSPLIM`, якщо вона
   перевіряє глибину, час від часу викликайте `fk_yield()` зі свого циклу
   і `fk_error_at(file, line, text)`, коли скрипт падає.
3. Прив'яжіть API: у `lang/common/fkapi.py` є генератори для MicroPython,
   QuickJS і Wren, які можна взяти за зразок; мова, що викликає C за
   адресою, може користуватися `fk_sym(name)`.
4. Покладіть `.elf` у `/frankdev/lang` і додайте розділ у `languages.ini`.

Порти тут і є прикладами: у `lang/<lang>/` — скрипт збирання й частина frank-dev
кожного; у `third_party/<lang>/` — його сирці, зміни позначено.
