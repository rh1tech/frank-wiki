---
title: SDK (MURR)
description: MURR (frank-sdk) — агульная аснова прашывак для RP2040/RP2350: платы, платформа, драйверы, стэнд.
source: bf20b478e0c3
---

Унутры дрэва ён па-ранейшаму называецца frank-sdk: шлях падмодуля, CMake, C API,
серверы MCP і дакументацыя захоўваюць гэтую назву.

Агульная аснова прашывак для RP2040/RP2350 для плат FRANK, Murmulator, Olimex,
Waveshare, Adafruit і іншых: апісанні плат, платформа (тактаванне, PSRAM,
куча, кансоль, перазагрузка і аднаўленне пасля завісанняў), драйверы,
прыклады, цяжка здабытыя ўрокі ўсяго парку плат і серверы MCP, якія
збіраюць, прашываюць і правяраюць прашыўкі на стэндзе.

| Мэта | Плата | Відэа | Гук | Увод |
|---|---|---|---|---|
| `M2` | FRANK M2 / раскладка Murmulator 2.0 (FRANK, PGA, MegaFRANK, miniFRANK) | HDMI (HSTX або PIO), VGA, кампазітны | I2S, ШІМ, HDMI | USB, PS/2, NES |
| `M1` | Murmulator 1.x + Pico 2 («M1P2») | HDMI (PIO) | I2S, ШІМ, HDMI | USB, PS/2, NES |
| `NA` + `SL` | FRANK Next рэвізіі A (1.xx), вядучы + вядомы (раней `NX`) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (хаб) |
| `NB` + `SB` | FRANK Next рэвізіі B (2.xx), вядучы + вядомы; ніводная плата яшчэ не сабрана (сувязь вядомага разведзена люстрана: адваротная раскладка drivers/link) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (хаб) |
| `FZ` | FRANK Z0 | HDMI (HSTX) | TLV320 (I2S), PCM5122 DAC HAT, HDMI | PIO-USB |
| `FN` | FRANK Nano | HDMI (HSTX) | HDMI | PIO-USB |
| `Z0` | Waveshare RP2350-PiZero | HDMI (PIO) | PCM5122 DAC HAT, модуль I2S, ШІМ, HDMI | USB / PIO-USB (PS/2, калі не PIO-USB), NES |
| `DV` | Pimoroni Pico DV Demo Base + Pico Plus 2 (DVp2, стэндавая плата pico-amiga) | HDMI (PIO) | I2S (PCM5100A), ШІМ, HDMI | USB, PS/2 |
| `PC` | Olimex PICO-PC + Pico 2 | HDMI (HSTX), VGA | ШІМ, HDMI | USB, PS/2, NES |
| `TW` | UKTailwind Pico Computer 3 — **нестабільная** (не працуе на 504 МГц; cmake адмаўляецца ад яе без `-DFRANK_ALLOW_UNSTABLE=ON`) | HDMI (HSTX) | PCM5102A (I2S), HDMI | USB (хаб); PS/2, NES на яе раз'ёме ўводу-вываду |
| `OL` | Olimex RP2350pc (уласны RP2350B; не носьбіт PICO-PC) | HDMI (HSTX, уласны парадак пар) | ES8311 (I2S), HDMI | USB (хаб) |
| `AF` | Adafruit Fruit Jam (тут яшчэ не запускалася) | HDMI (HSTX) | TLV320 (I2S), HDMI | PIO-USB |
| `GA`, `GB`, `XT` | любая плата з набору, якая вызначаецца падчас працы (вобразы frank-test; XT = xt8086, без кансолі) | як у прашыўкі | як у прашыўкі | як у прашыўкі |
| `M1P1`, `M2P1`, `PCP1`, `Z0P1` | тыя ж носьбіты (Murmulator 1.x, 2.0, Olimex PICO-PC, Waveshare RP2040-PiZero) з Pico на RP2040; запуск у рабоце, тут яшчэ не запускаліся ([відэа RP2040](sdk/rp2040-video)) | HDMI, DVI (PIO); VGA (акрамя Z0P1); кампазітны (M1P1, M2P1) | у рабоце | у рабоце |
| `HOST` | камп'ютар (SDL2): `cmake -S host -DAPP_DIR=...` | акно | SDL | клавіятура, мыш |

Кожны выхад HDMI перадае гук (астравы даных) або працуе як DVI
(`frank_video_set_dvi`); плата з вывадамі HSTX можа працаваць і праз PIO
(`-DFRANK_HDMI_BACKEND=pio`). Любая плата з HDMI можа ўзяць
`-DFRANK_HDMI_BACKEND=lut`: PIO HDMI па табліцах (разгортка pico-amiga), які
выконвае ўвесь каталог рэжымаў, акно і фарматы радкоў драйвера HSTX на вывадах
PIO, а прашыўка прапампоўвае пабудоўшчык радкоў на відэаядры (`frank_video_pump()`);
яго SRAM задаецца трыма параметрамі ([зборка](sdk/building)). Любая плата з HDMI
можа ўзяць `-DFRANK_HDMI_BACKEND=murm`: просты DVI праз PIO з murm386 (без
астравоў даных, прэамбул і ахоўных інтэрвалаў) для старых манітораў DVI,
якія губляюць два іншыя; без гуку праз HDMI. `boards/unverified/` — для платы,
чые крыніцы супярэчаць адна адной, пакуль прагон на стэндзе не вырашыць пытанне.

`boards/fleet/` — бок часу выканання: кожная плата, якую можа
вызначыць frank-test (14 і запасная), яе поўная карта вывадаў, магчымасці і
сігнатура вывадаў, згенераваныя ў табліцу C `frank_fleet` і звераныя
вывад за вывадам з мэтай зборкі, пад якой кожная працуе ([парк плат](sdk/fleet)).

Вывады апісаны толькі ў [`boards/*.yaml`](https://github.com/rh1tech/murr/tree/main/boards);
`tools/gen_boards.py` правярае іх (ніводны вывад двойчы, кожны PIO ўнутры
аднаго акна GPIO, дзве паловы пары на адной частаце) і генеруе загалоўкі
плат, [табліцы вывадаў](sdk/boards) і даныя для MCP.

## Як карыстацца

- Новая прашыўка: [новая прашыўка](sdk/new-firmware)
- Стэнд: [стэнд](sdk/bench)
- Перш чым нешта адладжваць: [падводныя камяні](sdk/gotchas)
- Бібліятэкі і параметры зборкі: [зборка](sdk/building)
- Адкуль узяўся кожны файл: [паходжанне](sdk/provenance)
- Уся дакументацыя: [ніжэй](#дакументацыя)

## MCP

```
cd mcp && python3 -m venv .venv && .venv/bin/pip install -e ".[test]"
```

- `frank-docs` (толькі чытанне): платы, вывады, C API, прыклады, падводныя камяні, пратакол кансолі.
- `frank-dev`: стан стэнда, зборка, праверка ELF, прашыўка, кансоль, захоп кадраў і гуку, новая прашыўка.

## Бібліятэкі

| Бібліятэка | Загаловак | Што |
|---|---|---|
| `frank_platform` | `frank/platform.h` | тактаванне, PSRAM, куча, кансоль, перазагрузка, аднаўленне пасля завісанняў (кампануецца заўсёды) |
| `frank_video` | `frank/video.h` | 320x240 8 біт на HDMI (HSTX/PIO), VGA або кампазітны; гук праз HDMI; на HSTX каталог рэжымаў (720x576@50, 800x600), акно і радкі ва ўласным фармаце прашыўкі |
| `frank_audio` | `frank/audio.h` | I2S (+TLV320), ШІМ, HDMI: адзін кальцавы буфер |
| `frank_storage` | `frank/storage.h`, `frank/launch.h` | microSD праз SPI (высокая хуткасць) або SDIO, FatFs R0.16; USB-флэшка як том `1:` (`FRANK_USB_MSC`); запуск прашывак UF2 з карты (`LAUNCHER_KB`) |
| `frank_input` | `frank/input.h` | USB host (родны або PIO-USB), PS/2, геймпады NES |
| `frank_link` | `frank/link.h` | сувязь вядучага і вядомага ў Next |

## Падзякі

SDK і USB
- **Raspberry Pi Ltd**: [Pico SDK](https://github.com/raspberrypi/pico-sdk);
  скрыпт кампаноўшчыка `ld/memmap_frank.ld` пабудаваны на яго `memmap_default.ld`
- **Ha Thach і ўдзельнікі TinyUSB**: [TinyUSB](https://github.com/hathach/tinyusb)
  0.21.0, у тым выглядзе, у якім яго ўключае pico-speccy, з яго выпраўленнямі
- **sekigon-gonnoc**: [Pico-PIO-USB](https://github.com/sekigon-gonnoc/Pico-PIO-USB)
- **Ryan Wendland**: драйвер хаста XInput з [usb64](https://github.com/Ryzee119/usb64)
- **Fruit-Bat**: разбіральнік дэскрыптараў справаздач HID (`hid_ri`, `hid_rip`)
- **drewpo28**: HidPadLayout з pico-speccy, аснова дэкодара дэскрыптараў
  USB-геймпадаў (`hid_pad_layout`)

Відэа
- **fliperama86**: pico_hdmi, аснова драйвера HDMI на HSTX
- **Miroslav Nemecek (Panda38)**: DispHSTX з
  [PicoLibSDK](https://github.com/Panda381/PicoLibSDK), VGA праз HSTX
- **DnCraptor**: просты DVI праз PIO з [murm386](https://github.com/DnCraptor/murm386)
  (`drivers/video/murm`) і падыход да DVI ў астатніх драйверах HDMI
- **Праект Murmulator**: vga-nextgen, уладкаванне драйвера VGA на PIO; табліцы
  скан-кодаў бібліятэкі клавіятуры PS/2

Назапашвальнікі і памяць
- **ChaN**: [FatFs](http://elm-chan.org/fsw/ff/) R0.16
- **Rabbit Hole Computing**: SDIO_RP2350, драйвер карты праз SDIO
- **Elehobica**: драйвер карты SD праз SPI
- **Doug Lea**: dlmalloc 2.8.6
- **xrip**: flash-config з pico-386 (таймінгі флэш-памяці і запіс Quad Enable);
  разам з DnCraptor — спосаб pico-launcher запускаць UF2 з карты

Увод
- **shuichitakano і fhoedemakers**: драйвер геймпадаў NES/SNES з
  [pico-infonesPlus](https://github.com/fhoedemakers/pico-infonesPlus)

MURR
- **Міхаіл Мацвееў** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): SDK, файлы
  плат і табліца парку, платформа, інтэграцыя драйвераў, прыклады і серверы MCP;
  сабрана з прашывак FRANK (frank-dos, frank-ecat, frank-quake2, frank-diablo,
  frank-blood, frank-duke3d, frank-war2, frank-test і іншых). Адкуль узяўся
  кожны файл, сказана ў [паходжанні](sdk/provenance).

## Ліцэнзія

MIT, гл. [LICENSE](https://github.com/rh1tech/murr/blob/main/LICENSE). Старонні код захоўвае сваю ліцэнзію (яна там пазначана).

## Дакументацыя

| Старонка | Што |
|---|---|
| [Новая прашыўка](sdk/new-firmware) | новая прашыўка з шаблона, уладкаванне `main()` |
| [Зборка](sdk/building) | бібліятэкі, параметры зборкі, зборка для камп'ютара |
| [Стэнд](sdk/bench) | прашыўка, кансоль, праверка выявы і гуку, аднаўленне |
| [Мэты зборкі](sdk/boards) | па старонцы на мэту: вывады, тактаванне, кансоль, план PIO (генеруецца) |
| [Парк плат](sdk/fleet) | апісанні плат frank-test падчас працы і мэта, пад якой працуе кожная (генеруецца) |
| [Падводныя камяні](sdk/gotchas) | урокі парку плат: сімптом, прычына, рашэнне |
| [Паходжанне](sdk/provenance) | адкуль узяўся кожны файл, што было ўліта, што праверана на жалезе |
| [inventory.md](https://github.com/rh1tech/murr/blob/main/docs/inventory.md) | разыходжанні паміж копіямі ў парку (`tools/inventory.py`) |
| [Аўдыт ліцэнзій](sdk/licence-audit) | паходжанне і ліцэнзія кожнага драйвера |
| [migrations/frank-test.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/frank-test.md) | перавод frank-test на frank-sdk: план |
| [migrations/video-v2.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/video-v2.md) | відэадрайвер, пашыраны для эмулятараў PAL (pico-amiga, pico-speccy): рэжымы, акно, радкі; план і яго этапы |
| [migrations/pico-amiga-drivers.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/pico-amiga-drivers.md) | астатнія драйверы адносна pico-amiga і pico-speccy: рашэнні ўладальніка, што пашыраць |

C API апісаны ў загалоўках: `platform/include/frank/*.h`,
`drivers/*/include/frank/*.h` (MCP frank-docs выдае іх камандай `api`).
