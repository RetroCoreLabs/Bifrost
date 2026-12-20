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

Bifrost terminates the bus exactly as ND's own termination sheet says. The sheet is quoted
here because it is the only ND document that gives the resistor values.

**Source 1 - Norsk Data, "ND-100 / General Product Information - ND-100-BUS termination",
880630 (30 June 1988), 2 pages** (typed out in NDInsight
`SINTRAN/Devices/BusSignals/ND-100-BUS-TERMINATION.md`). ND's text, word for word:

> Every Control-line is terminated by four resistors, one 180 Ω to +5V and one 390 Ω to Ground
> at each end (DIL-resistor packs), except for BREF (Ca12), BDRY (Ca19), BINACK (Cb19),
> BMCL (Cb20), BMEM (Cc20) and BMINH (Cb23) which are terminated by 180 Ω/390 Ω to +5VStb/GND
> (SIL-resistor packs).
>
> The multiplexed Data and Address-BUS (BD 0-23) are terminated by 220 Ω/330 Ω to +5V/GND
> (DIL-resistor packs).

The drawing on the same page shows one resistor to the supply and one to ground at **both**
ends of the bus, labelled "+5V for DIL-resistorpacks, +5VStb for SIL-resistorpacks". The pin
table on the sheet heads its resistor columns "2X-Ω" (each value fitted twice, once per end) and
gives the DC level to measure on every line: 3.0 V on BD0-23, 3.4 V on the control lines.

**Source 2 - ND-06.016.01 NORD-100 Input/Output System (1980), Appendix F, p. 213 (F-1)**, as
read in NDInsight `ND-100-BUS-CYCLES.md` and LOKI `docs/HARDWARE.md` (the PDF is a scan
without a text layer, so this is a reading, not an extracted quote):

> Logical "0" - 2.4 to 5.0 V; Logical "1" - 0 to 0.5 V. The normal TTL noise margins are
> assumed, but it is recommended to use receivers with hysteresis on sensitive inputs,
> especially on signals that are at "1" while the data bus switches. Maximum load = 0.8 mA for
> each slot.

So every bus line is active low, and anything Bifrost hangs on the bus itself (the LED buffer
below) must stay far under 0.8 mA per line. The "Bus Termination Circuitry" figure in
ND-06.016.01 is about ending a bus cycle on timeout, not about these resistors.

### What Bifrost fits

One bank left of slot 1 and one right of slot 4, a pull-up and a pull-down per line per end,
1206 thick-film (250 mW), UNI-ROYAL:

| Group | Lines | Pull-up | Pull-down | Supply | Left bank (pull-up / pull-down) | Right bank | Rests at |
|---|---|---|---|---|---|---|---|
| Data / address | BD0-BD23 (24) | 220 Ω | 330 Ω | +5V | R101-R124 / R151-R174 | R201-R224 / R251-R274 | 3.0 V |
| Control | LOAD, BREQ, RESTART, RUN, BINT10, CONTINUE, BINT11, BINT12, STOP, BINT13, SEMRQ, BLANK, BINT15, BINPUT, BPARERR, BDAP, BIOXE, BAPR, BERROR, BCRQ (20) | 180 Ω | 390 Ω | +5V | R126-R141, R144, R145, R148, R149 / R176-R191, R194, R195, R198, R199 | same +100 | 3.4 V |
| Control on standby | BREF, BDRY, BINACK, BMCL, BMEM, BMINH (6) | 180 Ω | 390 Ω | +5V standby | R125, R142, R143, R146, R147, R150 / R175, R192, R193, R196, R197, R200 | same +100 | 3.4 V |
| Not terminated | PA0-PA3, IN/OUTCONTR, IN/OUTIDENT, IN/OUTGRANT | - | - | - | - | - | - |

BCRQ is marked "Not Used" on the sheet but is still terminated there, so Bifrost terminates
it too. BINT14 has no C-connector pin. The daisy chains and PA0-3 are point-to-point and
unterminated, as on the sheet.

### Card position code PA0-PA3

PA0 Cc13, PA1 Ca13, PA2 Cc14, PA3 Ca14. Each slot ties them to +5V (1) or GND (0) as
ND-06.026.1 ND-110 Functional Description p123 gives it:

> The card position code lines PA0 - PA3 are connected to +5V and 0V according to the
> following table. [PA0 PA1 PA2 PA3 = 0000 rightmost, 0001 rightmost - 1, 0010 rightmost - 2,
> binary sequence; rightmost = card position furthest from CPU.] The PA0-3 signal lines were
> previously used by memory cards, but are now no longer used.

| Slot | PA0 Cc13 | PA1 Ca13 | PA2 Cc14 | PA3 Ca14 |
|---|---|---|---|---|
| J1 (CPU, leftmost) | 0 | 0 | 1 | 1 |
| J2 | 0 | 0 | 1 | 0 |
| J3 | 0 | 0 | 0 | 1 |
| J4 (rightmost) | 0 | 0 | 0 | 0 |

The bit order is the table read literally (PA3 changes first). It comes from the manual's
text; ND's own backplanes have not been measured to confirm it. ND-06.016.01 and ND-11.020.01
also say PA define the device numbers of the analog and digital process interfaces. No CPU,
SCSI or SMD controller found so far reads them, and LOKI does not.

The resting levels follow from the values:

\[ V_{BD} = 5 \cdot \frac{330}{220 + 330} = 3.0\ \text{V}, \qquad V_{ctl} = 5 \cdot \frac{390}{180 + 390} \approx 3.42\ \text{V} \]

### Drive current a card needs

With both ends fitted, a driver sees two pull-ups and two pull-downs in parallel (90 Ω / 195 Ω
on a control line, 110 Ω / 165 Ω on BD). To hold a line at 0.4 V:

\[ I_{ctl} = \frac{5 - 0.4}{90} - \frac{0.4}{195} \approx 49\ \text{mA}, \qquad I_{BD} = \frac{5 - 0.4}{110} - \frac{0.4}{165} \approx 39\ \text{mA} \]

This is why ND's cards use 7438/7407 (48 mA) on control lines and 74S240/74AS648 on BD, and why
LOKI uses strong drivers (LOKI `docs/HARDWARE.md`).

### Power in the terminators

Idle (all lines high), both ends:

\[ I_{+5V} = 24 \cdot 2 \cdot \frac{5}{550} + 20 \cdot 2 \cdot \frac{5}{570} \approx 0.44 + 0.35 \approx 0.79\ \text{A} \]

\[ I_{+5VSB} = 6 \cdot 2 \cdot \frac{5}{570} \approx 0.105\ \text{A} \]

A control line held low puts \( 5^2 / 180 \approx 139\ \text{mW} \) into each 180 Ω resistor,
a BD line \( 5^2/220 \approx 114\ \text{mW} \) into each 220 Ω: within the 250 mW rating
of a 1206 even if a line is held low indefinitely.

### Compared with ND's own Compact backplane (print 324409)

Photos of two 12-slot ND Compact backplanes were traced (NDInsight
`SINTRAN/Devices/BusSignals/ND-Compact-Backwiring/README.md`):

- Bus lines join the same pin in every slot, as on Bifrost. ND swaps the layer at every
  connector (the pin is the via); Bifrost keeps each line in one lane. Electrically the same.
- The chains have one link per chain per slot pair; at the ends the links go round the resistor
  packs. Bifrost has the same one link per gap. The direction on the Compact is not visible in the
  photos.
- Per end ND fits seven SIL packs: three 220/330 (BD0-23), three 180/390 (20 control lines,
  4 positions unused), one flat 180/390 pack for the six standby lines. Each standing pack is 16 of
  Bifrost's resistors, the flat pack 12: 100 per end, the same as R101-R200 / R201-R300.
- ND places each bank between the last two slots; Bifrost places it beyond the end slot.

## Daisy chains

Three chains run from slot to slot instead of being bussed: IDENT (row 22), GRANT (row 23) and
CONTR (row 21). On every one the OUT pin of a slot (row c) goes to the IN pin of the next slot
(row a), read from the netlist:

| Link | CONTR | IDENT | GRANT |
|---|---|---|---|
| Slot 1 IN (a21, a22, a23) | R301, 10 k to +5V standby | R302, 10 k to +5V standby | R303, 10 k to +5V standby |
| Slot 1 OUT to slot 2 IN | J1 c21 to J2 a21 | J1 c22 to J2 a22 | J1 c23 to J2 a23 |
| Slot 2 OUT to slot 3 IN | J2 c21 to J3 a21 | J2 c22 to J3 a22 | J2 c23 to J3 a23 |
| Slot 3 OUT to slot 4 IN | J3 c21 to J4 a21 | J3 c22 to J4 a22 | J3 c23 to J4 a23 |
| Slot 4 OUT (c21, c22, c23) | open | open | open |

The links carry no resistors, as ND's termination sheet has none on these lines. Each one is a
point-to-point track of one slot pitch, driven by the card before it.

### With a CPU card in slot 1

The CPU is the head of the chains and has no IN pins. Checked on 2026-12-20 against the netlists
of ODIN rev1 and LOKI rev1 and against the ND-120 notes (nd-120
`Verilog/docs/nd-bus-interface-3202d.md`); nothing was measured or simulated.

- **IDENT and GRANT reach slot 2 as they should.** The CPU drives OUTIDENT on c22 and OUTGRANT on
  c23, the pins Bifrost links to slot 2's a22 and a23.
  - ODIN: a 74AHCT125 on +5 V (U15) with both enables tied to ground, so both lines are driven
    high or low at all times. Its inputs have 10 k to +3.3 V, so the lines rest high (inactive)
    until the FPGA is configured.
  - ND-120 CPU 3202D, from the notes: OUTIDENT on C22 from a 3-state 74F241 with a pull-up on the
    CPU board, OUTGRANT on C23 from a gate whose chip type the notes do not give.
  - LOKI in slot 2 has 1 kΩ to +5 V on INIDENT (with 100 pF) and on INGRANT, and passes both on
    to slot 3 through its own 74AHCT125 on +5 V.
- **R301-R303 do nothing with a CPU in slot 1**: they sit on pins a CPU does not have. They hold
  the IN pins inactive when a device card stands in slot 1 with no CPU.

### CONTR is not driven: as designed

With a CPU in slot 1 nothing drives the CONTR chain, and slot 2's INCONTR (a21) floats.

- ND marks INCONTR, OUTCONTR and BCRQ as "future extensions" (source and user code E in the
  backplane table of ND-06.016.01, NORD-100 Input/Output System). No bus cycle in ND's manuals
  uses them.
- The 3202D has no CONTR pins. ODIN leaves a21 and c21 unconnected.
- LOKI joins a21 to c21 with a 0 Ω resistor (R25) and reads neither pin: the net goes only to its
  logic analyser header. With LOKI cards in the slots the chain is one floating net along the
  backplane, with no logic input on it.

**This is the intended design and is not to be changed** (Ronny Hansen, 2026-12-20): no pull-up
and no driver is to be added to the CONTR links in a later revision, because no card uses the
chain. The links themselves stay, so the backplane remains wired as ND's.

## Bus monitor LEDs

Seven red LEDs show the bus lines that are most useful when bringing up a card: BMCL, BINT10,
BINT11, BINT12, BINT13, BINT15 and BREQ. A LED is **lit while its line is asserted (low)**.
They sit in a row below the slot-1 terminator bank, labelled MCL I10 I11 I12 I13 I15 REQ.

- U1 74HCT540 (Nexperia 74HCT540D,653, LCSC C547776), an inverting octal buffer: a low bus line
  gives a high output, which lights the LED through 1 kΩ (R304-R310, red NCD0805R1, D7-D13).
  Both enables and the spare input are tied to GND; the spare output is open. C25 100 nF decouples it.
  U1 is a JLCPCB **extended** part (one-off loading fee); everything else in the block is basic.
- Input load: HCT inputs leak at most ±1 µA, nothing against ND's 0.8 mA per slot. The LEDs
  only read the bus; U1 never drives it.
- U1 runs on **+5V, not standby**. The control lines (BINT, BREQ) are terminated to +5V and fall
  to 0 V when +5V is off; a buffer on standby would then light every LED as "asserted". On +5V
  the row is simply dark in ATX standby.
- BMCL is terminated to +5V standby, so it stays at 3.4 V while +5V is off. R311 (10 kΩ) in
  series limits the current into U1's input clamp to about
  \( (3.4 - 0.5)/10\,\text{k}\Omega \approx 0.3\ \text{mA} \).
- LED current (V_F about 2.0 V typical, V_OH about 4.8 V at this load):
  \( (4.8 - 2.0)/1\,\text{k}\Omega \approx 2.8\ \text{mA} \) per LED, about 20 mA for all
  seven, well inside the 74HCT540's supply and output limits.
- No pulse stretcher: a BMCL or BREQ pulse of a few microseconds is too short to see. Interrupt
  requests are held until the CPU answers with IDENT, so a stuck BINT stays lit.
- D6 (yellow KT-0805Y, R312 1 kΩ) on +5V standby sits with the power LEDs (D4 green +5V,
  D5 red +12V) and is lit whenever standby power is present: ATX 5VSB, or +5V through D3 on
  the Molex input. It adds about 3 mA to the standby load.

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
- DRC (KiCad 9 CLI, zones filled, schematic parity on): 0 errors, 0 warnings, 0 unconnected,
  0 parity differences.
- Every bus net, chain link and PA code checked against the netlist.
- The daisy chains followed from a CPU in slot 1 into slot 2, against the netlists of ODIN rev1 and
  LOKI rev1 (2026-12-20): see "Daisy chains".

## Not verified

- Stock of every part at JLCPCB (looked up on LCSC; confirm in the JLCPCB part search).
- The MTS-102 footprint is drawn from the CAX MTS-series drawing (C55159897 sheet; the
  straight part C55159907 had no drawing online).
- Mating of the HCTL female with LOKI's HCTL male right-angle connector by hand.
- POW.SENSE polarity expected by a CPU card.
