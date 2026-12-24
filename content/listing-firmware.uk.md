---
title: Як додати свою прошивку
description: Як крок за кроком додати прошивку до каталогу на frank2350.com, у FRANK Boot і Kickstart.
---

[Каталог прошивок](https://frank2350.com/firmware) збирається з репозиторіїв самих авторів на GitHub. Репозиторій налаштовують один раз; після цього кожен новий реліз з’являється сам приблизно за 15 хвилин. Каталог лише посилається на файли ваших релізів на GitHub і не копіює їх.

> [!NOTE]
> У проєкті, створеному за допомогою SDK ([Нова прошивка](new-firmware)), файли кроків 1 і 3 вже є: залишилося заповнити тексти.

## 1. Опишіть прошивку

Додайте до репозиторію папку `frank/`:

```
frank/firmware.json
frank/screens/1.png
frank/cover.png
```

- `firmware.json`: назва й тексти.
- `screens/`: до 12 знімків екрана, PNG або JPEG, до 3 МБ кожен. Перший показується у списку.
- `cover.png`: обкладинка для завантажувача Kickstart, приблизно 200×300.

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

- `slug`: коротке ім’я малими літерами, те саме, що в кроці 4.
- `category`: `console`, `computer`, `game` або `os`.
- `text`: обов’язкова лише англійська. Поруч з `en` можна додати `ru`, `uk`, `be` і `de`.
- `entries`: що показує Kickstart. Досить одного запису, якщо в релізі немає окремих файлів для кожної машини чи гри.
- `"launcher": false` у записі: для прошивок, які пишуть у флеш за адресою `0x10FBF000` і вище. Там міститься Kickstart.

Усі поля описано у [схемі](https://github.com/rh1tech/frank-firmware/blob/main/schema/firmware.schema.json).

## 2. Назвіть файли релізу

```
<board>_<name>_[video]_[clock]_<version>.uf2

m2_my-emulator_hdmi_504_1_02.uf2
```

Порядок частин може бути будь-яким. Плата — один із [кодів плат](boards#коди-плат), версія — тег релізу.

Якщо ваші файли називаються інакше, опишіть їх у `firmware.json`:

```json
"files": [
  { "match": "*-universal-*", "boards": ["M1", "M2", "Z0"] },
  { "match": "*-debug*", "skip": true }
]
```

## 3. Додайте перевірку

Скопіюйте [frank-catalog.yml](https://github.com/rh1tech/frank-firmware/blob/main/template/.github/workflows/frank-catalog.yml) до папки `.github/workflows/` свого репозиторію. Паролі й токени не потрібні. Під час кожного релізу перевірка повідомить, чи прийме його каталог і який файл отримає кожна плата.

Перевірити до публікації (потрібен Node.js 20 або новіший):

```sh
git clone https://github.com/rh1tech/frank-firmware
cd frank-firmware
node bin/check.js ../my-emulator/frank --repo you/my-emulator --uf2 ../my-emulator/release/*.uf2
```

## 4. Зареєструйте прошивку, один раз

Відкрийте pull request до [frank-firmware](https://github.com/rh1tech/frank-firmware) з файлом `catalog/my-emulator/entry.json`. Папка називається так само, як ваш `slug`.

```json
{ "repo": "you/my-emulator", "repoId": 123456789 }
```

Ця команда виводить `repoId`:

```sh
gh api repos/you/my-emulator --jq .id
```

Коли pull request приймуть, прошивка з’явиться в каталозі.

## Що далі

- Публікуйте релізи як завжди. Попередні релізи (pre-release) до каталогу не потрапляють.
- Тексти й картинки беруться з основної гілки, для їх зміни реліз не потрібен.
- Якщо нова версія не з’явилася, причину вказано у [status.json](https://data.frank2350.com/v2/status.json). До виправлення в каталозі залишається попередня версія.
