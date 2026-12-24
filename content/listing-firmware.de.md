---
title: Deine Firmware eintragen
description: Schritt für Schritt in den Katalog auf frank2350.com, in FRANK Boot und in Kickstart.
---

Der [Firmware-Katalog](https://frank2350.com/firmware) entsteht aus den GitHub-Repositorys der Autoren. Du richtest dein Repository einmal ein; danach erscheint jedes neue Release nach etwa 15 Minuten von selbst. Der Katalog verlinkt nur auf die Dateien deiner GitHub-Releases und kopiert sie nicht.

> [!NOTE]
> Ein mit dem SDK angelegtes Projekt ([Eine neue Firmware](new-firmware)) hat die Dateien aus Schritt 1 und 3 schon: Du füllst nur noch die Texte aus.

## 1. Beschreiben

Lege in deinem Repository einen Ordner `frank/` an:

```
frank/firmware.json
frank/screens/1.png
frank/cover.png
```

- `firmware.json`: der Name und die Texte.
- `screens/`: bis zu 12 Bildschirmfotos, PNG oder JPEG, je höchstens 3 MB. Das erste erscheint in der Liste.
- `cover.png`: ein Cover für den Launcher Kickstart, etwa 200×300.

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

- `slug`: ein kurzer Name in Kleinbuchstaben, derselbe wie in Schritt 4.
- `category`: `console`, `computer`, `game` oder `os`.
- `text`: Nur Englisch ist Pflicht. Neben `en` sind `ru`, `uk`, `be` und `de` möglich.
- `entries`: was Kickstart anzeigt. Ein Eintrag genügt, außer deine Releases haben für jeden Rechner oder jedes Spiel eine eigene Datei.
- `"launcher": false` in einem Eintrag: für Firmware, die ab `0x10FBF000` in den Flash schreibt. Dort liegt Kickstart.

Alle Felder stehen im [Schema](https://github.com/rh1tech/frank-firmware/blob/main/schema/firmware.schema.json).

## 2. Release-Dateien benennen

```
<board>_<name>_[video]_[clock]_<version>.uf2

m2_my-emulator_hdmi_504_1_02.uf2
```

Die Reihenfolge der Teile ist frei. Die Platine ist einer der [Platinencodes](boards#platinencodes), die Version ist der Tag des Releases.

Heißen deine Dateien anders, beschreibe sie in `firmware.json`:

```json
"files": [
  { "match": "*-universal-*", "boards": ["M1", "M2", "Z0"] },
  { "match": "*-debug*", "skip": true }
]
```

## 3. Die Prüfung hinzufügen

Kopiere [frank-catalog.yml](https://github.com/rh1tech/frank-firmware/blob/main/template/.github/workflows/frank-catalog.yml) nach `.github/workflows/` in deinem Repository. Passwörter oder Tokens braucht es nicht. Bei jedem Release sagt dir die Prüfung, ob der Katalog es annimmt und welche Datei jede Platine bekommt.

So prüfst du vor dem Veröffentlichen (Node.js 20 oder neuer):

```sh
git clone https://github.com/rh1tech/frank-firmware
cd frank-firmware
node bin/check.js ../my-emulator/frank --repo you/my-emulator --uf2 ../my-emulator/release/*.uf2
```

## 4. Einmal anmelden

Öffne einen Pull Request an [frank-firmware](https://github.com/rh1tech/frank-firmware), der die Datei `catalog/my-emulator/entry.json` hinzufügt. Der Ordner heißt wie dein `slug`.

```json
{ "repo": "you/my-emulator", "repoId": 123456789 }
```

Dieser Befehl gibt die `repoId` aus:

```sh
gh api repos/you/my-emulator --jq .id
```

Sobald der Pull Request angenommen ist, steht deine Firmware im Katalog.

## Danach

- Veröffentliche Releases wie gewohnt. Vorabversionen (Pre-Releases) werden nicht aufgenommen.
- Texte und Bilder kommen aus dem Hauptzweig; um sie zu ändern, brauchst du kein Release.
- Erscheint eine neue Version nicht, steht der Grund in [status.json](https://data.frank2350.com/v2/status.json). Bis dahin bleibt die vorige Version im Katalog.
