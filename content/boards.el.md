---
title: Πλακέτες
description: Ποιον FRANK να φτιάξετε, και οι κωδικοί πλακετών στα ονόματα αρχείων του firmware.
---

Οι τρέχουσες πλακέτες, με τους οδηγούς, τα gerber, τα BOM και τα σχηματικά τους, βρίσκονται στο [frank2350.com/hardware](https://frank2350.com/el-gr/hardware).

| Πλακέτα | Μέγεθος | Επεξεργαστής | Κατάλληλη για |
|---|---|---|---|
| [FRANK Next](https://frank2350.com/el-gr/hardware/frank-next) | 99 × 54 mm, 4 στρώσεις | RP2350B + RP2350A | Δύο επεξεργαστές, WiFi και Bluetooth |
| [FRANK PGA](https://frank2350.com/el-gr/hardware/frank-pga) | 100 × 95 mm, 2 στρώσεις | Pimoroni PGA2350 | Όλες οι έξοδοι· κόλληση στο χέρι |
| [FRANK Mini](https://frank2350.com/el-gr/hardware/frank-mini) | 85,6 × 54 mm, 4 στρώσεις | RP2350A | Σχεδόν τα πάντα, σε μέγεθος τραπεζικής κάρτας |
| [FRANK Oldskool](https://frank2350.com/el-gr/hardware/frank-oldskool) | 100 × 100 mm, 2 στρώσεις | Pimoroni PGA2350 | Για να το κολλήσετε μόνοι σας: μεγάλα εξαρτήματα, πολλές επιλογές |
| [FRANK Nano](https://frank2350.com/el-gr/hardware/frank-nano) | 42 × 35 mm, 4 στρώσεις | RP2350A | Το μικρότερο |
| [FRANK Z0](https://frank2350.com/el-gr/hardware/frank-z0) | 65 × 30 mm, 4 στρώσεις | RP2350B | Όσο ένα Raspberry Pi Zero, με ήχο για ηχείο ή ακουστικά |

## Τι έχει κάθε πλακέτα

| | Next | PGA | Mini | Oldskool | Nano | Z0 |
|---|---|---|---|---|---|---|
| HDMI | ✓ | ✓ | ✓ | ✓ ή VGA | ✓ | mini HDMI |
| VGA | | ✓ | ✓ | ✓ ή HDMI | | |
| Composite (TV) | | ✓ | | | | |
| Ήχος | codec: ηχείο, ακουστικά | DAC, line out | DAC, line out | DAC, line out | HDMI | codec: ηχείο, ακουστικά |
| USB host | 3 × USB-A | 4 × USB-A | 2 × USB-A | 4 ή 1 × USB-A | USB-C | USB-C |
| PS/2 | | ✓ | ✓ | ✓ | | |
| Χειριστήριο NES | | | ✓ | DB9 | | |
| WiFi | RM2 (και Bluetooth) | ESP-01 | ESP-01S | ESP-01 | | |
| Ρολόι (RTC) | ✓ | ✓ | ✓ | | | |
| Είσοδος κασέτας | ✓ | ✓ | ✓ | ✓ | | |
| PSRAM | 8 MB × 2 | 8 MB | 8 MB | 8 MB | 8 MB | 8 MB |

## Κωδικοί πλακετών

Το firmware μεταγλωττίζεται ανά διάταξη ακροδεκτών και τα ονόματα των αρχείων του φέρουν έναν κωδικό πλακέτας του [frank-sdk](https://github.com/rh1tech/frank-sdk), π.χ. `m2_frank-blood_hdmi_504_1_06.uf2`.

| Κωδικός | Πλακέτα |
|---|---|
| `m2` | Ακροδέκτες FRANK M2: FRANK PGA, FRANK Mini, FRANK Oldskool |
| `m1` | Ακροδέκτες Murmulator M1 |
| `nb`, `na` | FRANK Next αναθ. B, αναθ. A |
| `fn` | FRANK Nano |
| `fz` | FRANK Z0 |
| `z0` | Waveshare RP2350-PiZero |
| `af` | Adafruit Fruit Jam |
| `ol` | Olimex RP2350pc |
| `pc`, `op` | Olimex PICO-PC |
| `dv` | Pimoroni Pico DV Demo Base |

Τα παλαιότερα ονόματα προσθέτουν το τσιπ: `m2p2` είναι το M2 με RP2350, `m1p1` το M1 με RP2040.

Το υπόλοιπο όνομα δηλώνει την έξοδο βίντεο (`hdmi`, `vga`, `composite`) και το ρολόι σε MHz: `504` είναι το γρήγορο build, `252` ή `378` το ασφαλές, για όταν μια πλακέτα ή ένα τσιπ PSRAM δεν προλαβαίνει.
