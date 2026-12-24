---
title: Как да добавите своя фърмуер
description: Стъпка по стъпка до каталога на frank2350.com, FRANK Boot и Kickstart.
---

[Каталогът с фърмуер](https://frank2350.com/firmware) се събира от хранилищата на самите автори в GitHub. Настройвате хранилището си веднъж; след това всяка нова версия, която публикувате, се появява сама за около 15 минути. Каталогът само сочи към файловете във вашите издания в GitHub и не ги копира.

> [!NOTE]
> Проект, създаден със SDK ([Нов фърмуер](new-firmware)), вече има файловете от стъпки 1 и 3: остава да попълните текстовете.

## 1. Опишете фърмуера

Добавете папка `frank/` в хранилището си:

```
frank/firmware.json
frank/screens/1.png
frank/cover.png
```

- `firmware.json`: името и текстовете.
- `screens/`: до 12 снимки на екрана, PNG или JPEG, до 3 MB всяка. Първата се показва в списъка.
- `cover.png`: корица за програмата за стартиране Kickstart, около 200×300.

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

- `slug`: кратко име с малки букви, същото като в стъпка 4.
- `category`: `console`, `computer`, `game` или `os`.
- `text`: задължителен е само английският. До `en` може да добавите `ru`, `uk`, `be` и `de`.
- `entries`: какво показва Kickstart. Един запис е достатъчен, освен ако изданията ви имат отделен файл за всяка машина или игра.
- `"launcher": false` в запис: за фърмуер, който пише във флаш паметта на адрес `0x10FBF000` и нагоре. Там се намира Kickstart.

Всички полета са описани в [схемата](https://github.com/rh1tech/frank-firmware/blob/main/schema/firmware.schema.json).

## 2. Именувайте файловете на изданието

```
<board>_<name>_[video]_[clock]_<version>.uf2

m2_my-emulator_hdmi_504_1_02.uf2
```

Редът на частите е свободен. Платката е един от [кодовете на платките](boards#board-codes), а версията е тагът на изданието.

Ако вашите файлове се казват по друг начин, опишете ги във `firmware.json`:

```json
"files": [
  { "match": "*-universal-*", "boards": ["M1", "M2", "Z0"] },
  { "match": "*-debug*", "skip": true }
]
```

## 3. Добавете проверката

Копирайте [frank-catalog.yml](https://github.com/rh1tech/frank-firmware/blob/main/template/.github/workflows/frank-catalog.yml) в `.github/workflows/` на своето хранилище. Не са нужни пароли или токени. При всяко издание проверката казва дали каталогът ще го приеме и кой файл получава всяка платка.

За да проверите преди публикуване (Node.js 20 или по-нов):

```sh
git clone https://github.com/rh1tech/frank-firmware
cd frank-firmware
node bin/check.js ../my-emulator/frank --repo you/my-emulator --uf2 ../my-emulator/release/*.uf2
```

## 4. Регистрирайте го, веднъж

Отворете pull request към [frank-firmware](https://github.com/rh1tech/frank-firmware), който добавя файла `catalog/my-emulator/entry.json`. Папката се казва като вашия `slug`.

```json
{ "repo": "you/my-emulator", "repoId": 123456789 }
```

Тази команда извежда `repoId`:

```sh
gh api repos/you/my-emulator --jq .id
```

Щом pull request бъде приет, фърмуерът ви е в каталога.

## След това

- Публикувайте издания както обикновено. Предварителните издания (pre-release) не влизат в каталога.
- Текстовете и картинките се вземат от основния клон; за промяната им не е нужно ново издание.
- Ако нова версия не се появи, причината е в [status.json](https://data.frank2350.com/v2/status.json). Дотогава в каталога остава предишната версия.
