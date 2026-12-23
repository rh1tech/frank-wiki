---
title: Примери
source: 513e747955d6
---

Програми за четене и за изпълнение на платката, всяка с целия си изходен код.

| Програма | Какво показва |
|---|---|
| [`hello.c`](examples/hello-c) | Библиотеката на C и Lua: printf, UTF-8, 64-битови числа, файлове, часовникът. |
| [`fkdemo.c`](examples/fkdemo-c) | Текстовият екран и клавишите от <fk.h>. |
| [`gfx.c`](examples/gfx-c) | Всички графични режими един след друг. |
| [`gfx.lua`](examples/gfx-lua) | Всички графични режими един след друг, от Lua. |
| [`devices.c`](examples/devices-c) | Часовникът, геймпадовете, мишката, кратък звук, разширителният конектор: GPIO, PWM, I2C, SPI. |
| [`net.c`](examples/net-c) | Състояние на Wi-Fi, DNS, HTTP страница, TCP сокет на ръка. |
| [`threads.c`](examples/threads-c) | Три нишки броят със свое темпо, докато main чака клавиш. |
| [`music.c`](examples/music-c) | MP3, FLAC, WAV или MOD на заден план и ефект върху тях. |
| [`demos/fire.c`](examples/demos-fire-c) | Огънят от демосцената, 320x240 в 256 цвята. |
| [`demos/plasma.c`](examples/demos-plasma-c) | Сбор от синусоиди с въртяща се палитра. |
| [`demos/stars.c`](examples/demos-stars-c) | Полет през 900 звезди при 640x480. |
| [`demos/rotozoom.c`](examples/demos-rotozoom-c) | Изображение, което се върти, мащабира и трепти като вода. |
| [`demos/mode7.c`](examples/demos-mode7-c) | Под в перспектива, който се върти. |
| [`demos/road.c`](examples/demos-road-c) | Състезателен път със завои и ивици. |
| [`games/tetris.c`](examples/games-tetris-c) | Падащи блокчета в текстов режим, с нива и звук. |
| [`games/snake.c`](examples/games-snake-c) | Змията расте от ябълките и ускорява. |
| [`games/breakout.c`](examples/games-breakout-c) | Хилка, топка и цветни тухли при 320x240 с два буфера. |
| [`lua/life.lua`](examples/lua-life-lua) | Играта „Живот“ на Конуей. |
| [`utils/hexdump.c`](examples/utils-hexdump-c) | Файл в шестнадесетичен вид, екран по екран. |
| [`bbcbasic/mandel.bas`](examples/bbcbasic-mandel-bas) | Множеството на Манделброт на BBC BASIC. |

Всичко тук върви на платката както си е: Enter върху файл във файловия мениджър, `run FILE [args]` на командния ред или Ctrl+F9 в IDE. Програмите на C се компилират на самата платка от TinyCC за част от секундата; скриптовете на Lua вървят в Lua 5.4. `tools/sdcard.sh` ги събира всички в `sdcard/frankdev`, за да ги копирате на картата (`tools/card.sh` ги качва).

## Другите езици (`/frankdev/<lang>`)

`hello`, `gfx` (графика през API на платката), `bench` (решетото, с което се мерят езиците) и `error` (грешка, до която IDE отива) за всеки: `bbcbasic/` (с `mandel`, `lines`, `sys`, `deep`, `sound`), `python/`, `js/`, `lisp/`, `pascal/` (`graph.pas`: BGI), `forth/`, `wren/`, `perl/` (`modules.pl`: собствените модули на Perl), `tcl/`, `berry/`, `scheme/`, `asm/`, `java/` (`Stars`, `Bench`, `Oops`; класовете им се създават на компютър от `java/build.sh`) ([docs/languages.md](languages)).

## Игри (`/frankdev/games`)

Игра от един файл е тук като изходен код; по-голямата е като `.elf`, а изходният ѝ код е в `/frankdev/src/NAME`.

| | |
|---|---|
| `tetris.c` | Падащи блокчета в текстов режим: следваща фигура, нива, звук. Стрелките местят, Space пуска, P е пауза. |
| `snake.c` | Змията расте от ябълките и ускорява. Управлява се със стрелките. |
| `breakout.c` | Хилка, топка и цветни тухли с искри, при 320x240 с два буфера. Стрелките се държат натиснати, Space изстрелва топката. |
| `zopa.elf` | *Dangerous Dev in the Z0PA Factory*: платформена игра в духа на Dangerous Dave 2, две нива и бос; графиката, звуковите ефекти и музиката ѝ се създават от нейния C код при стартиране (`run zopa.elf`, `run zopa.elf music 0..9` за песните; изходният ѝ код е в `/frankdev/src/zopa`, където `run zopa.rsp` го компилира на платката). Стрелките – ходене, нагоре и надолу – прицелване, Space – скок, Ctrl – стрелба, Z – коленичене, R – презареждане, D на заглавния екран – демонстрация, F – честотата на кадрите. |
| `prince.elf` | Prince of Persia, цялата игра в цвят и със звук ([prince/](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md): SDLPoP, както го изпълнява frank-prince, компилиран с `fkcc` или на платката с `gcc @prince.gcc`; файловете му отиват в `/prince`). |
| `doom.elf` | DOOM със звуковите си ефекти и OPL музиката ([doom/](https://github.com/rh1tech/frank-dev/blob/main/examples/doom/README.md): doomgeneric, компилиран с `fkcc` или на платката с `gcc @doom.gcc`; WAD файлът отива в `/idtech1`). |

## Демонстрации (`/frankdev/demos`)

| | |
|---|---|
| `fire.c` | Огънят от демосцената, 320x240 в 256 цвята, около 80 кадъра в секунда. |
| `plasma.c` | Сбор от синусоиди с въртяща се палитра, 60 кадъра в секунда. |
| `stars.c` | Полет през 900 звезди при 640x480; управлява се със стрелките. |
| `clock.c` | Стрелков часовник от RTC на платката, с тиктакане. |
| `matrix.c` | Цифровият дъжд, на латиница, гръцки и кирилица. |
| `piano.c` | Две октави на клавиатурата, осем ноти едновременно, четири тембъра (F1-F4). |
| `road.c` | Състезателен път със завои и ивици, всеки ред от `fk_gfx_warp_h`. Наляво и надясно – управление. |
| `mode7.c` | Под в перспектива, който се върти, чрез `fk_gfx_span`. Стрелките местят и въртят. |
| `rotozoom.c` | Изображение, което се върти и мащабира (`fk_gfx_rotozoom`), Space: трепти като вода (`fk_gfx_warp_v`). |

## Lua (`/frankdev/lua`)

| | |
|---|---|
| `life.lua` | Играта „Живот“ на Конуей; Space: нов свят, G: оръдие за планери. |
| `weather.lua` | `run weather.lua London`: времето от wttr.in, през HTTPS. |

## Помощни програми (`/frankdev/utils`)

| | |
|---|---|
| `hexdump.c` | `run hexdump.c FILE`: файл в шестнадесетичен вид, екран по екран. |
| `grep.lua` | `lua grep.lua PATTERN FILE...`: съвпадащите редове, съвпадението е в цвят. |

## API, част по част (`/frankdev/examples`)

| | |
|---|---|
| `hello.c`, `hello.lua` | Библиотеката на C и Lua: printf, UTF-8, 64-битови числа, файлове, часовникът. |
| `fkdemo.c` | Текстовият екран и клавишите от `<fk.h>`. |
| `gfx.c`, `gfx.lua` | Всички графични режими един след друг (`run gfx.c auto`). |
| `devices.c` | Часовникът, геймпадовете, мишката, кратък звук, GPIO, PWM, I2C, SPI на разширителния конектор. |
| `net.c`, `net.lua` | Състояние на Wi-Fi, DNS, HTTP страница, TCP сокет на ръка. |
| `tape.c` | Фронтовете и тонът на касетъчния вход. |
| `music.c` | `run music.c SONG [EFFECT.wav]`: MP3, FLAC, WAV или MOD на заден план и ефект върху тях с панорама, скорост и повторение. |
| `media.lua` | `run media.lua PICTURE SONG [EFFECT.wav]`: изображение, музика и ефекти от Lua. |
| `threads.c` | Три нишки броят със свое темпо, докато main чака клавиш. |
| `json.c` | cJSON и tiny-regex-c, и двете са вградени. |
| `mandel.c`, `sieve.c` | Скорост с плаваща запетая и с цели числа (сравнете с версиите от `tools/fkcc -O2`). |
| `spin.c`, `loop.lua` | Цикъл, който никога не извиква фърмуера: Ctrl+C пак го спира. |
| `bad.c` | Грешка при компилиране, за панела със съобщения на IDE. |

## По-големи

`zxspectrum/`: емулаторът на ZX Spectrum 48K от FRANK OS, компилиран на платката от `zx.rsp` (Ctrl+F9 в IDE, в `/frankdev/src/zx`) или на компютър с `build.sh` (`/frankdev/games/zx.elf`).
