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

## DIN connector stock

The four slot connectors (J1-J4, C5377898) are the part to watch: each board needs 4, so five
assembled boards need 20.

| Date | Stock | Source |
|---|---|---|
| 2026-12-17 | 16 | JLCPCB |
| 2026-12-19 | 0 | jlcsearch.tscircuit.com (a copy of JLCPCB's parts list) |
| 2026-12-24 | **798** ($1.39 each) | jlcsearch.tscircuit.com |

**Stock is fine now: order 5 PCBs with PCBA Qty 5, fully assembled.** Confirm at the BOM step that
JLCPCB shows 20 or more of C5377898; the order form has the live figure.

### If the stock drops below 20 again

JLCPCB fits a part on every assembled board or on none. The choices then are:

1. **5 PCBs, PCBA Qty 4** (needs 16). The 5th board comes bare (spare PCB).
2. **5 PCBs, PCBA Qty 5, J1-J4 unticked** at the BOM step. You fit all 20 connectors yourself
   (20 x 96 = 1920 joints).
3. **5 PCBs, PCBA Qty 5, fully assembled**, after pre-ordering connectors:
   1. Sign in at jlcpcb.com, open **Parts Manager -> My Parts Lib -> Order Parts**.
   2. Choose **JLCPCB Parts (pre-order)**, search **C5377898** (HCTL HC-CZ254-3-32-Z-11.5-G0-F).
   3. Order **24** (20 plus 4 spares). Parts of the same number from different sources cannot be
      combined in one PCBA order, so pre-order all 20 or more rather than topping up public stock.
      A minimum order quantity can apply.
   4. Add to cart -> **Secure Checkout** and pay within 168 hours.
   5. Wait until they show in stock in **My Parts Lib**: a few days from LCSC, 9-20 business days
      through Global Sourcing (connectors there can attract 3-30 % duty or a $20 inspection fee).
   6. In the PCB + PCBA order, choose the C5377898 line **from My Parts Lib** at the BOM step.

Pre-ordered parts are never shipped to you; they are held for your later PCBA orders.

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
JLCPCB's quote for five boards (red, 2026-12-26): PCB 15.30 + PCBA 122.32 = 137.62 USD, in [COST.md](COST.md).
