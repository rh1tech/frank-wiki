---
title: SDK (MURR)
description: MURR (frank-sdk), общата основа на фърмуера за RP2040/RP2350: платки, платформа, драйвери, стендът.
source: bbdc099b57d7
---

Вътре в кода още се казва frank-sdk: пътят на подмодула, CMake, C API, MCP сървърите и документацията пазят това име.

Общата основа на фърмуера за RP2040/RP2350 за платките FRANK, Murmulator, Olimex, Waveshare, Adafruit и други: описания на платките, платформата (тактови честоти, PSRAM, хийп, конзола, рестартиране и възстановяване след увисване), драйвери, примери, трудно спечеленият опит и MCP сървъри, които компилират, записват и проверяват фърмуер на стенда.

| Цел | Платка | Видео | Звук | Вход |
|---|---|---|---|---|
| `M2` | Разпределение FRANK M2 / Murmulator 2.0 (FRANK PGA, Oldskool, Mini; по-старите FRANK, MegaFRANK, miniFRANK) | HDMI (HSTX или PIO), VGA, композитен | I2S, PWM, HDMI | USB, PS/2, NES |
| `M1` | Murmulator 1.x + Pico 2 ("M1P2") | HDMI (PIO) | I2S, PWM, HDMI | USB, PS/2, NES |
| `NA` + `SL` | FRANK Next рев. A (1.xx), master + slave (преди `NX`) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (хъб) |
| `NB` + `SB` | FRANK Next рев. B (2.xx), master + slave (връзката при slave чипа е огледална: обърнатото разположение в drivers/link) | HDMI (HSTX) | TLV320 (I2S), HDMI | USB (хъб) |
| `FZ` | FRANK Z0 | HDMI (HSTX) | TLV320 (I2S), PCM5122 DAC HAT, HDMI | PIO-USB |
| `FN` | FRANK Nano | HDMI (HSTX) | HDMI | PIO-USB |
| `Z0` | Waveshare RP2350-PiZero | HDMI (PIO) | ЦАП платка PCM5122, I2S модул, PWM, HDMI | USB / PIO-USB (PS/2, когато няма PIO-USB), NES |
| `DV` | Pimoroni Pico DV Demo Base + Pico Plus 2 (DVp2, платката от стенда на pico-amiga) | HDMI (PIO) | I2S (PCM5100A), PWM, HDMI | USB, PS/2 |
| `OP` | Olimex PICO-OP + Pico 2 | HDMI (HSTX), VGA | PWM, HDMI | USB, PS/2, NES |
| `TW` | UKTailwind Pico Computer 3 — **нестабилна** (не работи при 504 MHz; cmake я отказва без `-DFRANK_ALLOW_UNSTABLE=ON`) | HDMI (HSTX) | PCM5102A (I2S), HDMI | USB (хъб); PS/2, NES на входно-изходния конектор |
| `OL` | Olimex RP2350pc (със собствен RP2350B; не носещата платка PICO-PC) | HDMI (HSTX, собствен ред на двойките) | ES8311 (I2S), HDMI | USB (хъб) |
| `AF` | Adafruit Fruit Jam (още не е пускана тук) | HDMI (HSTX) | TLV320 (I2S), HDMI | PIO-USB |
| `GA`, `GB`, `XT` | всяка платка със съответния корпус, разпозната по време на работа (образите на frank-test; XT = xt8086, без конзола) | според фърмуера | според фърмуера | според фърмуера |
| `M1P1`, `M2P1`, `OPP1`, `Z0P1` | същите носещи платки (Murmulator 1.x, 2.0, Olimex PICO-OP, Waveshare RP2040-PiZero) с Pico с RP2040; първоначално пускане, още не са пробвани тук ([видео на RP2040](rp2040-video)) | HDMI, DVI (PIO); VGA (без Z0P1); композитен (M1P1, M2P1) | предстои | предстои |
| `HOST` | настолен компютър (SDL2): `cmake -S host -DAPP_DIR=...` | прозорец | SDL | клавиатура, мишка |

Всеки HDMI изход носи звук (data islands) или работи като DVI (`frank_video_set_dvi`); платка с изводи за HSTX може да използва и PIO модула (`-DFRANK_HDMI_BACKEND=pio`). Всяка HDMI платка приема `-DFRANK_HDMI_BACKEND=lut`: PIO HDMI с таблици (извеждането на pico-amiga), което дава целия каталог с режими, прозореца и форматите на редовете от HSTX драйвера върху PIO изводи, а фърмуерът задвижва изграждането на редовете на видеоядрото (`frank_video_pump()`); SRAM се определя от три настройки ([docs/building.md](building-firmware)). Всяка HDMI платка приема и `-DFRANK_HDMI_BACKEND=murm`: обикновен DVI през PIO от murm386 (без data islands, преамбюли и guard bands), за по-старите DVI монитори, с които другите два не се справят; без HDMI звук. `boards/unverified/` е за платка, чиито източници си противоречат, докато проба на стенда не реши спора.

Изводите са описани само в [`boards/*.yaml`](https://github.com/rh1tech/murr/tree/main/boards); `tools/gen_boards.py` ги проверява (нито един извод два пъти, всяко PIO в един прозорец от GPIO, двете половини на двойката с една честота) и създава заглавните файлове на платките, [таблиците с изводи](build-targets) и данните за MCP.

## Използване

- Нов фърмуер: [docs/new-firmware.md](new-firmware)
- Стендът: [docs/bench.md](bench)
- Преди да търсите каквато и да е грешка: [docs/gotchas](gotchas)
- Библиотеки и опции за компилиране: [docs/building.md](building-firmware)
- Цялата документация: [docs/README.md](sdk)

## MCP

```
cd mcp && python3 -m venv .venv && .venv/bin/pip install -e ".[test]"
```

- `frank-docs` (само за четене): платки, изводи, C API, примери, капани, протоколът на конзолата.
- `frank-dev`: състояние на стенда, компилиране, проверка на ELF, записване, конзола, заснемане на кадри и звук, нов фърмуер.

## Библиотеки

| Библиотека | Заглавен файл | Какво съдържа |
|---|---|---|
| `frank_platform` | `frank/platform.h` | тактови честоти, PSRAM, хийп, конзола, рестартиране, възстановяване след увисване (винаги се свързва) |
| `frank_video` | `frank/video.h` | 320x240 8 бита по HDMI (HSTX/PIO), VGA или композитен; HDMI звук; при HSTX – каталог с режими (720x576@50, 800x600), прозорец и редове във формата на фърмуера |
| `frank_audio` | `frank/audio.h` | I2S (+TLV320), PWM, HDMI: един общ буфер |
| `frank_storage` | `frank/storage.h`, `frank/launch.h` | microSD по SPI (висока скорост) или SDIO, FatFs R0.16; USB памет като том `1:` (`FRANK_USB_MSC`); стартиране на UF2 фърмуер от картата (`LAUNCHER_KB`) |
| `frank_input` | `frank/input.h` | USB хост (собствен или PIO-USB), PS/2, NES геймпадове |
| `frank_link` | `frank/link.h` | връзката между двата чипа на Next |

## Благодарности

SDK и USB
- **Raspberry Pi Ltd**: [Pico SDK](https://github.com/raspberrypi/pico-sdk); скриптът на линкера `ld/memmap_frank.ld` е направен по неговия `memmap_default.ld`
- **Ha Thach и сътрудниците на TinyUSB**: [TinyUSB](https://github.com/hathach/tinyusb) 0.21.0, както е в pico-speccy, с неговите кръпки
- **sekigon-gonnoc**: [Pico-PIO-USB](https://github.com/sekigon-gonnoc/Pico-PIO-USB)
- **Ryan Wendland**: хост драйверът XInput, от [usb64](https://github.com/Ryzee119/usb64)
- **Fruit-Bat**: разборът на HID дескриптори (`hid_ri`, `hid_rip`)
- **drewpo28**: HidPadLayout от pico-speccy, основата на декодера на дескриптори за USB геймпадове (`hid_pad_layout`)

Видео
- **fliperama86**: pico_hdmi, основата на HSTX HDMI драйвера
- **Miroslav Nemecek (Panda38)**: DispHSTX от [PicoLibSDK](https://github.com/Panda381/PicoLibSDK), VGA през HSTX
- **DnCraptor**: обикновеният DVI през PIO от [murm386](https://github.com/DnCraptor/murm386) (`drivers/video/murm`) и подходът към DVI в другите HDMI драйвери
- **Проектът Murmulator**: vga-nextgen, по който е направен PIO VGA драйверът; таблиците със скан кодове на библиотеката за PS/2 клавиатура

Памет и карти
- **ChaN**: [FatFs](http://elm-chan.org/fsw/ff/) R0.16
- **Rabbit Hole Computing**: SDIO_RP2350, драйверът за карти по SDIO
- **Elehobica**: драйверът за SD карти по SPI
- **Doug Lea**: dlmalloc 2.8.6
- **xrip**: flash-config от pico-386 (синхронизацията на флаш паметта и записът на Quad Enable); заедно с DnCraptor – начинът, по който pico-launcher стартира UF2 от картата

Вход
- **shuichitakano и fhoedemakers**: драйверът за геймпадове NES/SNES, от [pico-infonesPlus](https://github.com/fhoedemakers/pico-infonesPlus)

MURR
- **Mikhail Matveev** ([rh1.tech](https://rh1.tech), xtreme@rh1.tech): SDK, файловете на платките и таблицата с тях, платформата, обединяването на драйверите, примерите и MCP сървърите; събрано от фърмуерите на FRANK (frank-dos, frank-ecat, frank-quake2, frank-diablo, frank-blood, frank-duke3d, frank-war2, frank-test и други).

## Лиценз

MIT, вижте [LICENSE](https://github.com/rh1tech/murr/blob/main/LICENSE). Кодът от трети страни запазва собствения си лиценз (изброени са там).

## Документацията

| Страница | Какво има |
|---|---|
| [new-firmware.md](new-firmware) | нов фърмуер от шаблона, как изглежда `main()` |
| [building.md](building-firmware) | библиотеките, опциите за компилиране, версията за компютър |
| [bench.md](bench) | записване, конзола, проверка на картината и звука, възстановяване |
| [boards/](build-targets) | по една страница за всяка цел: изводи, честоти, конзола, разпределение на PIO (създават се автоматично) |
| [gotchas/](gotchas) | уроците от всички проекти: симптом, причина, решение |
| [inventory.md](https://github.com/rh1tech/murr/blob/main/docs/inventory.md) | разминаванията между копията в проектите (`tools/inventory.py`) |
| [migrations/frank-test.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/frank-test.md) | преминаване на frank-test към frank-sdk: планът |
| [migrations/video-v2.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/video-v2.md) | видеодрайверът, разширен за PAL емулаторите (pico-amiga, pico-speccy): режими, прозорец, редове; планът и етапите му |
| [migrations/pico-amiga-drivers.md](https://github.com/rh1tech/murr/blob/main/docs/migrations/pico-amiga-drivers.md) | останалите драйвери спрямо pico-amiga и pico-speccy: решенията на собственика, какво да се разшири |

C API е документиран в заглавните си файлове: `platform/include/frank/*.h`, `drivers/*/include/frank/*.h` (MCP сървърът frank-docs ги дава с `api`).
