# Buck (Step-Down) DC-DC Converter (LT8610)

A 2-layer switch-mode converter that steps a 12–36 V DC input down to 5 V at up to 2 A. It is built around the Analog Devices LT8610, which has both power switches inside the chip.

**Status:** layout in final checks. Not yet built or tested, so the performance figures below are calculated, not measured.

> **Do not order from these gerbers yet.** They match the PCB file, but three tracks still need rerouting first. See [Open items](#open-items).

## Specification

| Parameter | Value |
|---|---|
| Input voltage | 12–36 V DC |
| Output voltage | 4.97 V (5 V nominal) |
| Output current | 2 A (design target) |
| Switching frequency | About 495 kHz |
| Peak inductor current at 2 A | About 2.4 A |
| Controller | Analog Devices LT8610, MSOP-16 with exposed pad |
| Board | 2 layers, 68 × 26 mm, 1.6 mm FR-4, 1 oz copper |

## Open items

| Track | Now | Needed |
|---|---|---|
| `VIN`, C8 to U1 pins 5 and 6 | 0.15 mm wide, and carries all the converter's input current | A solid `VIN` copper area over the C8 pad and both pins |
| `VOUT` to J2 | One 0.8/0.4 mm via, placed in the C6 pad, carries the full 2 A | A track at least 1.2 mm wide on the top layer, passing below C7 |
| `INTVCC`, U1 pin 13 to C3 | Loops under U1 through two vias | A direct track on the top layer, with BIAS (pin 14) moved to the bottom layer |

## How it works

1. **Top switch on:** the LT8610 connects the input to L1, and the inductor current rises.
2. **Top switch off:** the bottom switch turns on, and L1 keeps supplying the output as its current falls.
3. **Regulation:** RFB1 and RFB2 divide the output down to 0.970 V at the `FB` pin. The LT8610 adjusts its switching to hold it there.

The input and output share one ground, so this converter is **not isolated**.

## Connections

Viewed from the top, with J1 on the left:

| Connector | Screw | Net |
|---|---|---|
| J1 (input) | Top | `VIN`, 12–36 V |
| J1 (input) | Bottom | `GND` |
| J2 (output) | Top | `GND` |
| J2 (output) | Bottom | `VOUT`, +5 V |

There is no reverse-polarity protection. Check polarity with a multimeter before connecting anything.

Test points: TP1 `VIN`, TP2 `SW`, TP3 `VOUT`, TP4 `FB`, TP5 `GND`.

## Documentation

- [Design notes](Docs/design-notes.md): calculations, component choices and layout rules
- [Test plan](Docs/test-plan.md): first power-up using a bench supply and multimeter
- [Manufacturing](Docs/manufacturing.md): board settings, parts and checks
- [Simulation](Simulation/README.md): LTspice files, and how they differ from the current board
- [Changelog](Docs/changelog.md): what changed from the first version and why

## Repository structure

| Folder | Contents |
|---|---|
| `Design Files/` | KiCad project, schematic, PCB and autorouter files |
| `Design Files/production/` | Gerbers, BOM, placement file and netlist |
| `Design Files/Buck Converter-backups/` | KiCad backups of earlier versions, for reference only. Do not manufacture from them |
| `Docs/` | Design documentation and DRC reports |
| `Simulation/` | LTspice schematic and results |
| `Silkscreen/` | Logo image files |
| `Plugins/` | KiCad plugins used, by their own authors |

These files in `Design Files/` are from the first version and do not match the current board: `bom.csv`, `buckconvertertop.png` and `buckconverterbottom.png`.

## Tools

Designed in KiCad 10. Open `Design Files/Buck Converter.kicad_pro`. Released under the [MIT License](LICENSE).
