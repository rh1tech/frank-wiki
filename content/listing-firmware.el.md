---
title: Προσθήκη του firmware σας
description: Βήμα βήμα στον κατάλογο του frank2350.com, στο FRANK Boot και στο Kickstart.
---

Ο [κατάλογος firmware](https://frank2350.com/firmware) δημιουργείται από τα αποθετήρια των ίδιων των δημιουργών στο GitHub. Ρυθμίζετε το αποθετήριό σας μία φορά· μετά, κάθε νέα έκδοση που δημοσιεύετε εμφανίζεται μόνη της σε περίπου 15 λεπτά. Ο κατάλογος έχει μόνο συνδέσμους προς τα αρχεία των εκδόσεών σας στο GitHub και δεν τα αντιγράφει.

> [!NOTE]
> Ένα έργο που δημιουργήθηκε με το SDK ([Νέο firmware](new-firmware)) έχει ήδη τα αρχεία των βημάτων 1 και 3: μένει να συμπληρώσετε τα κείμενα.

## 1. Περιγράψτε το

Προσθέστε έναν φάκελο `frank/` στο αποθετήριό σας:

```
frank/firmware.json
frank/screens/1.png
frank/cover.png
```

- `firmware.json`: το όνομα και τα κείμενα.
- `screens/`: έως 12 στιγμιότυπα οθόνης, PNG ή JPEG, έως 3 MB το καθένα. Το πρώτο εμφανίζεται στη λίστα.
- `cover.png`: ένα εξώφυλλο για τον launcher Kickstart, περίπου 200×300.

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

- `slug`: ένα σύντομο όνομα με πεζά γράμματα, το ίδιο με του βήματος 4.
- `category`: `console`, `computer`, `game` ή `os`.
- `text`: μόνο τα αγγλικά είναι υποχρεωτικά. Δίπλα στο `en` μπορείτε να προσθέσετε `ru`, `uk`, `be` και `de`.
- `entries`: τι δείχνει το Kickstart. Μία εγγραφή αρκεί, εκτός αν οι εκδόσεις σας έχουν ξεχωριστό αρχείο για κάθε μηχάνημα ή παιχνίδι.
- `"launcher": false` σε μια εγγραφή: για firmware που γράφει στη μνήμη flash από τη διεύθυνση `0x10FBF000` και πάνω. Εκεί βρίσκεται το Kickstart.

Όλα τα πεδία περιγράφονται στο [σχήμα](https://github.com/rh1tech/frank-firmware/blob/main/schema/firmware.schema.json).

## 2. Ονομάστε τα αρχεία της έκδοσης

```
<board>_<name>_[video]_[clock]_<version>.uf2

m2_my-emulator_hdmi_504_1_02.uf2
```

Η σειρά των μερών είναι ελεύθερη. Η πλακέτα είναι ένας από τους [κωδικούς πλακετών](boards#board-codes) και η έκδοση είναι το tag της στο GitHub.

Αν τα αρχεία σας έχουν άλλα ονόματα, περιγράψτε τα στο `firmware.json`:

```json
"files": [
  { "match": "*-universal-*", "boards": ["M1", "M2", "Z0"] },
  { "match": "*-debug*", "skip": true }
]
```

## 3. Προσθέστε τον έλεγχο

Αντιγράψτε το [frank-catalog.yml](https://github.com/rh1tech/frank-firmware/blob/main/template/.github/workflows/frank-catalog.yml) στον φάκελο `.github/workflows/` του αποθετηρίου σας. Δεν χρειάζονται κωδικοί ή token. Σε κάθε έκδοση ο έλεγχος λέει αν θα τη δεχτεί ο κατάλογος και ποιο αρχείο παίρνει κάθε πλακέτα.

Για έλεγχο πριν από τη δημοσίευση (Node.js 20 ή νεότερο):

```sh
git clone https://github.com/rh1tech/frank-firmware
cd frank-firmware
node bin/check.js ../my-emulator/frank --repo you/my-emulator --uf2 ../my-emulator/release/*.uf2
```

## 4. Εγγραφή, μία φορά

Ανοίξτε ένα pull request στο [frank-firmware](https://github.com/rh1tech/frank-firmware) που προσθέτει το αρχείο `catalog/my-emulator/entry.json`. Ο φάκελος έχει το ίδιο όνομα με το `slug` σας.

```json
{ "repo": "you/my-emulator", "repoId": 123456789 }
```

Αυτή η εντολή εμφανίζει το `repoId`:

```sh
gh api repos/you/my-emulator --jq .id
```

Μόλις γίνει δεκτό το pull request, το firmware σας είναι στον κατάλογο.

## Μετά

- Δημοσιεύετε εκδόσεις όπως πάντα. Οι προκαταρκτικές εκδόσεις (pre-release) δεν μπαίνουν στον κατάλογο.
- Τα κείμενα και οι εικόνες λαμβάνονται από τον κύριο κλάδο· για να τα αλλάξετε δεν χρειάζεται νέα έκδοση.
- Αν μια νέα έκδοση δεν εμφανιστεί, το [status.json](https://data.frank2350.com/v2/status.json) λέει γιατί. Στο μεταξύ μένει στον κατάλογο η προηγούμενη έκδοση.
