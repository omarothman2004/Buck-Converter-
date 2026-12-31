# Design notes

All figures are calculated from the [LT8610 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/lt8610.pdf) with nominal part values. None have been measured.

## Output voltage

`VOUT = 0.970 V × (1 + RFB1 / RFB2) = 0.970 × (1 + 412k / 100k) = 4.97 V`

C10 (10 pF) sits across RFB1 to improve the response to load changes.

## Switching frequency

`RT = 46.5 / fSW − 5.2`, with RT in kΩ and fSW in MHz. RT1 = 88.7 kΩ gives about 495 kHz.

## Inductor current

L1 is 10 µH. Ripple is `VOUT × (1 − VOUT / VIN) / (L × fSW)`, ignoring losses. Peak current is 2 A plus half the ripple.

| Input | Ripple, peak to peak | Peak at 2 A load |
|---|---|---|
| 12 V | 0.59 A | 2.29 A |
| 24 V | 0.80 A | 2.40 A |
| 36 V | 0.86 A | 2.43 A |

Choose an inductor rated for 4 A or more.

## Start-up

C2 (10 nF) sets the soft-start time. With the typical 2 µA source current, the output takes about 5 ms to rise. R2 (100 kΩ) connects `EN` to `VIN`, so the converter starts whenever power is applied. There is no undervoltage cut-off at 12 V: the LT8610 itself can run from a much lower input.

## Component choices

| Part | Value | Purpose |
|---|---|---|
| C8 | 100 nF | High-frequency input capacitor, closest to U1 |
| C1 | 10 µF | Main ceramic input capacitor |
| C9 | 47 µF electrolytic | Bulk input capacitor, damps ringing from the supply leads |
| C3 | 4.7 µF | Decouples the internal 3.4 V supply, `INTVCC` |
| C4 | 100 nF | Boost capacitor for the top switch |
| C5, C6, C7 | 22 + 22 + 47 µF | Output capacitors |

`BIAS` connects to `VOUT`, which reduces heat in U1. `SYNC` connects to `GND`. `PG` is not used.

## Layout rules

- C8 and C1 go right beside the `VIN` and `GND` pins of U1.
- Keep the `SW` copper short, because it is the main source of noise.
- Keep `FB` and its resistors away from `SW` and L1.
- Keep the bottom layer as unbroken ground, joined to U1's exposed pad by six 0.6/0.3 mm vias.

| Net class | Nets | Track width | Via |
|---|---|---|---|
| PWR_IN | `VIN`, `GND` | 0.8 mm | 0.8/0.4 mm |
| PWR_OUT | `VOUT` | 1.2 mm | 0.8/0.4 mm |
| SW_NODE | `SW` | 1.0 mm | 0.8/0.4 mm |
| DRIVE | `BST`, `INTVCC` | 0.3 mm | 0.6/0.3 mm |
| SENSE | `EN`, `FB`, `RT`, `SS` | 0.25 mm | 0.6/0.3 mm |

These are targets. Tracks narrow where they meet the 0.5 mm pitch pins of U1.
