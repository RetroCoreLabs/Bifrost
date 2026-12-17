# Bifrost rev1 - JLCPCB manufacturing files

| File | Use |
|---|---|
| `Bifrost-gerbers.zip` | PCB order: copper, mask, paste, silkscreen, outline and drill |
| `bom-jlcpcb.csv` | PCBA BOM step: 27 lines, 254 parts, every line has an LCSC number |
| `positions.csv` | PCBA placement (CPL) step |
| `design-rules-check.json` | KiCad DRC report of the board the files were made from: 0 errors, 0 warnings, 0 unconnected |

Board: 2 layers, 187 x 124.46 mm, 2.0 mm thick. Order options, part availability and how to
pre-order the DIN connectors are in [docs/ORDERING.md](../../../../docs/ORDERING.md).

## Manual pin 1 and polarity check before paying

The rotations in `positions.csv` are KiCad's own. They have not been checked against
JLCPCB's part models, and JLCPCB places each part by its own model of the package. After
uploading the BOM and placement file, JLCPCB shows each model on the pads with a mark on its
pin 1. Go through every part below and check that the mark or polarity end sits where the
table says.

Directions are with the board as KiCad shows it: title along the top, power connectors on the
left.

| Part | Package | What must line up |
|---|---|---|
| U1 74HCT540 | SOIC-20 | Pin 1 dot/notch at the **top-right** corner. Pins 1-10 run right to left along the top edge. Pin 1 is GND. |
| Q1, Q2 AO4407A | SOIC-8 | Pin 1 dot at the **bottom-left**. Pins 1-3 (source) face down, pins 5-8 (drain) face up. |
| D1, D2 BAT54WS | SOD-323 | Cathode band at the **bottom** end (pad 1, PS_ON side). |
| D3 SS34 | SMA | Cathode band at the **left** end (pad 1, +5V_STBY side). |
| D4, D5, D6 status LEDs | 0805 | Cathode mark (green tab or "T" on the underside) on the **left**, the GND pad. |
| D7-D13 bus LEDs | 0805 | Cathode mark at the **bottom**, the GND pad. |
| C1, C2, C3 electrolytics | Radial 8 mm | **+ lead on the left**, so the minus stripe on the can faces **right**. |
| J1-J4 DIN41612 slots | 3x32 THT | Pin a1 at the **top**. The model must cover the whole 3x32 pad field. |
| J5 ATX 24-pin | Mini-Fit Jr 2x12 | Pin 1 at the **top of the right-hand column**. Latch ramp on the side the silkscreen shows. |
| J6 drive power 4-pin | MATE-N-LOK 1x4 | Pin 1 (+12 V) at the **top**. Chamfered housing corners match the silkscreen outline. |
| SW1 toggle | 3-pin THT | Not polarised. Check that all 3 pins land on the 3 pads. |

Also check:

- **Offset, not only rotation.** Every model should sit centred on its pads. Through-hole parts
  (C1-C3, J1-J6) are placed by the middle of their pads and should line up exactly.
- **Resistors and the 100 nF / 10 uF capacitors** are not polarised; only check that they sit on
  their pads.

## When a part is wrong

- Rotate or move it in JLCPCB's placement preview before paying, **or**
- note the reference and the angle (for example "U1 off by 180") and regenerate
  `positions.csv` with that correction, so the next order is right from the start.

Never edit `positions.csv` by hand: regenerate it from the board, with the correction, so it
stays in step with the KiCad files.

## Regenerating the files

The files were made with KiCad 9.0.7 from `../Bifrost.kicad_pcb` after a zone fill and a
clean DRC: gerbers for F/B.Cu, F/B.Paste, F/B.Silkscreen, F/B.Mask and Edge.Cuts, the
Excellon drill file, KiCad's position export rewritten in JLCPCB's CPL columns (through-hole
parts at their pad centre), and the BOM grouped by value, footprint and LCSC number.
Mounting holes H1-H14 and the solder jumper JP1 are not in the BOM.
