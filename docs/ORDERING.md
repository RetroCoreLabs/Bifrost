# Ordering Bifrost rev1 from JLCPCB

The files to upload are in `hardware/kicad/rev1/Bifrost-manufacturing/`:

| File | Upload where |
|---|---|
| `Bifrost-gerbers.zip` | PCB order (gerbers + drill) |
| `bom-jlcpcb.csv` | PCBA, BOM step (27 lines, 254 parts, every line has an LCSC number) |
| `positions.csv` | PCBA, placement (CPL) step |

Board settings: 2 layers, 187 x 124.46 mm, **2.0 mm thick** (the design assumes 2.0 mm),
1 oz copper. KiCad DRC on the exported board: 0 errors, 0 warnings, 0 unconnected. Nothing is
below JLCPCB's 2-layer minimums (smallest track/gap 0.2 mm, smallest via 0.3 mm drill with a
0.15 mm ring, zones 0.5 mm from the edge).

## Part availability (checked 2026-12-17)

Every part is in JLCPCB's assembly library. Basic and Preferred Extended parts carry no extra
fee on Economic PCBA; each unique Extended part costs a feeder loading fee ($3.07 at the time
of checking).

| Part | LCSC | Type | Per board |
|---|---|---|---|
| 1k, 10k, 4.7k 0805; 10k 1206; 100 nF; 10 uF; LEDs; SS34 | C17513, C17414, C17673, C17902, C49678, C13585, C84256, C2297, C2296, C8678 | Basic | - |
| 180 ohm 1206; BAT54WS | C17924, C7502694 | Preferred Extended | - |
| 220 / 330 / 390 ohm 1206 | C17957 / C25374 / C4491 | Extended | 50 each |
| 470 uF 16 V, 330 uF 25 V | C160146, C47344178 | Extended | 2, 1 |
| AO4407A, 74HCT540 | C2841482, C547776 | Extended | 2, 1 |
| ATX 24-pin, drive power 4-pin, toggle switch | C114125, C305826, C55159907 | Extended | 1 each |
| **DIN41612 3x32 female (J1-J4)** | **C5377898** | Extended | **4** |

No Basic 1206 part exists in 220, 330 or 390 ohm. The pull-ups must stay 1206: a 180 ohm
pull-up holding a line low dissipates 5^2/180 = 139 mW, above an 0805's 125 mW rating.

## The DIN connector is the limit

JLCPCB had **16** of C5377898 in stock on 2026-12-17. A copy of JLCPCB's parts list
(jlcsearch.tscircuit.com) showed **0** on 2026-12-19; check the stock on JLCPCB's own page before
choosing, because with none in stock only options 2 and 3 are left. Each board needs 4, so:

- 4 assembled boards use all 16;
- 5 assembled boards need 20.

JLCPCB fits a part on every assembled board or on none, so it cannot fit connectors on only
some of the boards in one order. The choices are:

1. **5 PCBs, PCBA Qty 4.** Uses the 16 in stock; the 5th board comes bare (spare PCB).
2. **5 PCBs, PCBA Qty 5, J1-J4 unticked** at the BOM step. You fit all 20 connectors yourself
   (20 x 96 = 1920 joints).
3. **5 PCBs, PCBA Qty 5, fully assembled**, after pre-ordering connectors (below).

## How to pre-order the connectors

Pre-ordered parts are never shipped to you. They go into your private parts library at
JLCPCB and are used by a later PCBA order once they have arrived in JLCPCB's warehouse.

1. Sign in at jlcpcb.com and open **Parts Manager -> My Parts Lib -> Order Parts**.
2. Choose **JLCPCB Parts (pre-order)** and search for **C5377898**
   (HCTL HC-CZ254-3-32-Z-11.5-G0-F).
3. Set the quantity. Order **24**: 20 for five boards plus 4 spares.
   - JLCPCB's help says parts of the same number from different sources cannot be combined
     in one PCBA order, so pre-order the full 20 or more instead of topping up the 16 in
     public stock with 4.
   - A minimum order quantity can apply; the page shows it.
4. Add to cart -> **Secure Checkout**, enter the billing details and pay. A pre-order must be
   paid within 168 hours or it lapses.
5. Wait until the parts show as in stock in **My Parts Lib**. Parts held at LCSC arrive in a
   few days; if JLCPCB has to buy them through **Global Sourcing**, allow 9-20 business days,
   and connectors there can attract 3-30 % duty or a $20 inspection fee.
6. Place the PCB + PCBA order: upload the three files, set PCBA Qty 5, and at the BOM step
   choose the C5377898 line **from My Parts Lib** (your pre-ordered stock), not public stock.

Price at the time of checking: $1.30 each at 10-39 pcs, so 24 connectors are about $31.
Fitting them: 1920 through-hole joints x $0.0164 = about $31.50, plus $3.58 hand-soldering
labour per order. Compared with option 1, pre-ordering adds only the 4 connectors and their
joints, and every board comes back finished.

## Before paying

The full part-by-part check is in
[hardware/kicad/rev1/Bifrost-manufacturing/README.md](../hardware/kicad/rev1/Bifrost-manufacturing/README.md#manual-pin-1-and-polarity-check-before-paying).
`positions.csv` has been checked against JLCPCB's own footprints (2026-12-25) and corrected for U1,
Q1-Q2, J1-J4 and J6; D4, D6 and SW1 could not be settled by that check. Still look in JLCPCB's
placement preview, part by part. Look at pin 1 or polarity on U1 (SOIC-20),
Q1-Q2 (SOIC-8), D1-D2 (SOD-323), D3 (SMA), D4-D13 (LEDs), C1-C3 (radial electrolytics),
J1-J6 and SW1. Check that Economic PCBA accepts a 2.0 mm board with these through-hole
parts; if not, the form moves the order to Standard PCBA.

Prices, stock and fees above are from JLCPCB's site on 2026-12-17. Confirm them on the quote.
An estimate of the whole order, without the bare boards, is in [COST.md](COST.md).
