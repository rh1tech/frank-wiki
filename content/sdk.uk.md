---
title: SDK (MURR)
description: MURR (frank-sdk) — спільна основа прошивок для RP2040/RP2350: плати, платформа, драйвери, стенд.
source: bf20b478e0c3
---

Усередині дерева він і далі називається frank-sdk: шлях підмодуля, CMake, C API,
сервери MCP і документація зберігають цю назву.

Спільна основа прошивок для RP2040/RP2350 для плат FRANK, Murmulator, Olimex,
Waveshare, Adafruit та інших: описи плат, платформа (тактування, PSRAM,
купа, консоль, перезавантаження й відновлення після зависань), драйвери,
приклади, важко здобуті уроки всього парку плат і сервери MCP, які
збирають, прошивають і перевіряють прошивки на стенді.

| Ціль | Плата | Відео | Звук | Введення |
|---|---|---|---|---|
| `M2` | FRANK M2 / розкладка Murmulator 2.0 (FRANK, PGA, MegaFRANK, miniFRANK) | HDMI (HSTX або PIO), VGA, композитний | I2S, ШІМ, HDMI | USB, PS/2, NES |
| `M1` | Murmulator 1.x + Pico 2 («M1P2») | HDMI (PIO) | I2S, ШІМ, HDMI | USB, PS/2, NES |
| `NA` + `SL` | FRANK Next ревізії A (1.xx), ведучий + ведений (раніше `NX`) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (хаб) |
| `NB` + `SB` | FRANK Next ревізії B (2.xx), ведучий + ведений; жодної плати ще не зібрано (зв'язок веденого розведено дзеркально: зворотна розкладка drivers/link) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (хаб) |
| `FZ` | FRANK Z0 | HDMI (HSTX) | TLV320 (I2S), PCM5122 DAC HAT, HDMI | PIO-USB |
| `FN` | FRANK Nano | HDMI (HSTX) | HDMI | PIO-USB |
| `Z0` | Waveshare RP2350-PiZero | HDMI (PIO) | PCM5122 DAC HAT, модуль I2S, ШІМ, HDMI | USB / PIO-USB (PS/2, коли не PIO-USB), NES |
| `DV` | Pimoroni Pico DV Demo Base + Pico Plus 2 (DVp2, стендова плата pico-amiga) | HDMI (PIO) | I2S (PCM5100A), ШІМ, HDMI | USB, PS/2 |
| `PC` | Olimex PICO-PC + Pico 2 | HDMI (HSTX), VGA | ШІМ, HDMI | USB, PS/2, NES |
| `TW` | UKTailwind Pico Computer 3 — **нестабільна** (не працює на 504 МГц; cmake відмовляється від неї без `-DFRANK_ALLOW_UNSTABLE=ON`) | HDMI (HSTX) | PCM5102A (I2S), HDMI | USB (хаб); PS/2, NES на її роз'ємі введення-виведення |
| `OL` | Olimex RP2350pc (власний RP2350B; не носій PICO-PC) | HDMI (HSTX, власний порядок пар) | ES8311 (I2S), HDMI | USB (хаб) |
| `AF` | Adafruit Fruit Jam (тут ще не запускалася) | HDMI (HSTX) | TLV320 (I2S), HDMI | PIO-USB |
| `GA`, `GB`, `XT` | будь-яка плата з набору, що визначається під час роботи (образи frank-test; XT = xt8086, без консолі) | як у прошивки | як у прошивки | як у прошивки |
| `M1P1`, `M2P1`, `PCP1`, `Z0P1` | ті самі носії (Murmulator 1.x, 2.0, Olimex PICO-PC, Waveshare RP2040-PiZero) з Pico на RP2040; запуск у роботі, тут ще не запускалися ([відео RP2040](sdk/rp2040-video)) | HDMI, DVI (PIO); VGA (крім Z0P1); композитний (M1P1, M2P1) | у роботі | у роботі |
| `HOST` | комп'ютер (SDL2): `cmake -S host -DAPP_DIR=...` | вікно | SDL | клавіатура, миша |

Кожен вихід HDMI передає звук (острови даних) або працює як DVI
(`frank_video_set_dvi`); плата з виводами HSTX може працювати й через PIO
(`-DFRANK_HDMI_BACKEND=pio`). Будь-яка плата з HDMI може взяти
`-DFRANK_HDMI_BACKEND=lut`: PIO HDMI за таблицями (розгортка pico-amiga), який
виконує весь каталог режимів, вікно й формати рядків драйвера HSTX на виводах
PIO, а прошивка прокачує побудовник рядків на відеоядрі (`frank_video_pump()`);
його SRAM задається трьома параметрами ([збирання](sdk/building)). Будь-яка плата з HDMI
може взяти `-DFRANK_HDMI_BACKEND=murm`: простий DVI через PIO з murm386 (без
островів даних, преамбул і захисних інтервалів) для старих моніторів DVI,
які втрачають два інших; без звуку через HDMI. `boards/unverified/` — для плати,
чиї джерела суперечать одне одному, доки прогін на стенді не вирішить питання.

`boards/fleet/` — бік часу виконання: кожна плата, яку може
визначити frank-test (14 і запасна), її повна карта виводів, можливості й
сигнатура виводів, згенеровані в таблицю C `frank_fleet` і звірені
вивід за виводом з ціллю збирання, під якою кожна працює ([парк плат](sdk/fleet)).

Виводи описано лише в [`boards/*.yaml`](https://github.com/rh1tech/murr/tree/main/boards);
`tools/gen_boards.py` перевіряє їх (жоден вивід двічі, кожен PIO всередині
одного вікна GPIO, дві половини пари на одній частоті) і генерує заголовки
плат, [таблиці виводів](sdk/boards) і дані для MCP.

## Як користуватися

- Нова прошивка: [нова прошивка](sdk/new-firmware)
- Стенд: [стенд](sdk/bench)
- Перш ніж щось налагоджувати: [підводні камені](sdk/gotchas)
- Бібліотеки й параметри збирання: [збирання](sdk/building)
- Звідки взявся кожен файл: [походження](sdk/provenance)
- Уся документація: [нижче](#документація)

## MCP

```
cd mcp && python3 -m venv .venv && .venv/bin/pip install -e ".[test]"
```

- `frank-docs` (лише читання): плати, виводи, C API, приклади, підводні камені, протокол консолі.
- `frank-dev`: стан стенда, збирання, перевірка ELF, прошивка, консоль, захоплення кадрів і звуку, нова прошивка.

## Бібліотеки

| Бібліотека | Заголовок | Що |
|---|---|---|
| `frank_platform` | `frank/platform.h` | тактування, PSRAM, купа, консоль, перезавантаження, відновлення після зависань (компонується завжди) |
| `frank_video` | `frank/video.h` | 320x240 8 біт на HDMI (HSTX/PIO), VGA або композитний; звук через HDMI; на HSTX каталог режимів (720x576@50, 800x600), вікно й рядки у власному форматі прошивки |
| `frank_audio` | `frank/audio.h` | I2S (+TLV320), ШІМ, HDMI: один кільцевий буфер |
| `frank_storage` | `frank/storage.h`, `frank/launch.h` | microSD через SPI (висока швидкість) або SDIO, FatFs R0.16; USB-флешка як том `1:` (`FRANK_USB_MSC`); запуск прошивок UF2 з картки (`LAUNCHER_KB`) |
| `frank_input` | `frank/input.h` | USB host (рідний або PIO-USB), PS/2, геймпади NES |
| `frank_link` | `frank/link.h` | зв'язок ведучого й веденого в Next |

## Подяки

SDK і USB
- **Raspberry Pi Ltd**: [Pico SDK](https://github.com/raspberrypi/pico-sdk);
  скрипт компонувальника `ld/memmap_frank.ld` побудовано на його `memmap_default.ld`
- **Ha Thach і учасники TinyUSB**: [TinyUSB](https://github.com/hathach/tinyusb)
  0.21.0, у тому вигляді, в якому його включає pico-speccy, з його виправленнями
- **sekigon-gonnoc**: [Pico-PIO-USB](https://github.com/sekigon-gonnoc/Pico-PIO-USB)
- **Ryan Wendland**: драйвер хоста XInput з [usb64](https://github.com/Ryzee119/usb64)
- **Fruit-Bat**: розбирач дескрипторів звітів HID (`hid_ri`, `hid_rip`)
- **drewpo28**: HidPadLayout з pico-speccy, основа декодера дескрипторів
  USB-геймпадів (`hid_pad_layout`)

Відео
- **fliperama86**: pico_hdmi, основа драйвера HDMI на HSTX
- **Miroslav Nemecek (Panda38)**: DispHSTX з
  [PicoLibSDK](https://github.com/Panda381/PicoLibSDK), VGA через HSTX
- **DnCraptor**: простий DVI через PIO з [murm386](https://github.com/DnCraptor/murm386)
  (`drivers/video/murm`) і підхід до DVI в інших драйверах HDMI
- **Проєкт Murmulator**: vga-nextgen, устрій драйвера VGA на PIO; таблиці
  скан-кодів бібліотеки клавіатури PS/2

Накопичувачі й пам'ять
- **ChaN**: [FatFs](http://elm-chan.org/fsw/ff/) R0.16
- **Rabbit Hole Computing**: SDIO_RP2350, драйвер картки через SDIO
- **Elehobica**: драйвер картки SD через SPI
- **Doug Lea**: dlmalloc 2.8.6
- **xrip**: flash-config з pico-386 (тайминги флеш-пам'яті й запис Quad Enable);
  разом з DnCraptor — спосіб pico-launcher запускати UF2 з картки

Введення
- **shuichitakano і fhoedemakers**: драйвер геймпадів NES/SNES з
  [pico-infonesPlus](https://github.com/fhoedemakers/pico-infonesPlus)

MURR
- **Михайло Матвєєв** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): SDK, файли
  плат і таблиця парку, платформа, інтеграція драйверів, приклади й сервери MCP;
  зібрано з прошивок FRANK (frank-dos, frank-ecat, frank-quake2, frank-diablo,
  frank-blood, frank-duke3d, frank-war2, frank-test та інших). Звідки взявся
  кожен файл, сказано в [походженні](sdk/provenance).

## Ліцензія

MIT, див. [LICENSE](https://github.com/rh1tech/murr/blob/main/LICENSE). Сторонній код зберігає свою ліцензію (її там зазначено).

## Документація

| Сторінка | Що |
|---|---|
| [Нова прошивка](sdk/new-firmware) | нова прошивка із шаблону, устрій `main()` |
| [Збирання](sdk/building) | бібліотеки, параметри збирання, збирання для комп'ютера |
| [Стенд](sdk/bench) | прошивка, консоль, перевірка зображення й звуку, відновлення |
| [Цілі збирання](sdk/boards) | по сторінці на ціль: виводи, тактування, консоль, план PIO (генерується) |
| [Парк плат](sdk/fleet) | описи плат frank-test під час роботи й ціль, під якою працює кожна (генерується) |
| [Підводні камені](sdk/gotchas) | уроки парку плат: симптом, причина, рішення |
| [Походження](sdk/provenance) | звідки взявся кожен файл, що було влито, що перевірено на залізі |
| [inventory.md](https://github.com/rh1tech/murr/blob/main/docs/inventory.md) | розбіжності між копіями в парку (`tools/inventory.py`) |
| [Аудит ліцензій](sdk/licence-audit) | походження й ліцензія кожного драйвера |
| [migrations/frank-test.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/frank-test.md) | перехід frank-test на frank-sdk: план |
| [migrations/video-v2.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/video-v2.md) | відеодрайвер, розширений для емуляторів PAL (pico-amiga, pico-speccy): режими, вікно, рядки; план і його етапи |
| [migrations/pico-amiga-drivers.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/pico-amiga-drivers.md) | інші драйвери щодо pico-amiga та pico-speccy: рішення власника, що розширювати |

C API описано в заголовках: `platform/include/frank/*.h`,
`drivers/*/include/frank/*.h` (MCP frank-docs видає їх командою `api`).
