---
title: Приклади
source: 1c8742787f4c
---

Програми, які можна читати й запускати на платі, кожна — з повним сирцем.

| Програма | Що показує |
|---|---|
| [`hello.c`](dev/examples/hello-c) | Бібліотека C і Lua: printf, UTF-8, 64-бітні числа, файли, годинник. |
| [`fkdemo.c`](dev/examples/fkdemo-c) | Текстовий екран і клавіші `<fk.h>`. |
| [`gfx.c`](dev/examples/gfx-c) | Усі графічні режими по черзі. |
| [`gfx.lua`](dev/examples/gfx-lua) | Усі графічні режими по черзі, з Lua. |
| [`devices.c`](dev/examples/devices-c) | Годинник, геймпади, миша, звуковий сигнал, роз'єм розширення: GPIO, ШІМ, I2C, SPI. |
| [`net.c`](dev/examples/net-c) | Стан Wi-Fi, DNS, сторінка через HTTP, сокет TCP вручну. |
| [`threads.c`](dev/examples/threads-c) | Три потоки рахують кожен у своєму темпі, поки main чекає на клавішу. |
| [`music.c`](dev/examples/music-c) | MP3, FLAC, WAV або MOD у фоні, ефект поверх. |
| [`demos/fire.c`](dev/examples/demos-fire-c) | Вогонь з демосцени, 320x240 у 256 кольорах. |
| [`demos/plasma.c`](dev/examples/demos-plasma-c) | Складені синусоїди з обертанням палітри. |
| [`demos/stars.c`](dev/examples/demos-stars-c) | Політ крізь 900 зірок при 640x480. |
| [`demos/rotozoom.c`](dev/examples/demos-rotozoom-c) | Зображення обертається й масштабується, і йде брижами, як вода. |
| [`demos/mode7.c`](dev/examples/demos-mode7-c) | Підлога в перспективі, що обертається. |
| [`demos/road.c`](dev/examples/demos-road-c) | Гоночна дорога з поворотами й смугами. |
| [`games/tetris.c`](dev/examples/games-tetris-c) | Падаючі блоки в текстовому режимі, з рівнями й звуком. |
| [`games/snake.c`](dev/examples/games-snake-c) | Змійка росте на яблуках і прискорюється. |
| [`games/breakout.c`](dev/examples/games-breakout-c) | Ракетка, м'яч і кольорові цеглини при 320x240 на двох буферах. |
| [`lua/life.lua`](dev/examples/lua-life-lua) | «Життя» Конвея. |
| [`utils/hexdump.c`](dev/examples/utils-hexdump-c) | Файл у hex, по екрану за раз. |
| [`bbcbasic/mandel.bas`](dev/examples/bbcbasic-mandel-bas) | Множина Мандельброта на BBC BASIC. |

Усе тут працює на платі як є: Enter на файлі в менеджері,
`run FILE [args]` у командному рядку або Ctrl+F9 в IDE. Сирці C
компілюються на платі TinyCC за частки секунди; скрипти Lua працюють у Lua 5.4.
`tools/sdcard.sh` кладе їх усі в `sdcard/frankdev`, щоб скопіювати на картку
(`tools/card.sh` завантажує її).

## Інші мови (`/frankdev/<lang>`)

`hello`, `gfx` (графіка через API плати), `bench` (решето, за яким
порівнюються мови) і `error` (помилка, до якої переходить IDE) для кожної:
`bbcbasic/` (з `mandel`, `lines`, `sys`, `deep`, `sound`), `python/`,
`js/`, `lisp/`, `pascal/` (`graph.pas`: BGI), `forth/`, `wren/`, `perl/`
(`modules.pl`: власні модулі Perl), `tcl/`, `berry/`, `scheme/`, `asm/`,
`java/` (`Stars`, `Bench`, `Oops`; їхні класи робляться на ПК скриптом
`java/build.sh`) ([мови](dev/languages)).

## Ігри (`/frankdev/games`)

Гра з одного файлу лежить тут сирцем; велика — як `.elf`, із
сирцями в `/frankdev/src/NAME`.

| | |
|---|---|
| `tetris.c` | Падаючі блоки в текстовому режимі: наступна фігура, рівні, звук. Стрілки, Space — скинути, P — пауза. |
| `snake.c` | Змійка росте на яблуках і прискорюється. Стрілки керують. |
| `breakout.c` | Ракетка, м'яч і кольорові цеглини, з іскрами, при 320x240 на двох буферах. Утримувані стрілки, Space — запуск. |
| `zopa.elf` | *Dangerous Dev in the Z0PA Factory*: платформер у дусі Dangerous Dave 2, два рівні й бос, графіка, звукові ефекти й музика якого створюються його кодом на C під час старту (`run zopa.elf`, `run zopa.elf music 0..9` для мелодій; сирці в `/frankdev/src/zopa`, де `run zopa.rsp` компілює їх на платі). Стрілки — ходьба, вгору й униз — приціл, Space — стрибок, Ctrl — постріл, Z — присісти, R — перезарядка, D на заставці — демо, F — частота кадрів. |
| `prince.elf` | Prince of Persia, уся гра в кольорі зі звуком ([prince/](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md): SDLPoP у тому вигляді, в якому його запускає frank-prince, зібраний `fkcc` або на платі `gcc @prince.gcc`; його файли — в `/prince`). |
| `doom.elf` | DOOM зі звуковими ефектами й музикою OPL ([doom/](https://github.com/rh1tech/frank-dev/blob/main/examples/doom/README.md): doomgeneric, зібраний `fkcc` або на платі `gcc @doom.gcc`; WAD — у `/idtech1`). |

## Демо (`/frankdev/demos`)

| | |
|---|---|
| `fire.c` | Вогонь з демосцени, 320x240 у 256 кольорах, близько 80 кадрів на секунду. |
| `plasma.c` | Складені синусоїди з обертанням палітри, 60 кадрів на секунду. |
| `stars.c` | Політ крізь 900 зірок при 640x480; стрілки керують. |
| `clock.c` | Стрілковий годинник за RTC плати, з цоканням. |
| `matrix.c` | Цифровий дощ латиницею, грецькою й кирилицею. |
| `piano.c` | Дві октави на клавіатурі, вісім нот одночасно, чотири звуки (F1-F4). |
| `road.c` | Гоночна дорога з поворотами й смугами, кожен рядок — з `fk_gfx_warp_h`. Ліворуч і праворуч — кермо. |
| `mode7.c` | Підлога в перспективі, що обертається, через `fk_gfx_span`. Стрілки — рух і поворот. |
| `rotozoom.c` | Зображення обертається й масштабується (`fk_gfx_rotozoom`), Space — брижі, як на воді (`fk_gfx_warp_v`). |

## Lua (`/frankdev/lua`)

| | |
|---|---|
| `life.lua` | «Життя» Конвея; Space — новий світ, G — планерна рушниця. |
| `weather.lua` | `run weather.lua London`: погода з wttr.in через HTTPS. |

## Утиліти (`/frankdev/utils`)

| | |
|---|---|
| `hexdump.c` | `run hexdump.c FILE`: файл у hex, по екрану за раз. |
| `grep.lua` | `lua grep.lua PATTERN FILE...`: рядки, що збігаються, збіг — кольором. |

## API частинами (`/frankdev/examples`)

| | |
|---|---|
| `hello.c`, `hello.lua` | Бібліотека C і Lua: printf, UTF-8, 64-бітні числа, файли, годинник. |
| `fkdemo.c` | Текстовий екран і клавіші `<fk.h>`. |
| `gfx.c`, `gfx.lua` | Усі графічні режими по черзі (`run gfx.c auto`). |
| `devices.c` | Годинник, геймпади, миша, звуковий сигнал, GPIO, ШІМ, I2C, SPI роз'єму розширення. |
| `net.c`, `net.lua` | Стан Wi-Fi, DNS, сторінка через HTTP, сокет TCP вручну. |
| `tape.c` | Фронти й тон магнітофонного входу. |
| `music.c` | `run music.c SONG [EFFECT.wav]`: MP3, FLAC, WAV або MOD у фоні, ефект поверх з панорамою, швидкістю й повтором. |
| `media.lua` | `run media.lua PICTURE SONG [EFFECT.wav]`: зображення, музика й ефекти з Lua. |
| `threads.c` | Три потоки рахують кожен у своєму темпі, поки main чекає на клавішу. |
| `json.c` | cJSON і tiny-regex-c, обидва вбудовані. |
| `mandel.c`, `sieve.c` | Швидкість обчислень з рухомою комою й цілих (порівняйте зі збірками `tools/fkcc -O2`). |
| `spin.c`, `loop.lua` | Цикл, який жодного разу не звертається до прошивки: Ctrl+C однаково його зупиняє. |
| `bad.c` | Помилка компіляції, для панелі Messages в IDE. |

## Більші

`zxspectrum/`: емулятор ZX Spectrum 48K з FRANK OS, що збирається на платі з
`zx.rsp` (Ctrl+F9 в IDE, у `/frankdev/src/zx`) або на ПК скриптом `build.sh`
(`/frankdev/games/zx.elf`).
