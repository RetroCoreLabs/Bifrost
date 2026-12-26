# What a Bifrost rev1 backplane costs to make

## JLCPCB's quote (2026-12-26)

JLCPCB's order page on 2026-12-26 for **five boards**, **red** solder mask, with JLCPCB fitting the
parts in the BOM. All sums are US dollars. Shipping, customs and tax are not included. How to order is
in [ORDERING.md](ORDERING.md).

| What | 5 boards | Per board |
|---|---|---|
| Bare boards, 187 x 124.46 mm, 2 layers, 2.0 mm thick, red | 15.30 | 3.06 |
| Assembly and parts (PCBA) | 122.83 | 24.57 |
| **Total** | **138.13** | **27.63** |

A power supply (ATX or a drive power lead) and the cards are not part of the backplane.

The line-by-line split of the PCBA price was not recorded. The estimate below (made before the
quote, from JLCPCB's published Economic PCBA fees) shows where the money goes; it came to 140.42 for
assembly and parts, close to the quoted 122.83.

## The estimate made before the quote (2026-12-20)

An estimate for **five boards** with JLCPCB fitting every part, made before the board was quoted.

| What | 5 boards | Per board |
|---|---|---|
| Bare boards, 187 x 124.46 mm, 2 layers, 2.0 mm thick | not estimated (quoted 15.30 above) | |
| Assembly and parts, every part fitted, at Economic PCBA fees | 140.42 | 28.08 |

- **SW1, the power switch (C55159907), has no price in the list used here.** It is counted as fitted
  but not priced.
- **Economic or Standard PCBA.** At Standard PCBA fees the setup is 25.56, the stencil 8.21 and the
  feeder fee 1.53 for each of the 23 part numbers, about 25 more than the sum above, and JLCPCB may
  add fixture and packing fees that are not estimated here.
- **Stock of the slot connectors.** The price list showed 798 of C5377898 in stock on 2026-12-24
  (0 on 2026-12-19), enough for five boards. Confirm at the BOM step; what to do if it drops is in
  [ORDERING.md](ORDERING.md#din-connector-stock).

Where the money goes: 421 hand-soldered through-hole joints per board, 384 of them on the four DIN
41612 sockets (38.10 for five boards); 11 different extended parts at 3.07 each (33.77); and the
parts, where the four sockets are 5.22 of the 10.94 per board.

## The estimate, line by line

Board: 187.0 x 124.46 mm, 2 layers, 2.0 mm thick.
Order: 5 boards, Economic PCBA, every part in the BOM with an LCSC number fitted.

| Item | USD for 5 boards |
|---|---|
| Setup | 8.18 |
| Stencil | 1.53 |
| Surface-mount joints, 518 per board | 4.14 |
| Through-hole joints by hand, 421 per board, and the labour fee | 38.10 |
| Extended parts, 11 different | 33.77 |
| Parts, 10.94 per board | 54.69 |
| **Assembly and parts, without the bare boards** | **140.42** |
| The same per board | 28.08 |

## Parts

| Part | LCSC | Per board | Unit USD | Kind |
|---|---|---|---|---|
| SLOT 1 (CPU) | C5377898 | 4 | 1.3058 | extended |
| ATX 24-pin | C114125 | 1 | 1.1772 | extended |
| 10uF | C13585 | 4 | 0.2882 | basic |
| 74HCT540 | C547776 | 1 | 0.9163 | extended |
| Drive power 4-pin | C305826 | 1 | 0.5308 | extended |
| 180 | C17924 | 50 | 0.0078 | preferred |
| 220 | C17957 | 50 | 0.0057 | extended |
| AO4407A | C2841482 | 2 | 0.1269 | extended |
| 330 | C25374 | 50 | 0.0047 | extended |
| 390 | C4491 | 50 | 0.0045 | extended |
| 100nF | C49678 | 7 | 0.0189 | basic |
| RED +12V | C84256 | 8 | 0.0135 | basic |
| 470uF 16V | C160146 | 2 | 0.0397 | extended |
| 330uF 25V | C47344178 | 1 | 0.0629 | extended |
| SS34 | C8678 | 1 | 0.0351 | basic |
| 1k | C17513 | 9 | 0.0035 | basic |
| BAT54WS | C7502694 | 2 | 0.0127 | preferred |
| 10k | C17902 | 3 | 0.0084 | basic |
| GREEN +5V | C2297 | 1 | 0.0164 | basic |
| YELLOW SBY | C2296 | 1 | 0.0147 | basic |
| 10k | C17414 | 4 | 0.0034 | basic |
| 4.7k | C17673 | 1 | 0.0051 | basic |
| POWER | C55159907 | 1 | not in the price list | extended |

Not in the price list, so not in the sum: POWER (C55159907, 1 per board).

## How the figures were made

- **Fees** are JLCPCB's published Economic PCBA fees, from its help article
  [PCB Assembly Cost: What Does the Price Include?](https://jlcpcb.com/help/article/pcb-assembly-price)
  as last updated 2026-10-22: setup 8.18, stencil 1.53, 0.0016 per surface-mount joint, 0.0164 per
  hand-soldered through-hole joint plus 3.58 labour per order, 3.07 for each different extended
  part.
- **Joints** are counted from the board file: the pads of the parts in the BOM.
- **Part prices** and the basic / preferred / extended flags are from
  [jlcsearch.tscircuit.com](https://jlcsearch.tscircuit.com), a third party's copy of JLCPCB's parts
  list, read on 2026-12-20, at the price step for five boards' worth of each part.
- **Bare boards** are not in JLCPCB's published tables. JLCPCB advertises "from $2.00" for five
  boards of 1 to 4 layers up to 100 x 100 mm
  ([jlcpcb.com/ads/pcb-prototype](https://jlcpcb.com/ads/pcb-prototype)); anything else is priced
  only in its quote form.
- The sum was made with `hardware/kicad/tools/jlcpcb_cost_estimate.py` in the TDV2USB repository (https://github.com/RetroCoreLabs/TDV2USB).

## What is not in it

- Shipping, customs and tax.
- The extra parts JLCPCB adds for small components that can be lost in placement.
- Any change JLCPCB makes when it reviews the order, such as moving it to Standard PCBA.
- Prices move. This is an estimate to plan with, not a quote: the order page has the last word.
