---
title: Listing your firmware
description: Get your firmware into the catalogue on frank2350.com, FRANK Boot and Kickstart, step by step.
section: firmware
weight: 7
---

The [firmware catalogue](https://frank2350.com/firmware) is built from the authors' own GitHub repositories. You set your repository up once; after that, every release you publish appears by itself within about 15 minutes. The catalogue only links to the files on your GitHub releases, it does not copy them.

> [!NOTE]
> A project made with the SDK ([A new firmware](new-firmware)) already has the files of steps 1 and 3: fill in the texts.

## 1. Describe it

Add a `frank/` folder to your repository:

```
frank/firmware.json
frank/screens/1.png
frank/cover.png
```

- `firmware.json`: the name and the texts.
- `screens/`: up to 12 screenshots, PNG or JPEG, up to 3 MB each. The first one is shown in the list.
- `cover.png`: a cover for the Kickstart launcher, about 200×300.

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

- `slug`: a short name in lower case, the same as in step 4.
- `category`: `console`, `computer`, `game` or `os`.
- `text`: only English is required. `ru`, `uk`, `be` and `de` can be added beside `en`.
- `entries`: what Kickstart lists. One is enough, unless your releases have a separate file for each machine or game.
- `"launcher": false` in an entry: for firmware that writes to flash at `0x10FBF000` or above. Kickstart lives there.

All the fields are in the [schema](https://github.com/rh1tech/frank-firmware/blob/main/schema/firmware.schema.json).

## 2. Name the release files

```
<board>_<name>_[video]_[clock]_<version>.uf2

m2_my-emulator_hdmi_504_1_02.uf2
```

The parts can be in any order. The board is one of the [board codes](boards#board-codes), and the version is the tag of the release.

If your files are named differently, describe them in `firmware.json`:

```json
"files": [
  { "match": "*-universal-*", "boards": ["M1", "M2", "Z0"] },
  { "match": "*-debug*", "skip": true }
]
```

## 3. Add the check

Copy [frank-catalog.yml](https://github.com/rh1tech/frank-firmware/blob/main/template/.github/workflows/frank-catalog.yml) to `.github/workflows/` in your repository. It needs no passwords or tokens. On every release it says whether the catalogue will take it and which file each board gets.

To check before you publish (Node.js 20 or newer):

```sh
git clone https://github.com/rh1tech/frank-firmware
cd frank-firmware
node bin/check.js ../my-emulator/frank --repo you/my-emulator --uf2 ../my-emulator/release/*.uf2
```

## 4. Register, once

Open a pull request to [frank-firmware](https://github.com/rh1tech/frank-firmware) that adds the file `catalog/my-emulator/entry.json`. The folder is named after your `slug`.

```json
{ "repo": "you/my-emulator", "repoId": 123456789 }
```

This prints the `repoId`:

```sh
gh api repos/you/my-emulator --jq .id
```

When the pull request is merged, your firmware is in the catalogue.

## After that

- Publish releases as usual. Pre-releases are not listed.
- Texts and pictures are taken from the main branch; changing them needs no release.
- If a new version does not appear, [status.json](https://data.frank2350.com/v2/status.json) says why. The previous version stays listed meanwhile.
