# Test plan

For a single-channel bench supply (31 V maximum) and a multimeter. **No results have been recorded yet.**

Without an oscilloscope, this plan cannot check output ripple or the `SW` waveform. Inputs above 31 V are not covered either, so the 36 V end of the range stays untested.

## 1. Before power

| Check | Expected | Result |
|---|---|---|
| Solder joints, and the direction of U1 and C9 | Matches the board markings | |
| Resistance, TP1 to TP5 (input) | Not a short once the capacitors charge | |
| Resistance, TP3 to TP5 (output) | Not a short once the capacitors charge | |

## 2. First power-up, no load

1. Set the supply to 12 V with a 100 mA current limit, output off.
2. Connect it to J1. `VIN` is the top screw. Check the polarity with the multimeter.
3. Switch on and watch the current. If it stays at the limit, or anything gets hot, switch off at once.
4. Measure from TP3 to TP5.

| Input | Expected output | Result |
|---|---|---|
| 12 V | About 4.97 V | |
| 24 V | About 4.97 V | |
| 30 V | About 4.97 V | |

## 3. Load test

Use resistors rated for at least twice the power shown. They will get hot. Raise the supply's current limit to 1.5 A for the 1 A and 2 A tests.

| Load resistor | Load current | Load power | Output at 12 V in | Output at 24 V in | Output at 30 V in |
|---|---|---|---|---|---|
| 47 Ω | 0.11 A | 0.5 W | | | |
| 10 Ω | 0.5 A | 2.5 W | | | |
| 5 Ω | 1 A | 5 W | | | |
| 2.5 Ω | 2 A | 10 W | | | |

At 12 V in and 2 A out, expect the supply to show about 1 A. Run each step for a few minutes and check that U1 and L1 do not overheat before moving on.

**Efficiency** = (output voltage × output current) ÷ (input voltage × input current).
