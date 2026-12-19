---
title: Прыклады
source: 1c8742787f4c
---

Праграмы, якія можна чытаць і запускаць на плаце, кожная — з поўным зыходнікам.

| Праграма | Што паказвае |
|---|---|
| [`hello.c`](dev/examples/hello-c) | Бібліятэка C і Lua: printf, UTF-8, 64-бітныя лікі, файлы, гадзіннік. |
| [`fkdemo.c`](dev/examples/fkdemo-c) | Тэкставы экран і клавішы `<fk.h>`. |
| [`gfx.c`](dev/examples/gfx-c) | Усе графічныя рэжымы па чарзе. |
| [`gfx.lua`](dev/examples/gfx-lua) | Усе графічныя рэжымы па чарзе, з Lua. |
| [`devices.c`](dev/examples/devices-c) | Гадзіннік, геймпады, мыш, гукавы сігнал, раз'ём пашырэння: GPIO, ШІМ, I2C, SPI. |
| [`net.c`](dev/examples/net-c) | Стан Wi-Fi, DNS, старонка па HTTP, сокет TCP уручную. |
| [`threads.c`](dev/examples/threads-c) | Тры патокі лічаць кожны ў сваім тэмпе, пакуль main чакае клавішу. |
| [`music.c`](dev/examples/music-c) | MP3, FLAC, WAV або MOD у фоне, эфект паверх. |
| [`demos/fire.c`](dev/examples/demos-fire-c) | Агонь з дэмасцэны, 320x240 у 256 колерах. |
| [`demos/plasma.c`](dev/examples/demos-plasma-c) | Складзеныя сінусоіды з кручэннем палітры. |
| [`demos/stars.c`](dev/examples/demos-stars-c) | Палёт скрозь 900 зорак пры 640x480. |
| [`demos/rotozoom.c`](dev/examples/demos-rotozoom-c) | Выява круціцца і маштабуецца, і ідзе рабізнай, як вада. |
| [`demos/mode7.c`](dev/examples/demos-mode7-c) | Падлога ў перспектыве, якая круціцца. |
| [`demos/road.c`](dev/examples/demos-road-c) | Гоначная дарога з паваротамі і палосамі. |
| [`games/tetris.c`](dev/examples/games-tetris-c) | Падаючыя блокі ў тэкставым рэжыме, з узроўнямі і гукам. |
| [`games/snake.c`](dev/examples/games-snake-c) | Змейка расце на яблыках і паскараецца. |
| [`games/breakout.c`](dev/examples/games-breakout-c) | Ракетка, мяч і каляровыя цагліны пры 320x240 на двух буферах. |
| [`lua/life.lua`](dev/examples/lua-life-lua) | «Жыццё» Конуэя. |
| [`utils/hexdump.c`](dev/examples/utils-hexdump-c) | Файл у hex, па экране за раз. |
| [`bbcbasic/mandel.bas`](dev/examples/bbcbasic-mandel-bas) | Мноства Мандэльброта на BBC BASIC. |

Усё тут працуе на плаце як ёсць: Enter на файле ў менеджары,
`run FILE [args]` у камандным радку або Ctrl+F9 у IDE. Зыходнікі C
кампілююцца на плаце TinyCC за долі секунды; скрыпты Lua працуюць у Lua 5.4.
`tools/sdcard.sh` кладзе іх усе ў `sdcard/frankdev`, каб скапіяваць на карту
(`tools/card.sh` загружае яе).

## Іншыя мовы (`/frankdev/<lang>`)

`hello`, `gfx` (графіка праз API платы), `bench` (рэшата, па якім
параўноўваюцца мовы) і `error` (памылка, да якой пераходзіць IDE) для кожнай:
`bbcbasic/` (з `mandel`, `lines`, `sys`, `deep`, `sound`), `python/`,
`js/`, `lisp/`, `pascal/` (`graph.pas`: BGI), `forth/`, `wren/`, `perl/`
(`modules.pl`: уласныя модулі Perl), `tcl/`, `berry/`, `scheme/`, `asm/`,
`java/` (`Stars`, `Bench`, `Oops`; іх класы робяцца на ПК скрыптам
`java/build.sh`) ([мовы](dev/languages)).

## Гульні (`/frankdev/games`)

Гульня з аднаго файла ляжыць тут зыходнікам; вялікая — як `.elf`, з
зыходнікамі ў `/frankdev/src/NAME`.

| | |
|---|---|
| `tetris.c` | Падаючыя блокі ў тэкставым рэжыме: наступная фігура, узроўні, гук. Стрэлкі, Space — скінуць, P — паўза. |
| `snake.c` | Змейка расце на яблыках і паскараецца. Стрэлкі кіруюць. |
| `breakout.c` | Ракетка, мяч і каляровыя цагліны, з іскрамі, пры 320x240 на двух буферах. Утрымліваныя стрэлкі, Space — запуск. |
| `zopa.elf` | *Dangerous Dev in the Z0PA Factory*: платформер у духу Dangerous Dave 2, два ўзроўні і бос, графіка, гукавыя эфекты і музыка якога ствараюцца яго кодам на C пры старце (`run zopa.elf`, `run zopa.elf music 0..9` для мелодый; зыходнікі ў `/frankdev/src/zopa`, дзе `run zopa.rsp` кампілюе іх на плаце). Стрэлкі — хада, уверх і ўніз — прыцэл, Space — скачок, Ctrl — стрэл, Z — прысесці, R — перазарадка, D на застаўцы — дэма, F — частата кадраў. |
| `prince.elf` | Prince of Persia, уся гульня ў колеры з гукам ([prince/](https://github.com/rh1tech/frank-dev/blob/main/examples/prince/README.md): SDLPoP у тым выглядзе, у якім яго запускае frank-prince, сабраны `fkcc` або на плаце `gcc @prince.gcc`; яго файлы — у `/prince`). |
| `doom.elf` | DOOM з гукавымі эфектамі і музыкай OPL ([doom/](https://github.com/rh1tech/frank-dev/blob/main/examples/doom/README.md): doomgeneric, сабраны `fkcc` або на плаце `gcc @doom.gcc`; WAD — у `/idtech1`). |

## Дэма (`/frankdev/demos`)

| | |
|---|---|
| `fire.c` | Агонь з дэмасцэны, 320x240 у 256 колерах, каля 80 кадраў у секунду. |
| `plasma.c` | Складзеныя сінусоіды з кручэннем палітры, 60 кадраў у секунду. |
| `stars.c` | Палёт скрозь 900 зорак пры 640x480; стрэлкі кіруюць. |
| `clock.c` | Стрэлачны гадзіннік па RTC платы, з тіканнем. |
| `matrix.c` | Лічбавы дождж лацінкай, грэчаскай і кірыліцай. |
| `piano.c` | Дзве актавы на клавіятуры, восем нот адначасова, чатыры гукі (F1-F4). |
| `road.c` | Гоначная дарога з паваротамі і палосамі, кожны радок — з `fk_gfx_warp_h`. Улева і ўправа — руль. |
| `mode7.c` | Падлога ў перспектыве, якая круціцца, праз `fk_gfx_span`. Стрэлкі — рух і паварот. |
| `rotozoom.c` | Выява круціцца і маштабуецца (`fk_gfx_rotozoom`), Space — рабізна, як на вадзе (`fk_gfx_warp_v`). |

## Lua (`/frankdev/lua`)

| | |
|---|---|
| `life.lua` | «Жыццё» Конуэя; Space — новы свет, G — планёрная стрэльба. |
| `weather.lua` | `run weather.lua London`: надвор'е з wttr.in па HTTPS. |

## Утыліты (`/frankdev/utils`)

| | |
|---|---|
| `hexdump.c` | `run hexdump.c FILE`: файл у hex, па экране за раз. |
| `grep.lua` | `lua grep.lua PATTERN FILE...`: радкі, якія супадаюць, супадзенне — колерам. |

## API па частках (`/frankdev/examples`)

| | |
|---|---|
| `hello.c`, `hello.lua` | Бібліятэка C і Lua: printf, UTF-8, 64-бітныя лікі, файлы, гадзіннік. |
| `fkdemo.c` | Тэкставы экран і клавішы `<fk.h>`. |
| `gfx.c`, `gfx.lua` | Усе графічныя рэжымы па чарзе (`run gfx.c auto`). |
| `devices.c` | Гадзіннік, геймпады, мыш, гукавы сігнал, GPIO, ШІМ, I2C, SPI раз'ёму пашырэння. |
| `net.c`, `net.lua` | Стан Wi-Fi, DNS, старонка па HTTP, сокет TCP уручную. |
| `tape.c` | Франты і тон магнітафоннага ўваходу. |
| `music.c` | `run music.c SONG [EFFECT.wav]`: MP3, FLAC, WAV або MOD у фоне, эфект паверх з панарамай, хуткасцю і паўторам. |
| `media.lua` | `run media.lua PICTURE SONG [EFFECT.wav]`: выява, музыка і эфекты з Lua. |
| `threads.c` | Тры патокі лічаць кожны ў сваім тэмпе, пакуль main чакае клавішу. |
| `json.c` | cJSON і tiny-regex-c, абодва ўбудаваныя. |
| `mandel.c`, `sieve.c` | Хуткасць вылічэнняў з плаваючай коскай і цэлых (параўнайце са зборкамі `tools/fkcc -O2`). |
| `spin.c`, `loop.lua` | Цыкл, які ні разу не звяртаецца да прашыўкі: Ctrl+C усё роўна яго спыняе. |
| `bad.c` | Памылка кампіляцыі, для панэлі Messages у IDE. |

## Большае

`zxspectrum/`: эмулятар ZX Spectrum 48K з FRANK OS, які збіраецца на плаце з
`zx.rsp` (Ctrl+F9 у IDE, у `/frankdev/src/zx`) або на ПК скрыптам `build.sh`
(`/frankdev/games/zx.elf`).
