---
title: Как добавить свою прошивку
description: Как шаг за шагом добавить прошивку в каталог на frank2350.com, в FRANK Boot и Kickstart.
---

[Каталог прошивок](https://frank2350.com/firmware) собирается из репозиториев самих авторов на GitHub. Репозиторий настраивают один раз; после этого каждый новый релиз появляется сам примерно за 15 минут. Каталог только ссылается на файлы ваших релизов на GitHub и не копирует их.

> [!NOTE]
> В проекте, созданном с помощью SDK ([Новая прошивка](new-firmware)), файлы шагов 1 и 3 уже есть: осталось заполнить тексты.

## 1. Опишите прошивку

Добавьте в репозиторий папку `frank/`:

```
frank/firmware.json
frank/screens/1.png
frank/cover.png
```

- `firmware.json`: название и тексты.
- `screens/`: до 12 снимков экрана, PNG или JPEG, до 3 МБ каждый. Первый показывается в списке.
- `cover.png`: обложка для загрузчика Kickstart, примерно 200×300.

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

- `slug`: короткое имя строчными буквами, то же, что в шаге 4.
- `category`: `console`, `computer`, `game` или `os`.
- `text`: обязателен только английский. Рядом с `en` можно добавить `ru`, `uk`, `be` и `de`.
- `entries`: что показывает Kickstart. Достаточно одной записи, если в релизе нет отдельных файлов для каждой машины или игры.
- `"launcher": false` в записи: для прошивок, которые пишут во флеш по адресу `0x10FBF000` и выше. Там находится Kickstart.

Все поля описаны в [схеме](https://github.com/rh1tech/frank-firmware/blob/main/schema/firmware.schema.json).

## 2. Назовите файлы релиза

```
<board>_<name>_[video]_[clock]_<version>.uf2

m2_my-emulator_hdmi_504_1_02.uf2
```

Порядок частей может быть любым. Плата — один из [кодов плат](boards#коды-плат), версия — тег релиза.

Если ваши файлы называются иначе, опишите их в `firmware.json`:

```json
"files": [
  { "match": "*-universal-*", "boards": ["M1", "M2", "Z0"] },
  { "match": "*-debug*", "skip": true }
]
```

## 3. Добавьте проверку

Скопируйте [frank-catalog.yml](https://github.com/rh1tech/frank-firmware/blob/main/template/.github/workflows/frank-catalog.yml) в папку `.github/workflows/` своего репозитория. Пароли и токены не нужны. При каждом релизе проверка сообщит, примет ли его каталог и какой файл получит каждая плата.

Проверить до публикации (нужен Node.js 20 или новее):

```sh
git clone https://github.com/rh1tech/frank-firmware
cd frank-firmware
node bin/check.js ../my-emulator/frank --repo you/my-emulator --uf2 ../my-emulator/release/*.uf2
```

## 4. Зарегистрируйте прошивку, один раз

Откройте pull request в [frank-firmware](https://github.com/rh1tech/frank-firmware) с файлом `catalog/my-emulator/entry.json`. Папка называется так же, как ваш `slug`.

```json
{ "repo": "you/my-emulator", "repoId": 123456789 }
```

Эта команда выводит `repoId`:

```sh
gh api repos/you/my-emulator --jq .id
```

Когда pull request примут, прошивка появится в каталоге.

## Что дальше

- Публикуйте релизы как обычно. Предварительные релизы (pre-release) в каталог не попадают.
- Тексты и картинки берутся из основной ветки, для их изменения релиз не нужен.
- Если новая версия не появилась, причина указана в [status.json](https://data.frank2350.com/v2/status.json). До исправления в каталоге остаётся предыдущая версия.
