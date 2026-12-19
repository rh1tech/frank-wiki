---
title: Языки
source: 3bbcda1e4220
---

Кроме C (TinyCC, gcc 2.95, `tools/fkcc`) и Lua, которые встроены в прошивку,
frank-dev запускает языки, интерпретаторы которых — программы на карте, в
`/frankdev/lang`. Каждый указан в `/frankdev/lang/languages.ini`, поэтому язык
добавляется, обновляется или убирается без новой прошивки.

| Команда | Язык | Файлы | Интерпретатор | Решето* |
|---|---|---|---|---|
| `basic` | BBC BASIC (Р. Т. Рассела, BASIC V со структурами, 64-битными целыми, ассемблером ARM) | `.bas` `.bbc` | `bbcbasic.elf`, 208 КБ | 3130 мс |
| `python` | MicroPython 1.30 (Python 3.4 и больше) | `.py` | `micropython.elf`, 434 КБ | 599 мс |
| `js` | QuickJS (ES2023: классы, BigInt, промисы, модули) | `.js` `.mjs` | `quickjs.elf`, 784 КБ | 322 мс |
| `lisp` | uLisp 4.9c (подмножество Common Lisp) | `.lsp` `.lisp` | `ulisp.elf`, 190 КБ | 5711 мс |
| `pascal` | Turbo Pascal 5.5 (p2c переводит в C, TinyCC компилирует) | `.pas` `.pp` | `p2c.elf`, 540 КБ | 30 мс |
| `forth` | pForth (ANS Forth) | `.fth` `.fs` `.4th` | `pforth.elf`, 54 КБ | 277 мс |
| `wren` | Wren 0.4 (классы, файберы) | `.wren` | `wren.elf`, 153 КБ | 845 мс |
| `perl` | Perl 5.40 (miniperl: язык целиком, модули, написанные на Perl) | `.pl` `.pm` | `perl.elf`, 3,1 МБ, и `perl/lib` | 1144 мс |
| `tcl` | Tcl (Jim Tcl 0.84) | `.tcl` | `tcl.elf`, 235 КБ | 3314 мс |
| `berry` | Berry (классы, замыкания, маленькая быстрая VM) | `.be` | `berry.elf`, 261 КБ, и `berry/fk.be` | 2018 мс |
| `scheme` | Scheme (s7: R7RS и больше) | `.scm` `.ss` | `scheme.elf`, 1,5 МБ | 4805 мс |
| `java` | Java 8 (miniJVM; javac на ПК) | `.java` `.class` `.jar` | `java.elf`, 398 КБ, и `java/minijvm_rt.jar` | 208 мс |
| `asm` | Ассемблер ARM Thumb (fkas, из прошивки) | `.s` `.asm` | `gcc` прошивки | — |

\* `examples/<lang>/bench.*`: простые числа до 8190, десять раз, на PGA при
504 МГц. То же на C (TinyCC) занимает 18 мс, на Lua — 593 мс.

## Как их запускать

- `run hello.py`, `python hello.py` или Enter на файле в менеджере.
- `python` (`basic`, `js`, `lisp`, `forth`, `wren`) без аргументов — приглашение языка.
- `lang` выводит языки и говорит, каких нет на карте.
- В IDE Ctrl+F9 запускает файл в окне. Ошибка возвращается в панель Messages
  со строкой, и курсор переходит туда (Alt+F8 — следующая). Ключевые слова
  раскрашены так, как перечислены в `languages.ini`.
- Ctrl+C (Ctrl+Break) останавливает любой из них; память, файлы и экран
  возвращаются, как у любой программы.

`tools/sdcard.sh` кладёт интерпретаторы (в `lang/`) и `examples/<lang>` (как
`<lang>/`) в `sdcard/frankdev`, чтобы скопировать на карту (`tools/card.sh`
загружает её); `tools/langs.sh` собирает только интерпретаторы.

## API платы

Каждый язык добирается до `<fk.h>` ([API](dev/api)): текстовый экран, графика,
клавиши, мышь и геймпады, звук, сеть, часы, разъём расширения. Образец —
таблица `fk` в Lua; `lang/common/fkapi.py` делает простую часть каждой привязки
из самого `fk.h`, так что они следуют за API, когда он растёт.

| Язык | Как | Пример |
|---|---|---|
| BBC BASIC | свой VDU (`MODE`, `PLOT`, `DRAW`, `CIRCLE`, `GCOL`, `COLOUR`) и `SYS` по имени | `SYS "fk_gfx_line", 0, 0, 319, 239, 15` |
| Python | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| JavaScript | глобальный `fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| uLisp | графические слова uLisp на картинке (320x240, цвета RGB565) | `(draw-line 0 0 319 239 #xffff)` |
| Pascal | модули `Crt`, `Graph` (BGI), `Dos` | `Line(0, 0, 639, 479)` |
| Forth | любая функция по имени: `FK-SYM`, `CALL0`..`CALL7` | `FK: fk_gfx_line LINE  0 0 319 239 15 LINE CALL5 DROP` |
| Wren | `import "fk" for Gfx, Text, Fk` | `Gfx.line(0, 0, 319, 239, 15)` |
| Perl | пакет `FK`: `FK::Gfx::line`, `FK::Text::puts`, `FK::beep`... | `FK::Gfx::line(0, 0, 319, 239, 15)` |
| Tcl | команды `fk::gfx::line`, `fk::text::puts`, `fk::beep`... | `fk::gfx::line 0 0 319 239 15` |
| Berry | `import fk` | `fk.gfx.line(0, 0, 319, 239, 15)` |
| Scheme | функции `fk-gfx-line`, `fk-text-puts`, `fk-beep`... | `(fk-gfx-line 0 0 319 239 15)` |
| Java | пакет `fk`: `fk.Fk`, `fk.Gfx`, `fk.Text`... | `Gfx.line(0, 0, 319, 239, 15)` |
| Ассемблер | `bl` на любую функцию | `bl fk_gfx_line` |

## Каждый язык

### BBC BASIC

BBC BASIC Р. Т. Рассела (интерпретатор BBCSDL, с вычислителем выражений на
малом стеке и ассемблером ARMv8-M из PicoBB). Программа в тексте (`.bas`)
токенизируется при загрузке; `.bbc` — собственный формат BBC BASIC. Она
запускается на текстовом экране frank-dev (80x30, шрифт экрана, UTF-8;
`MODE 127` возвращает к нему), где выведенное остаётся после её завершения.
`MODE 0`..`15` — режимы BBC Micro и BBC BASIC for Windows на картинке 640x480
(старые — в своих размерах, в рамке); `MODE 16` — 640x480 в 16 цветах, `17` —
в 256, `18` — 320x240 в 256, `19` — 320x240 в 16 с крупным текстом, `20` —
640x240 в 256. `SYS "name", args TO r%` вызывает любую функцию [API](dev/api)
или библиотеки C по имени. Escape останавливает программу с ошибкой 17 BBC
BASIC. Рекурсия уходит примерно на 600 уровней (стек 512 КБ в PSRAM); дальше
— «Recursion too deep», а не сбой. `SOUND` и `ENVELOPE` — как у BBC Micro
(`lang/bbcbasic/bbsound.c`): три канала прямоугольной волны и один шумовой
его звуковой микросхемы, с:
- высотой в четвертях полутона (53 — до первой октавы);
- длительностью в двадцатых долях секунды;
- очередью из четырёх нот на каждом канале, SOUND в полную очередь ждёт;
- флагами удержания, синхронизации и сброса в номере канала (`&HSFN`);
- участками высоты и атакой, спадом, поддержкой и затуханием в `ENVELOPE`.

`SOUND OFF` заглушает всё, а `ADVAL(-5..-8)` — свободное место в очереди
каждого канала (`examples/bbcbasic/sound.bas`). Пока нет: команд `*`, которым
нужен DOS.

### MicroPython

Порт `lang/micropython` («frank»): Python 3.4 с большими целыми, float двойной
точности, `@micropython.native` и `@micropython.viper` (код Thumb-2, создаваемый
во время работы), REPL с редактором строки и дополнением по Tab. Модули:
`fk` (с `fk.gfx.fb()`, байтами картинки как `memoryview`, на которой может
рисовать `framebuf.FrameBuffer`), `os` и `open()` на карте, `time`, `math`,
`json`, `re`, `random`, `struct`, `array`, `binascii`, `heapq`, `framebuf`,
`uctypes`. Куча — до 4 МБ PSRAM. `import x` находит `x.py` в каталоге скрипта
и в `/frankdev/lang/micropython/lib`. Файл закрывается, когда его собирает
сборщик мусора: закройте его (`with open(...)`), прежде чем удалять или
переименовывать.

### QuickJS

QuickJS Фабриса Беллара: ES2023 с BigInt, `async`, модулями (`.mjs` или файл с
`import` или `export`: `import "x.js"` с карты). Кроме языка: `print`,
`console.log` и прочие, `setTimeout`, `setInterval` (выполняются после
скрипта, как цикл событий), `scriptArgs`, `fs` (`read`, `write`, `list`,
`remove`, `mkdir`, `exists`, `cwd`, `chdir`) и `fk`, у которого `fk.gfx.fb()` —
картинка как `ArrayBuffer` (`new Uint8Array(fk.gfx.fb())`). Модулей `std` и
`os` нет (собственные модули QuickJS — POSIX), Atomics тоже.

### uLisp

uLisp для ARM Дэвида Джонсона-Дэвиса, 4.9c, с рабочей областью на 250 000
объектов в PSRAM, его редактором строки (Tab дополняет имя, скобки
подсвечиваются), его графическими словами (`draw-line`, `fill-circle`,
`with-gfx`...) на картинке 320x240 в цветах RGB565, `with-sd-card` и
`save-image` на карте, выводами разъёма расширения, I2C и SPI. Картинка
остаётся до нажатия клавиши, потом возвращается приглашение. Комментарии в
файле идут до конца строки (собственный читатель uLisp пропускает до
следующей скобки); ошибка сообщает строку, где начинается её форма.
Ассемблер Thumb (`defcode`) есть.

### Turbo Pascal

Диалект Turbo Pascal 5.5, переводимый в C программой p2c Дейва Гиллеспи прямо
на плате, компилируемый TinyCC и компонуемый со средой выполнения p2c и
модулями: `Crt` (цвета текстового экрана, окно, курсор, `ReadKey` со
скан-кодами ПК, `Sound`), `Graph` и `Dos` (`GetTime`, `GetDate`, `FSplit`).

`Graph` — это BGI:
- VGA 640x480 в 16 цветах, стили линий, шаблоны заливки, `FloodFill`,
  `PieSlice`, `GetImage`/`PutImage`;
- текст шрифтом ПК 8x8 (кодовая страница 437, все 256 символов, как BGI брал
  его из ПЗУ) и векторными шрифтами BGI, любого размера и в обоих
  направлениях: Triplex, Small, Sans Serif, Gothic и шрифты Turbo Pascal 7
  Script, Simplex, Triplex Script, Complex, European и Bold.

Векторные шрифты — расшифровка файлов `.CHR` Borland из SDL_bgi. Они лежат в
`/frankdev/lang/pascal/bgi` и читаются, когда программа впервые запрашивает
шрифт, как BGI читал свои файлы. `ARTY.PAS` и `BGIDEMO.PAS` от Borland работают
как есть.

Перевод — `/frankdev/lang/out/NAME.c`. Ошибка, которую видит p2c, указывает на
строку Pascal; ошибка, которую видит только компилятор C (неизвестное имя),
указывает в этот файл C.

### pForth

pForth Фила Бёрка, ANS Forth с float, локальными переменными и `SEE`. Первый
запуск строит словарь (`/frankdev/lang/forth/pforth.dic`) из исходников в
`/frankdev/lang/forth/fth`, около секунды; удалите файл, чтобы построить
заново. API платы по имени: `S" fk_beep" FK-SYM` даёт адрес функции,
`CALL0`..`CALL7` вызывают её с таким числом аргументов и оставляют результат,
`FK: fk_beep BEEP` делает константу, `FK-Z ( c-addr u -- z )` — строку C.

### Wren

Wren 0.4 Роберта Нистрома с модулями `meta` и `random`; `import "x"` читает
`x.wren` из каталога скрипта или `/frankdev/lang/wren`. `import "fk" for Fk,
Gfx, Text, Audio, Music, Sound, Net, Rtc, Gpio...`: статические методы,
названные как в [API](dev/api) (`Gfx.line`, `Text.put`, `Fk.beep`,
`Fk.time_us`), `Fk.key()` как `[code, char, mods, hid]` или `null`, константы
как `Fk.KEY_UP` и подобные. Приглашение принимает строки, пока не закроются
фигурные скобки.

### Ассемблер

`gcc` прошивки ассемблирует файл fkas, компонует его TinyCC с библиотекой C и
`fk_*` и запускает (`/frankdev/lang/out/NAME.elf`). fkas принимает Thumb-1 в
синтаксисе «divided», как пишет gcc 2.95: `mov`, `add`, `ldr rX, label` из пула
литералов (без `=value`), `bl`, `push`/`pop`, директивы `.text .data .bss
.align .global .thumb_func .word .short .byte .ascii .asciz .space .comm`.
У BBC BASIC и uLisp свои ассемблеры Thumb-2.

### Perl

Perl 5.40 как miniperl: язык целиком (регулярные выражения, ссылки, замыкания,
`local`, форматы, `sprintf`, `pack`, `sort`, строки Unicode) с 64-битными
целыми и модулями, написанными на Perl:
- прагмы: `strict`, `warnings`, `constant`, `overload`, `parent`, `utf8`,
  `feature`, `lib`;
- `Carp`, `Exporter`, `Data::Dumper`, `JSON::PP`, `Getopt::Long`,
  `Time::Local`, модули `Text::`, `Term::ANSIColor`, `Math::BigInt`,
  `Math::Complex`, `Benchmark`;
- `List::Util` и `Scalar::Util`, переписанные на Perl, поскольку их
  собственные — компилируемые.

Они лежат в `/frankdev/lang/perl/lib`; свои кладите в `/frankdev/lang/perl/site`
или рядом со скриптом (`use lib`). Компилируемых модулей (`POSIX`, `Socket`,
`Storable`) нет. Процессов тоже: frank-dev выполняет одну программу за раз,
поэтому `fork`, `system`, каналы и обратные кавычки не работают (`$?` равно
-1). Файлы, `%ENV` (на время запуска), `stat`, `opendir` и `$!{ENOENT}`
работают.

API платы — пакет `FK`, доступный с самого начала; `use FK` добавляет
константы:
- функции, названные как в [API](dev/api): `FK::Gfx::line`, `FK::Text::puts`,
  `FK::beep`, `FK::time_us`;
- `FK::key()` как `(code, mods, hid)` или пустой список;
- константы вроде `FK::KEY_UP`.

`die`, которую не перехватил ни один `eval`, или синтаксическая ошибка
попадает в IDE со строкой. `perl` без аргументов — приглашение: строка
выполняется, и её значение печатается. Запуск занимает около 2 с, ведь
интерпретатор — 3 МБ.

### Tcl

Jim Tcl Стива Беннетта: язык Tcl 8.5 (списки, словари, `proc`, `upvar`,
`uplevel`, `apply`, `lmap`, `try`, `regexp`), с:
- массивами, `clock`, `glob`, `file`;
- файлами через `open`, `gets` и `puts`;
- 64-битными целыми.

`exec` не работает, так как процессов нет. API платы — команды
(`fk::gfx::line 0 0 319 239 15`, `fk::text::puts`, `fk::beep 440 100`);
`fk::key` даёт `{code mods hid}` или `{}`, а константы — переменные вроде
`$::fk::KEY_UP`. `tcl` без аргументов — приглашение jimsh.

### Berry

Berry, скриптовый язык Tasmota: классы, замыкания, словари, списки, диапазоны,
`bytes` и модули `string`, `math`, `json`, `os`, `time`, `introspect`.
`import fk` — API платы:
- функции: `fk.gfx.line(0, 0, 319, 239, 15)`, `fk.text.puts`, `fk.beep(440, 100)`;
- `fk.key()` как `[code, mods, hid]` или `nil`;
- константы вроде `fk.KEY_UP`.

`fk.be` в `/frankdev/lang/berry` всё это устраивает; свои модули кладите туда
или рядом со скриптом. `berry` без аргументов — его приглашение.

### Scheme

s7 Билла Шоттштедта: R7RS с:
- хеш-таблицами и векторами всех видов, применимыми как функции;
- `define-macro`, окружениями как значениями, `format`;
- точными рациональными числами и 64-битными целыми.

Без комплексных чисел и без больших целых. API платы — функции:
`(fk-gfx-line 0 0 319 239 15)`, `(fk-text-puts ...)`, `(fk-beep 440 100)`;
`(fk-key)` даёт `(code mods hid)` или `#f`, а константы выглядят как
`fk-KEY-UP`. `scheme` без аргументов — приглашение, которое принимает строки,
пока не закроются скобки.

Все три делят с Perl `lang/common/posix`: дескрипторы файлов поверх файлов
платы, stat, окружение и то, чего нет в библиотеке C. Их ошибки попадают в IDE
со строкой, а Ctrl+C их останавливает.

### Java

miniJVM от Gust: Java 8 (классы, обобщения, лямбды, исключения, потоки,
коллекции `java.util`, `StringBuilder`, `Math`), интерпретируемая из файлов
классов. Плата не компилирует Java: `javac --release 8` на ПК против
`build-lang/minijvm_rt.jar` (`examples/java/build.sh`), затем `.class` на карту.
`java Hello.class`, Enter или Ctrl+F9 на `Hello.java` запускает класс рядом с
ним; `java app.jar Main` — jar. API платы — пакет `fk` (`import fk.Gfx;`):
статические методы, названные как в [API](dev/api) (`Gfx.line`, `Text.puts`,
`Fk.beep`, `Fk.time_us`; `Text.gotoXY` и `Gfx.doubleBuffer`, так как `goto` и
`double` — слова Java), `Fk.key()` как `int[] {code, mods, hid}` или `null`,
константы как `Fk.KEY_UP`. Исключение, которое никто не перехватил, попадает в
панель Messages IDE со строкой собственного кода программы, откуда оно пришло.
Запуск занимает около 4 с (из jar читается около 290 классов). Память JVM —
блок 6,2 МБ PSRAM: Hello занимает 4,6 МБ, программа с лямбдами, потоком и
`String.format` — 5,5 МБ; сверх этого запуск завершается с «out of memory».
Как порт заставили работать — в `lang/java/NOTES.md`.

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

`output = c` делает программу переводчиком (`elf SCRIPT OUT.c`), чей C запускает
TinyCC, с `cflags` перед ним (Pascal). У `build = gcc` нет интерпретатора: файл
собирает gcc прошивки (ассемблер). Строка, начинающаяся с `;` или `#`, —
комментарий; такой же после значения относится к значению.

## Как добавить язык

1. Соберите его интерпретатор как программу `tools/fkcc` (C или C++, `-c` для
   библиотеки): `main(argc, argv)` получает скрипт как `argv[1]`, библиотека C
   — платы (`src/cc/include`), и `fkcc` отвергает символ, которого нет в
   прошивке. C++ — без исключений, RTTI и статических конструкторов.
2. Берите память из `malloc` (PSRAM), читайте дно стека из `MSPLIM`, если он
   проверяет глубину, время от времени вызывайте `fk_yield()` из своего цикла
   и `fk_error_at(file, line, text)`, когда скрипт падает.
3. Привяжите API: в `lang/common/fkapi.py` есть генераторы для MicroPython,
   QuickJS и Wren, которые можно взять за образец; язык, вызывающий C по
   адресу, может пользоваться `fk_sym(name)`.
4. Положите `.elf` в `/frankdev/lang` и добавьте раздел в `languages.ini`.

Порты здесь и есть примеры: в `lang/<lang>/` — скрипт сборки и часть frank-dev
каждого; в `third_party/<lang>/` — его исходники, изменения отмечены.
