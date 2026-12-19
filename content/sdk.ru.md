---
title: SDK (MURR)
description: MURR (frank-sdk) — общая основа прошивок для RP2040/RP2350: платы, платформа, драйверы, стенд.
source: bf20b478e0c3
---

Внутри дерева он по-прежнему называется frank-sdk: путь подмодуля, CMake, C API,
серверы MCP и документация сохраняют это имя.

Общая основа прошивок для RP2040/RP2350 для плат FRANK, Murmulator, Olimex,
Waveshare, Adafruit и других: описания плат, платформа (тактирование, PSRAM,
куча, консоль, перезагрузка и восстановление после зависаний), драйверы,
примеры, с трудом добытые уроки всего парка плат и серверы MCP, которые
собирают, прошивают и проверяют прошивки на стенде.

| Цель | Плата | Видео | Звук | Ввод |
|---|---|---|---|---|
| `M2` | FRANK M2 / раскладка Murmulator 2.0 (FRANK, PGA, MegaFRANK, miniFRANK) | HDMI (HSTX или PIO), VGA, композитный | I2S, ШИМ, HDMI | USB, PS/2, NES |
| `M1` | Murmulator 1.x + Pico 2 («M1P2») | HDMI (PIO) | I2S, ШИМ, HDMI | USB, PS/2, NES |
| `NA` + `SL` | FRANK Next ревизии A (1.xx), ведущий + ведомый (раньше `NX`) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (хаб) |
| `NB` + `SB` | FRANK Next ревизии B (2.xx), ведущий + ведомый; ни одна плата ещё не собрана (связь ведомого разведена зеркально: обратная раскладка drivers/link) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (хаб) |
| `FZ` | FRANK Z0 | HDMI (HSTX) | TLV320 (I2S), PCM5122 DAC HAT, HDMI | PIO-USB |
| `FN` | FRANK Nano | HDMI (HSTX) | HDMI | PIO-USB |
| `Z0` | Waveshare RP2350-PiZero | HDMI (PIO) | PCM5122 DAC HAT, модуль I2S, ШИМ, HDMI | USB / PIO-USB (PS/2, когда не PIO-USB), NES |
| `DV` | Pimoroni Pico DV Demo Base + Pico Plus 2 (DVp2, стендовая плата pico-amiga) | HDMI (PIO) | I2S (PCM5100A), ШИМ, HDMI | USB, PS/2 |
| `PC` | Olimex PICO-PC + Pico 2 | HDMI (HSTX), VGA | ШИМ, HDMI | USB, PS/2, NES |
| `TW` | UKTailwind Pico Computer 3 — **нестабильна** (не работает на 504 МГц; cmake отказывается от неё без `-DFRANK_ALLOW_UNSTABLE=ON`) | HDMI (HSTX) | PCM5102A (I2S), HDMI | USB (хаб); PS/2, NES на её разъёме ввода-вывода |
| `OL` | Olimex RP2350pc (свой RP2350B; не носитель PICO-PC) | HDMI (HSTX, свой порядок пар) | ES8311 (I2S), HDMI | USB (хаб) |
| `AF` | Adafruit Fruit Jam (здесь ещё не запускалась) | HDMI (HSTX) | TLV320 (I2S), HDMI | PIO-USB |
| `GA`, `GB`, `XT` | любая плата из набора, определяемая во время работы (образы frank-test; XT = xt8086, без консоли) | как у прошивки | как у прошивки | как у прошивки |
| `M1P1`, `M2P1`, `PCP1`, `Z0P1` | те же носители (Murmulator 1.x, 2.0, Olimex PICO-PC, Waveshare RP2040-PiZero) с Pico на RP2040; запуск в работе, здесь ещё не запускались ([видео RP2040](sdk/rp2040-video)) | HDMI, DVI (PIO); VGA (кроме Z0P1); композитный (M1P1, M2P1) | в работе | в работе |
| `HOST` | компьютер (SDL2): `cmake -S host -DAPP_DIR=...` | окно | SDL | клавиатура, мышь |

Каждый выход HDMI передаёт звук (острова данных) или работает как DVI
(`frank_video_set_dvi`); плата с выводами HSTX может работать и через PIO
(`-DFRANK_HDMI_BACKEND=pio`). Любая плата с HDMI может взять
`-DFRANK_HDMI_BACKEND=lut`: PIO HDMI по таблицам (развёртка pico-amiga), который
выполняет весь каталог режимов, окно и форматы строк драйвера HSTX на выводах
PIO, а прошивка прокачивает построитель строк на видеоядре (`frank_video_pump()`);
его SRAM задаётся тремя параметрами ([сборка](sdk/building)). Любая плата с HDMI
может взять `-DFRANK_HDMI_BACKEND=murm`: простой DVI по PIO из murm386 (без
островов данных, преамбул и защитных интервалов) для старых мониторов DVI,
которые теряют два других; без звука по HDMI. `boards/unverified/` — для платы,
чьи источники противоречат друг другу, пока прогон на стенде не решит вопрос.

`boards/fleet/` — сторона времени выполнения: каждая плата, которую может
определить frank-test (14 и запасная), её полная карта выводов, возможности и
сигнатура выводов, сгенерированные в таблицу C `frank_fleet` и сверенные
вывод за выводом с целью сборки, под которой каждая работает ([парк плат](sdk/fleet)).

Выводы описаны только в [`boards/*.yaml`](https://github.com/rh1tech/murr/tree/main/boards);
`tools/gen_boards.py` проверяет их (ни один вывод дважды, каждый PIO внутри
одного окна GPIO, две половины пары на одной частоте) и генерирует заголовки
плат, [таблицы выводов](sdk/boards) и данные для MCP.

## Как пользоваться

- Новая прошивка: [новая прошивка](sdk/new-firmware)
- Стенд: [стенд](sdk/bench)
- Прежде чем что-либо отлаживать: [подводные камни](sdk/gotchas)
- Библиотеки и параметры сборки: [сборка](sdk/building)
- Откуда взялся каждый файл: [происхождение](sdk/provenance)
- Вся документация: [ниже](#документация)

## MCP

```
cd mcp && python3 -m venv .venv && .venv/bin/pip install -e ".[test]"
```

- `frank-docs` (только чтение): платы, выводы, C API, примеры, подводные камни, протокол консоли.
- `frank-dev`: состояние стенда, сборка, проверка ELF, прошивка, консоль, захват кадров и звука, новая прошивка.

## Библиотеки

| Библиотека | Заголовок | Что |
|---|---|---|
| `frank_platform` | `frank/platform.h` | тактирование, PSRAM, куча, консоль, перезагрузка, восстановление после зависаний (компонуется всегда) |
| `frank_video` | `frank/video.h` | 320x240 8 бит на HDMI (HSTX/PIO), VGA или композитный; звук по HDMI; на HSTX каталог режимов (720x576@50, 800x600), окно и строки в собственном формате прошивки |
| `frank_audio` | `frank/audio.h` | I2S (+TLV320), ШИМ, HDMI: один кольцевой буфер |
| `frank_storage` | `frank/storage.h`, `frank/launch.h` | microSD по SPI (высокая скорость) или SDIO, FatFs R0.16; USB-флешка как том `1:` (`FRANK_USB_MSC`); запуск прошивок UF2 с карты (`LAUNCHER_KB`) |
| `frank_input` | `frank/input.h` | USB host (родной или PIO-USB), PS/2, геймпады NES |
| `frank_link` | `frank/link.h` | связь ведущего и ведомого у Next |

## Благодарности

SDK и USB
- **Raspberry Pi Ltd**: [Pico SDK](https://github.com/raspberrypi/pico-sdk);
  скрипт компоновщика `ld/memmap_frank.ld` построен на его `memmap_default.ld`
- **Ha Thach и участники TinyUSB**: [TinyUSB](https://github.com/hathach/tinyusb)
  0.21.0, в том виде, в каком его включает pico-speccy, с его исправлениями
- **sekigon-gonnoc**: [Pico-PIO-USB](https://github.com/sekigon-gonnoc/Pico-PIO-USB)
- **Ryan Wendland**: драйвер хоста XInput из [usb64](https://github.com/Ryzee119/usb64)
- **Fruit-Bat**: разборщик дескрипторов отчётов HID (`hid_ri`, `hid_rip`)
- **drewpo28**: HidPadLayout из pico-speccy, основа декодера дескрипторов
  USB-геймпадов (`hid_pad_layout`)

Видео
- **fliperama86**: pico_hdmi, основа драйвера HDMI на HSTX
- **Miroslav Nemecek (Panda38)**: DispHSTX из
  [PicoLibSDK](https://github.com/Panda381/PicoLibSDK), VGA через HSTX
- **DnCraptor**: простой DVI по PIO из [murm386](https://github.com/DnCraptor/murm386)
  (`drivers/video/murm`) и подход к DVI в остальных драйверах HDMI
- **Проект Murmulator**: vga-nextgen, устройство драйвера VGA на PIO; таблицы
  скан-кодов библиотеки клавиатуры PS/2

Накопители и память
- **ChaN**: [FatFs](http://elm-chan.org/fsw/ff/) R0.16
- **Rabbit Hole Computing**: SDIO_RP2350, драйвер карты по SDIO
- **Elehobica**: драйвер карты SD по SPI
- **Doug Lea**: dlmalloc 2.8.6
- **xrip**: flash-config из pico-386 (тайминги флеш-памяти и запись Quad Enable);
  вместе с DnCraptor — способ pico-launcher запускать UF2 с карты

Ввод
- **shuichitakano и fhoedemakers**: драйвер геймпадов NES/SNES из
  [pico-infonesPlus](https://github.com/fhoedemakers/pico-infonesPlus)

MURR
- **Михаил Матвеев** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): SDK, файлы
  плат и таблица парка, платформа, интеграция драйверов, примеры и серверы MCP;
  собрано из прошивок FRANK (frank-dos, frank-ecat, frank-quake2, frank-diablo,
  frank-blood, frank-duke3d, frank-war2, frank-test и других). Откуда взялся
  каждый файл, сказано в [происхождении](sdk/provenance).

## Лицензия

MIT, см. [LICENSE](https://github.com/rh1tech/murr/blob/main/LICENSE). Сторонний код сохраняет свою лицензию (она там указана).

## Документация

| Страница | Что |
|---|---|
| [Новая прошивка](sdk/new-firmware) | новая прошивка из шаблона, устройство `main()` |
| [Сборка](sdk/building) | библиотеки, параметры сборки, сборка для компьютера |
| [Стенд](sdk/bench) | прошивка, консоль, проверка изображения и звука, восстановление |
| [Цели сборки](sdk/boards) | по странице на цель: выводы, тактирование, консоль, план PIO (генерируется) |
| [Парк плат](sdk/fleet) | описания плат frank-test во время работы и цель, под которой работает каждая (генерируется) |
| [Подводные камни](sdk/gotchas) | уроки парка плат: симптом, причина, решение |
| [Происхождение](sdk/provenance) | откуда взялся каждый файл, что было влито, что проверено на железе |
| [inventory.md](https://github.com/rh1tech/murr/blob/main/docs/inventory.md) | расхождения между копиями в парке (`tools/inventory.py`) |
| [Аудит лицензий](sdk/licence-audit) | происхождение и лицензия каждого драйвера |
| [migrations/frank-test.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/frank-test.md) | перевод frank-test на frank-sdk: план |
| [migrations/video-v2.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/video-v2.md) | видеодрайвер, расширенный для эмуляторов PAL (pico-amiga, pico-speccy): режимы, окно, строки; план и его этапы |
| [migrations/pico-amiga-drivers.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/pico-amiga-drivers.md) | остальные драйверы относительно pico-amiga и pico-speccy: решения владельца, что расширять |

C API описан в заголовках: `platform/include/frank/*.h`,
`drivers/*/include/frank/*.h` (MCP frank-docs выдаёт их командой `api`).
