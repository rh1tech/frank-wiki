---
title: Γλωσσάρι
description: RP2350, PSRAM, HSTX, PIO, BOOTSEL, UF2 και οι άλλες λέξεις του FRANK.
---

| Λέξη | Τι σημαίνει |
|---|---|
| RP2350 | Ο μικροελεγκτής της Raspberry Pi σε κάθε τρέχουσα πλακέτα FRANK: δύο πυρήνες Cortex-M33, εδώ έως τα 504 MHz. Το **RP2350A** έχει 30 GPIO, το **RP2350B** 48. |
| RP2040 | Ο προκάτοχός του (το τσιπ του Pico)· παλαιότερες πλακέτες Murmulator. |
| PGA2350 | Η μονάδα της Pimoroni με RP2350B, 16 MB flash και 8 MB PSRAM σε πλέγμα ακίδων, που μπαίνει σε βάση στα FRANK PGA και FRANK Oldskool. |
| PSRAM | 8 MB επιπλέον RAM δίπλα στο τσιπ· τη χρειάζονται οι περισσότεροι εξομοιωτές και μεταφορές παιχνιδιών. |
| HSTX | Η σειριακή έξοδος υψηλής ταχύτητας του RP2350, που οδηγεί το HDMI. |
| PIO | Τα προγραμματιζόμενα μπλοκ I/O του RP2350: βίντεο, PS/2, PIO-USB, I2S. |
| PIO-USB | Θύρα USB host φτιαγμένη με PIO (FRANK Nano, FRANK Z0). |
| BOOTSEL | Η λειτουργία μονάδας USB της boot ROM, για εγγραφή firmware: κρατήστε το BOOT καθώς συνδέετε το USB. |
| UF2 | Η μορφή αρχείου του firmware: αντιγράφεται στη μονάδα BOOTSEL ή φορτώνεται με το `picotool`. |
| M1, M2 | Οι διατάξεις ακροδεκτών του Murmulator· το M2 είναι η κοινή διάταξη των FRANK PGA, Mini και Oldskool. Δείτε [Κωδικοί πλακετών](boards#board-codes). |
| MURR | Το SDK στο οποίο βασίζονται τα firmware (παλιότερα frank-sdk): δείτε το [SDK](sdk). |
| Kickstart | Το [frank-kickstart](https://github.com/rh1tech/frank-kickstart), launcher για firmware στην κάρτα SD. |
