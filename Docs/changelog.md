# Changelog

## Current version (December 2026)

**Fixed**
- U1 had the wrong package and pin numbers, which would have shorted the input to ground. It is now an MSOP-16 with the datasheet pinout.
- Added input capacitors C1, C8 and C9. The first version had none.
- Added the output connector, J2.
- Replaced L1 with an 8 × 8 mm inductor that can carry the peak current.
- Removed RLOAD1, which would have dissipated 10 W in a 1206 resistor.

**Changed**
- Small parts moved from 0201 to 0805, so they can be soldered and reworked by hand.
- RFB1 is now 412 kΩ, a standard value, instead of 425 kΩ.
- RT1 is now 88.7 kΩ, for about 495 kHz.
- Added C10 across RFB1.
- New layout on a 68 × 26 mm board, with evenly placed mounting holes.

**DRC reports**
- `DRC_1.rpt`: the first version of the board.
- `DRC_2.rpt`: the new layout. Its six annular-width errors have since been fixed by changing those vias to a 0.3 mm drill. No DRC report of the current files is included yet.

## First version (September 2026)

Original schematic and layout. Kept in `Design Files/Buck Converter-backups/` for reference only.
