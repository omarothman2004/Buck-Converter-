# Manufacturing

> **Not ready to order.** Finish the [open items](../README.md#open-items), run DRC, and export new gerbers first.

## Board settings

| Setting | Value |
|---|---|
| Layers | 2 |
| Size | 68.05 × 26.00 mm |
| Thickness | 1.6 mm, FR-4 |
| Copper | 1 oz |
| Smallest track and gap | 0.15 mm / 0.15 mm |
| Smallest via | 0.6 mm pad, 0.3 mm drill |
| Mounting holes | Four M2 (2.2 mm), centres 61 × 19 mm apart |

## Parts

The schematic gives values without voltage ratings, so use this table when choosing parts. JLCPCB part numbers have not been chosen yet.

| Reference | Value | Rating | Package |
|---|---|---|---|
| U1 | LT8610 | – | MSOP-16, exposed pad |
| L1 | 10 µH | 4 A | Sunlord SWPA8040S |
| C1 | 10 µF ceramic | 50 V | 1210 |
| C8, C4 | 100 nF ceramic | 50 V | 0805 |
| C9 | 47 µF electrolytic | 50 V | 6.3 × 7.7 mm |
| C2 | 10 nF ceramic | 50 V | 0805 |
| C3 | 4.7 µF ceramic | 25 V | 0805 |
| C5, C6 | 22 µF ceramic | 25 V | 1210 |
| C7 | 47 µF ceramic | 16 V | 1210 |
| C10 | 10 pF ceramic | 50 V | 0805 |
| RFB1 | 412 kΩ, 1% | – | 0805 |
| RFB2, R2 | 100 kΩ, 1% | – | 0805 |
| RT1 | 88.7 kΩ, 1% | – | 0805 |
| J1, J2 | 2-way screw terminal, 5.08 mm | – | Phoenix MKDS 1.5 |

TP1–TP5 are bare pads and need no parts.

## Checks before ordering

- DRC shows no errors and no unconnected pads.
- Zones are refilled (press **B**) before the gerbers are exported.
- The preview shows `VIN` beside the top screw of J1 and `VOUT` beside the bottom screw of J2.
- In the assembly preview, pin 1 of U1 and the polarity of C9 match the board markings.
