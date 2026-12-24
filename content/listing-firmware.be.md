---
title: Як дадаць сваю прашыўку
description: Як крок за крокам дадаць прашыўку ў каталог на frank2350.com, у FRANK Boot і Kickstart.
---

[Каталог прашывак](https://frank2350.com/firmware) збіраецца з рэпазіторыяў саміх аўтараў на GitHub. Рэпазіторый наладжваюць адзін раз; пасля гэтага кожны новы рэліз з’яўляецца сам прыкладна за 15 хвілін. Каталог толькі спасылаецца на файлы вашых рэлізаў на GitHub і не капіюе іх.

> [!NOTE]
> У праекце, створаным з дапамогай SDK ([Новая прашыўка](new-firmware)), файлы крокаў 1 і 3 ужо ёсць: засталося запоўніць тэксты.

## 1. Апішыце прашыўку

Дадайце ў рэпазіторый папку `frank/`:

```
frank/firmware.json
frank/screens/1.png
frank/cover.png
```

- `firmware.json`: назва і тэксты.
- `screens/`: да 12 здымкаў экрана, PNG або JPEG, да 3 МБ кожны. Першы паказваецца ў спісе.
- `cover.png`: вокладка для загрузчыка Kickstart, прыкладна 200×300.

```json
{
  "$schema": "https://raw.githubusercontent.com/rh1tech/frank-firmware/main/schema/firmware.schema.json",
  "schema": 1,
  "slug": "my-emulator",
  "name": "My Emulator",
  "category": "computer",
  "authors": ["Your Name"],
  "psram": "optional",
  "audio": ["I2S", "PWM"],
  "text": {
    "en": {
      "excerpt": "One line for the list.",
      "summary": "A paragraph or two.",
      "highlights": ["What it can do"]
    }
  },
  "screenshots": ["screens/1.png"],
  "entries": [
    {
      "id": "my-emulator",
      "title": "My Emulator",
      "description": "About 130 characters fit on the launcher's screen.",
      "controls": "F1: menu.",
      "cover": "cover.png"
    }
  ]
}
```

- `slug`: кароткае імя малымі літарамі, тое ж, што ў кроку 4.
- `category`: `console`, `computer`, `game` або `os`.
- `text`: абавязковая толькі англійская. Побач з `en` можна дадаць `ru`, `uk`, `be` і `de`.
- `entries`: што паказвае Kickstart. Дастаткова аднаго запісу, калі ў рэлізе няма асобных файлаў для кожнай машыны ці гульні.
- `"launcher": false` у запісе: для прашывак, якія пішуць у флэш па адрасе `0x10FBF000` і вышэй. Там знаходзіцца Kickstart.

Усе палі апісаны ў [схеме](https://github.com/rh1tech/frank-firmware/blob/main/schema/firmware.schema.json).

## 2. Назавіце файлы рэлізу

```
<board>_<name>_[video]_[clock]_<version>.uf2

m2_my-emulator_hdmi_504_1_02.uf2
```

Парадак частак можа быць любым. Плата — адзін з [кодаў плат](boards#коды-плат), версія — тэг рэлізу.

Калі вашы файлы называюцца інакш, апішыце іх у `firmware.json`:

```json
"files": [
  { "match": "*-universal-*", "boards": ["M1", "M2", "Z0"] },
  { "match": "*-debug*", "skip": true }
]
```

## 3. Дадайце праверку

Скапіюйце [frank-catalog.yml](https://github.com/rh1tech/frank-firmware/blob/main/template/.github/workflows/frank-catalog.yml) у папку `.github/workflows/` свайго рэпазіторыя. Паролі і токены не патрэбныя. Пры кожным рэлізе праверка паведаміць, ці прыме яго каталог і які файл атрымае кожная плата.

Праверыць да публікацыі (патрэбны Node.js 20 або навейшы):

```sh
git clone https://github.com/rh1tech/frank-firmware
cd frank-firmware
node bin/check.js ../my-emulator/frank --repo you/my-emulator --uf2 ../my-emulator/release/*.uf2
```

## 4. Зарэгіструйце прашыўку, адзін раз

Адкрыйце pull request у [frank-firmware](https://github.com/rh1tech/frank-firmware) з файлам `catalog/my-emulator/entry.json`. Папка называецца гэтак жа, як ваш `slug`.

```json
{ "repo": "you/my-emulator", "repoId": 123456789 }
```

Гэта каманда выводзіць `repoId`:

```sh
gh api repos/you/my-emulator --jq .id
```

Калі pull request прымуць, прашыўка з’явіцца ў каталогу.

## Што далей

- Публікуйце рэлізы як звычайна. Папярэднія рэлізы (pre-release) у каталог не трапляюць.
- Тэксты і карцінкі бяруцца з асноўнай галіны, для іх змены рэліз не патрэбны.
- Калі новая версія не з’явілася, прычына пазначана ў [status.json](https://data.frank2350.com/v2/status.json). Да выпраўлення ў каталогу застаецца папярэдняя версія.
