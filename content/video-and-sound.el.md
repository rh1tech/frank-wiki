---
title: Βίντεο και ήχος
description: HDMI, DVI, VGA και τηλεόραση composite, και από πού βγαίνει ο ήχος.
---

## Βίντεο

| Έξοδος | Πώς | Πλακέτες |
|---|---|---|
| HDMI | Το HSTX του RP2350 στα GPIO12–19 | FRANK Next, FRANK PGA, FRANK Mini, FRANK Oldskool, FRANK Nano, FRANK Z0 |
| HDMI | PIO, σε πλακέτες όπου το HSTX δεν φτάνει τους ακροδέκτες HDMI | Murmulator M1, Waveshare RP2350-PiZero |
| VGA | DAC αντιστάσεων στους ίδιους ακροδέκτες με το HDMI | FRANK PGA, FRANK Mini, FRANK Oldskool |
| Composite (TV) | Ένας ακροδέκτης, το GPIO30 στο FRANK PGA | FRANK PGA |

- HDMI και VGA μοιράζονται τα GPIO12–19: ένα build οδηγεί το ένα από τα δύο. Διαλέξτε το `.uf2` με `hdmi`, `vga` ή `composite` στο όνομα.
- Το HDMI μεταφέρει και ήχο, αλλά μερικές παλιές οθόνες δεν τα πάνε καλά με αυτά τα επιπλέον δεδομένα. Γι' αυτό τα περισσότερα firmware στέλνουν απλή εικόνα **DVI** μέχρι να επιλέξετε το HDMI ως έξοδο ήχου (**F12**).
- Το composite χρειάζεται το build των 504 MHz.
- Το FRANK Oldskool έχει είτε HDMI είτε VGA: για VGA, κλείστε τα JP3, JP4 και JP5 και βάλτε τις τιμές αντιστάσεων για VGA ([ο οδηγός του](https://frank2350.com/el-gr/hardware/frank-oldskool)).

## Ήχος

| Διαδρομή | Πλακέτες |
|---|---|
| Μέσω HDMI | Κάθε πλακέτα με HDMI |
| Codec TLV320DAC3100: ηχείο και ακουστικά | FRANK Next, FRANK Z0 |
| DAC I2S (TDA1387T, ή TDA1545A στο Oldskool) και line out με LM358 | FRANK PGA, FRANK Mini, FRANK Oldskool |
| PWM | Πλακέτες Murmulator και άλλες χωρίς DAC |

Τα περισσότερα firmware έχουν μενού ρυθμίσεων όπου επιλέγεται η έξοδος ήχου (HDMI, I2S, PWM).
