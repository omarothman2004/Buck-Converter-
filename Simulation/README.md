# LTspice simulation

Simulated in LTspice 26 with its built-in LT8610 model, on 18 September 2026. This is the simulation the first version of the board was designed from.

| File | Contents |
|---|---|
| `12-5_Buck Converter.asc` | LTspice schematic. Open this and press Run |
| `12-5_Buck Converter.log` | Run log, with the Windows username removed |
| `12-5_Buck Converter.op.raw` | Operating point |
| `startup.png` | Plot made from the saved waveform data |

The full waveform file (`.raw`, 92 MB) is not included because of its size. LTspice creates it again on each run.

## Saved run

![Start-up waveforms](startup.png)

The input is set to rise to 12 V over 35 ms, but this run was stopped at 14.9 ms, when the input had only reached 5.1 V. It shows the converter starting up, not regulating:

| At 14.9 ms | Value |
|---|---|
| Input voltage | 5.1 V |
| Output voltage | 4.8 V, still following the input |
| Load current | 1.9 A into 2.5 Ω |

It does **not** show the 5 V output, ripple or efficiency at 12 V in. A run past 35 ms is needed for those.

## Differences from the current board

| Item | Simulation | Current board |
|---|---|---|
| RFB1 | 425 kΩ | 412 kΩ |
| RT resistor | 100 kΩ (`Rtrack`) | 88.7 kΩ (`RT1`) |
| C10, across RFB1 | Not fitted | 10 pF |
| Input capacitors | None | C1 10 µF, C8 100 nF, C9 47 µF |
| L1 | 10 µH, Coilcraft SER2915L-103, 1.5 mΩ | 10 µH, Sunlord SWPA8040S footprint |
