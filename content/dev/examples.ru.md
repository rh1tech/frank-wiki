---
title: Примеры
source: 1c8742787f4c
---

Программы, которые можно читать и запускать на плате, каждая — с полным исходником.

| Программа | Что показывает |
|---|---|
| [`hello.c`](dev/examples/hello-c) | Библиотека C и Lua: printf, UTF-8, 64-битные числа, файлы, часы. |
| [`fkdemo.c`](dev/examples/fkdemo-c) | Текстовый экран и клавиши `<fk.h>`. |
| [`gfx.c`](dev/examples/gfx-c) | Все графические режимы по очереди. |
| [`gfx.lua`](dev/examples/gfx-lua) | Все графические режимы по очереди, из Lua. |
| [`devices.c`](dev/examples/devices-c) | Часы, геймпады, мышь, звуковой сигнал, разъём расширения: GPIO, ШИМ, I2C, SPI. |
| [`net.c`](dev/examples/net-c) | Состояние Wi-Fi, DNS, страница по HTTP, сокет TCP вручную. |
| [`threads.c`](dev/examples/threads-c) | Три потока считают каждый в своём темпе, пока main ждёт клавишу. |
| [`music.c`](dev/examples/music-c) | MP3, FLAC, WAV или MOD в фоне, эффект поверх. |
| [`demos/fire.c`](dev/examples/demos-fire-c) | Огонь из демосцены, 320x240 в 256 цветах. |
| [`demos/plasma.c`](dev/examples/demos-plasma-c) | Сложенные синусоиды с вращением палитры. |
| [`demos/stars.c`](dev/examples/demos-stars-c) | Полёт сквозь 900 звёзд при 640x480. |
| [`demos/rotozoom.c`](dev/examples/demos-rotozoom-c) | Картинка поворачивается и масштабируется, и идёт рябью, как вода. |
| [`demos/mode7.c`](dev/examples/demos-mode7-c) | Пол в перспективе, который поворачивается. |
| [`demos/road.c`](dev/examples/demos-road-c) | Гоночная дорога с поворотами и полосами. |
| [`games/tetris.c`](dev/examples/games-tetris-c) | Падающие блоки в текстовом режиме, с уровнями и звуком. |
| [`games/snake.c`](dev/examples/games-snake-c) | Змейка растёт на яблоках и ускоряется. |
| [`games/breakout.c`](dev/examples/games-breakout-c) | Ракетка, мяч и цветные кирпичи при 320x240 на двух буферах. |
| [`lua/life.lua`](dev/examples/lua-life-lua) | «Жизнь» Конвея. |
| [`utils/hexdump.c`](dev/examples/utils-hexdump-c) | Файл в hex, по экрану за раз. |
| [`bbcbasic/mandel.bas`](dev/examples/bbcbasic-mandel-bas) | Множество Мандельброта на BBC BASIC. |

Всё здесь работает на плате как есть: Enter на файле в менеджере,
`run FILE [args]` в командной строке или Ctrl+F9 в IDE. Исходники C
компилируются на плате TinyCC за доли секунды; скрипты Lua работают в Lua 5.4.
`tools/sdcard.sh` кладёт их все в `sdcard/frankdev`, чтобы скопировать на карту
(`tools/card.sh` загружает её).

## Другие языки (`/frankdev/<lang>`)

`hello`, `gfx` (графика через API платы), `bench` (решето, по которому
сравниваются языки) и `error` (ошибка, к которой переходит IDE) для каждого:
`bbcbasic/` (с `mandel`, `lines`, `sys`, `deep`, `sound`), `python/`,
`js/`, `lisp/`, `pascal/` (`graph.pas`: BGI), `forth/`, `wren/`, `perl/`
(`modules.pl`: собственные модули Perl), `tcl/`, `berry/`, `scheme/`, `asm/`,
`java/` (`Stars`, `Bench`, `Oops`; их классы делаются на ПК скриптом
`java/build.sh`) ([языки](dev/languages)).

## Игры (`/frankdev/games`)

Игра из одного файла лежит здесь исходником; большая — как `.elf`, с
исходниками в `/frankdev/src/NAME`.

| | |
|---|---|
| `tetris.c` | Падающие блоки в текстовом режиме: следующая фигура, уровни, звук. Стрелки, Space — сбросить, P — пауза. |
| `snake.c` | Змейка растёт на яблоках и ускоряется. Стрелки управляют. |
| `breakout.c` | Ракетка, мяч и цветные кирпичи, с искрами, при 320x240 на двух буферах. Удерживаемые стрелки, Space — запуск. |
| `zopa.elf` | *Dangerous Dev in the Z0PA Factory*: платформер в духе Dangerous Dave 2, два уровня и босс, графика, звуковые эффекты и музыка которого создаются его кодом на C при старте (`run zopa.elf`, `run zopa.elf music 0..9` для мелодий; исходники в `/frankdev/src/zopa`, где `run zopa.rsp` компилирует их на плате). Стрелки — ходьба, вверх и вниз — прицел, Space — прыжок, Ctrl — выстрел, Z — присесть, R — перезарядка, D на заставке — демо, F — частота кадров. |
| `prince.elf` | Prince of Persia, вся игра в цвете со звуком ([prince/](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md): SDLPoP в том виде, в каком его запускает frank-prince, собранный `fkcc` или на плате `gcc @prince.gcc`; его файлы — в `/prince`). |
| `doom.elf` | DOOM со звуковыми эффектами и музыкой OPL ([doom/](https://github.com/rh1tech/frank-dev/blob/main/examples/doom/README.md): doomgeneric, собранный `fkcc` или на плате `gcc @doom.gcc`; WAD — в `/idtech1`). |

## Демо (`/frankdev/demos`)

| | |
|---|---|
| `fire.c` | Огонь из демосцены, 320x240 в 256 цветах, около 80 кадров в секунду. |
| `plasma.c` | Сложенные синусоиды с вращением палитры, 60 кадров в секунду. |
| `stars.c` | Полёт сквозь 900 звёзд при 640x480; стрелки управляют. |
| `clock.c` | Стрелочные часы по RTC платы, с тиканьем. |
| `matrix.c` | Цифровой дождь латиницей, греческим и кириллицей. |
| `piano.c` | Две октавы на клавиатуре, восемь нот одновременно, четыре звука (F1-F4). |
| `road.c` | Гоночная дорога с поворотами и полосами, каждая строка — из `fk_gfx_warp_h`. Влево и вправо — руль. |
| `mode7.c` | Пол в перспективе, который поворачивается, через `fk_gfx_span`. Стрелки — движение и поворот. |
| `rotozoom.c` | Картинка поворачивается и масштабируется (`fk_gfx_rotozoom`), Space — рябь, как на воде (`fk_gfx_warp_v`). |

## Lua (`/frankdev/lua`)

| | |
|---|---|
| `life.lua` | «Жизнь» Конвея; Space — новый мир, G — планерное ружьё. |
| `weather.lua` | `run weather.lua London`: погода с wttr.in по HTTPS. |

## Утилиты (`/frankdev/utils`)

| | |
|---|---|
| `hexdump.c` | `run hexdump.c FILE`: файл в hex, по экрану за раз. |
| `grep.lua` | `lua grep.lua PATTERN FILE...`: совпадающие строки, совпадение — цветом. |

## API по частям (`/frankdev/examples`)

| | |
|---|---|
| `hello.c`, `hello.lua` | Библиотека C и Lua: printf, UTF-8, 64-битные числа, файлы, часы. |
| `fkdemo.c` | Текстовый экран и клавиши `<fk.h>`. |
| `gfx.c`, `gfx.lua` | Все графические режимы по очереди (`run gfx.c auto`). |
| `devices.c` | Часы, геймпады, мышь, звуковой сигнал, GPIO, ШИМ, I2C, SPI разъёма расширения. |
| `net.c`, `net.lua` | Состояние Wi-Fi, DNS, страница по HTTP, сокет TCP вручную. |
| `tape.c` | Фронты и тон магнитофонного входа. |
| `music.c` | `run music.c SONG [EFFECT.wav]`: MP3, FLAC, WAV или MOD в фоне, эффект поверх с панорамой, скоростью и повтором. |
| `media.lua` | `run media.lua PICTURE SONG [EFFECT.wav]`: картинка, музыка и эффекты из Lua. |
| `threads.c` | Три потока считают каждый в своём темпе, пока main ждёт клавишу. |
| `json.c` | cJSON и tiny-regex-c, оба встроены. |
| `mandel.c`, `sieve.c` | Скорость вычислений с плавающей точкой и целых (сравните со сборками `tools/fkcc -O2`). |
| `spin.c`, `loop.lua` | Цикл, который ни разу не обращается к прошивке: Ctrl+C всё равно его останавливает. |
| `bad.c` | Ошибка компиляции, для панели Messages в IDE. |

## Крупнее

`zxspectrum/`: эмулятор ZX Spectrum 48K из FRANK OS, собираемый на плате из
`zx.rsp` (Ctrl+F9 в IDE, в `/frankdev/src/zx`) или на ПК скриптом `build.sh`
(`/frankdev/games/zx.elf`).
