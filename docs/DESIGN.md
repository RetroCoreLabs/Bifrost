# Bifrost rev1 - design notes

## Sources

- ND-100-BUS-C-CONNECTOR.md and ND-100-BUS-TERMINATION.md (NDInsight, from ND's
  termination sheet 880630 and ND-06.016.01 NORD-100 I/O System).
- LOKI rev1 board (`J1`, DIN 41612 type R right-angle male) for the mating geometry.

## Connector orientation

LOKI's male connector has its row A tails nearest the card edge, so row A is the contact row
nearest the card surface. In the crate the component side faces right, so seen from the card
side of the backplane: **row a left, b middle, c right; pin 1 at the top**. Bifrost's sockets
are placed that way (KiCad footprint pad `a1` top-left of each socket). The HCTL drawing puts
the mounting holes 0.30 mm off row b towards row a; the footprint matches it.

## Signal table (per slot)

| Rows | a | b | c |
|---|---|---|---|
| 1, 11, 24, 32 | GND | GND | GND |
| 2, 31 | +5V | +5V | +5V |
| 3-10 | BD1,3..15 | BD16-23 | BD0,2..14 |
| 12 | BREF* | LOAD | BREQ |
| 13 | PA1 | RESTART | PA0 |
| 14 | PA3 | RUN | PA2 |
| 15 | BINT10 | CONTINUE | BINT11 |
| 16 | BINT12 | STOP | BINT13 |
| 17 | SEMRQ | BLANK | BINT15 |
| 18 | BINPUT | BPARERR | BDAP |
| 19 | BDRY* | BINACK* | BIOXE |
| 20 | BAPR | BMCL* | BMEM* |
| 21 | INCONTR | BERROR | OUTCONTR |
| 22 | INIDENT | BCRQ | OUTIDENT |
| 23 | INGRANT | BMINH* | OUTGRANT |
| 25 / 26 / 27 | +15V / AN.RET / -15V (bussed between slots, no source on the board) | | |
| 28 | +12V | +12V | +12V |
| 29 | POW.SENSE | POW.SENSE | POW.SENSE |
| 30 | +5V standby | +5V standby | +5V standby |

`*` = terminated to +5V standby instead of +5V.

## Termination

Both ends of the bus, as ND does: a bank left of slot 1 and a bank right of slot 4.
Every terminated line has its own pull-up and pull-down (1206, 250 mW):

- BD0-23: 220 ohm / 330 ohm (rests at 3.0 V).
- 26 control lines: 180 ohm / 390 ohm (rests at 3.4 V).

Idle current on +5V:

\[ 24 \cdot 2 \cdot \frac{5}{550} + 26 \cdot 2 \cdot \frac{5}{570} \approx 0.44 + 0.46 \approx 0.9\ \text{A} \]

A control line held low puts \( 5^2 / 180 \approx 139\ \text{mW} \) into each 180 ohm resistor,
a BD line \( 5^2/220 \approx 114\ \text{mW} \) into each 220 ohm: within the 250 mW rating
of a 1206 even if a line is held low indefinitely.

## Power entry

- J5 ATX 24-pin (Molex Mini-Fit Jr 39288240): +5V pins 4, 6, 21, 22, 23; +12V 10, 11;
  +5VSB 9 -> +5V standby; PWR_OK 8 -> JP1 -> POW.SENSE; PS_ON# 16 -> SW1.
  3.3 V, -12 V and pin 20 are not used.
- J6 drive 4-pin (TE 350211-1): pin 1 +12V, 2/3 GND, 4 +5V (industry pinout; the
  shroud is keyed). Q1/Q2 (AO4407A) switch +5V/+12V; their gates are pulled to the source
  by 10k and pulled low through BAT54WS diodes when SW1 grounds PS_ON#. With ATX alone the
  diodes keep the PSU's PS_ON# pull-up away from the FET gates.
- D3 (SS34) feeds +5V standby from +5V for the Molex input; with ATX, +5VSB feeds it.
- Bulk: 2 x 470 uF on +5V (one each end), 330 uF/25 V on +12V, plus 100 nF; 10 uF +
  100 nF on +5V at every slot.

Using both inputs from two different supplies parallels them through Q1/Q2 - don't.

## Layout

- 2 layers, 2.0 mm, 1 oz. 187 x 124.5 mm. Rules: 0.2 mm track / 0.2 mm clearance,
  vias 0.6/0.3 (signals) and 0.8/0.4 (power).
- Socket pads are 1.5 mm (1.0 mm drill, HCTL recommends 1.0 mm holes) so a 0.2 mm track
  passes between rows on each layer.
- Bus routing is regular: every bussed line runs straight across all four slots in the gap
  next to its own pin row, at 1.05 mm from the row, on the front or the back, with a short
  stub into each pin. Each row has four such lanes (two above, two below); no row needs more
  than three. At each end the lanes drop to the back and run under the terminator bank to
  their resistor pair.
- Daisy-chain links (rows 21-23) are short front tracks from c of slot n to a of slot n+1.
- Power rows are bars through their own pins on both layers: +12V 3 mm, +5V 1.6 mm,
  +5V standby 1 mm. The front layer carries a +5V pour across the top strip, the power
  column and the bottom strip; both layers are otherwise filled with GND.
- Current estimates (IPC-2221, 10 C rise, 35 um copper): 2 mm track about 4 A, 3 mm bar
  about 5.3 A per layer, 0.4 mm via about 1.9 A. +12V from J5 runs on one 2 mm track and
  three vias (about 4-6 A); +5V runs in the pours.

### Silkscreen

- Back: Bifrost logo (`Bifrost:Bifrost_Logo_46mm`, LOGO1, 46 x 9.5 mm, from `assets/Bifrost.svg`)
  and "Copyright Ronny Hansen, 2026", in the strip between H3 and H10 along the bottom edge.
- Front: bridge emblem (`Bifrost:Bifrost_Bridge_14mm`, LOGO2, 14 x 9.8 mm, from
  `assets/Bifrost-Bridge.svg`) left of the title text; title line carries rev1 and 2026-12.
- Smallest logo stroke is about 0.5 mm (subtitle letters), above JLCPCB's 0.15 mm silk minimum.

## Mechanics

- Cards stand on the sockets with nothing else holding them. Ten M3 holes above and below
  the slot row are for 3D-printed card-guide rails sized for LOKI cards; four M3 corner
  holes for standoffs.
- Real ND cards (367 x 280 mm, A/B/C connectors) need a crate and the B plug (front panel,
  backwiring PROM): that is a possible V2, not this board.

## Checks done

- ERC (KiCad 9 CLI): 0 errors, 0 warnings.
- DRC (KiCad 9 CLI, zones filled): 0 errors, 0 warnings, 0 unconnected.
- Every bus net, chain link and PA code checked against the netlist.

## Not verified

- Stock of every part at JLCPCB (looked up on LCSC; confirm in the JLCPCB part search).
- The MTS-102 footprint is drawn from the CAX MTS-series drawing (C55159897 sheet; the
  straight part C55159907 had no drawing online).
- Mating of the HCTL female with LOKI's HCTL male right-angle connector by hand.
- POW.SENSE polarity expected by a CPU card.
