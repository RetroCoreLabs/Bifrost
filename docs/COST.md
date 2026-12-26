# What a Bifrost rev1 backplane costs to make

JLCPCB's own quote for **five boards** with the parts fitted, read from its order page on
2026-12-26: the price of the bare boards, every assembly fee and the price of every part.
All sums are US dollars, for five boards unless a column says per board.

> [!NOTE]
> **Five assembled backplanes: 137.62** (PCB 15.30 + assembly 122.32), which is
> **27.52 a board**, red solder mask, Economic PCBA. A power supply, the cards, shipping,
> customs and tax come on top.

## At a glance

| | 5 boards | Per board |
|---|---:|---:|
| Bare boards, 187 x 124.46 mm, 2 layers, 2.0 mm, red | 15.30 | 3.06 |
| Assembly and parts, Economic PCBA | 122.32 | 24.46 |
| **Backplanes, assembled** | **137.62** | **27.52** |

Build time quoted: PCB 24 hours, assembly 2-3 days, no extra charge. Every one of the 254 parts on a
board is fitted, SW1 (the power switch) included. How to order: [ORDERING.md](ORDERING.md).

## The bare boards

| PCB | 5 boards | Per board |
|---|---:|---:|
| Engineering fee | 4.00 | 0.80 |
| Via covering | 0.00 | 0.00 |
| Board | 11.30 | 2.26 |
| **PCB price** | **15.30** | **3.06** |

## Assembly: every fee

Economic PCBA, top side, 5 boards.

| Fee | 5 boards | Per board |
|---|---:|---:|
| Setup fee | 8.24 | 1.65 |
| Stencil | 1.55 | 0.31 |
| Panel | 0.00 | 0.00 |
| Large size | 0.00 | 0.00 |
| Components (23 items) | 53.24 | 10.65 |
| Extended components fee | 15.45 | 3.09 |
| SMT assembly | 4.55 | 0.91 |
| Hand-soldering labour fee | 3.61 | 0.72 |
| Manual assembly (through-hole parts) | 34.77 | 6.95 |
| Nitrogen reflow soldering | 0.91 | 0.18 |
| **Economic PCBA price** | **122.32** | **24.46** |

## Parts: every line of the BOM

What JLCPCB charges for each part, most expensive first. *Per board* is how many the board has; *Qty*
is what JLCPCB buys for five boards, including its spares for parts that are easily lost (for example
11 of C1/C2 for 10, 260 of the 220 ohm resistors for 250). *Unit* is the line's cost divided by that
quantity. Links go to each part's LCSC page.

| Designators | Value | Part | LCSC | Per board | Qty | Type | 5 boards | Per board USD | Unit | Share |
|---|---|---|---|---:|---:|---|---:|---:|---:|---:|
| J1-J4 | DIN 41612 3x32 slot | HC-CZ254-3-32-Z-11.5-G0-F | [C5377898](https://www.lcsc.com/product-detail/C5377898.html) | 4 | 20 | **Extended** | 26.2080 | 5.2416 | 1.3104 | 49 % |
| J5 | ATX 24-pin | 39288240 | [C114125](https://www.lcsc.com/product-detail/C114125.html) | 1 | 5 | **Extended** | 5.9065 | 1.1813 | 1.1813 | 11 % |
| U1 | 74HCT540 | 74HCT540D,653 | [C547776](https://www.lcsc.com/product-detail/C547776.html) | 1 | 5 | **Extended** | 4.5670 | 0.9134 | 0.9134 | 9 % |
| SW1 | POWER toggle | CAX-MTS102-YB-10.5JL | [C55159907](https://www.lcsc.com/product-detail/C55159907.html) | 1 | 5 | **Extended** | 4.0605 | 0.8121 | 0.8121 | 8 % |
| J6 | drive power 4-pin | 350211-1 | [C305826](https://www.lcsc.com/product-detail/C305826.html) | 1 | 5 | **Extended** | 2.5245 | 0.5049 | 0.5049 | 5 % |
| C11-C14 | 10 µF | CL31A106KBHNNNE | [C13585](https://www.lcsc.com/product-detail/C13585.html) | 4 | 20 | Basic | 1.4260 | 0.2852 | 0.0713 | 3 % |
| R101-R124, R141, R201-R224, R241 | 220 (termination) | 1206W4F2200T5E | [C17957](https://www.lcsc.com/product-detail/C17957.html) | 50 | 260 | **Extended** | 1.3520 | 0.2704 | 0.0052 | 3 % |
| R125-R140, R142-R150, R225-R240, R242-R250 | 180 (termination) | 1206W4F1800T5E | [C17924](https://www.lcsc.com/product-detail/C17924.html) | 50 | 260 | **Extended** | 1.3000 | 0.2600 | 0.0050 | 2 % |
| Q1, Q2 | AO4407A | AO4407A | [C2841482](https://www.lcsc.com/product-detail/C2841482.html) | 2 | 11 | **Extended** | 1.2463 | 0.2493 | 0.1133 | 2 % |
| R175-R190, R192-R200, R275-R290, R292-R300 | 390 (termination) | 1206W4F3900T5E | [C4491](https://www.lcsc.com/product-detail/C4491.html) | 50 | 254 | **Extended** | 1.1684 | 0.2337 | 0.0046 | 2 % |
| R151-R174, R191, R251-R274, R291 | 330 (termination) | 1206W4J0331T5E | [C25374](https://www.lcsc.com/product-detail/C25374.html) | 50 | 254 | **Extended** | 1.0160 | 0.2032 | 0.0040 | 2 % |
| D5, D7-D13 | red, +12V and bus LEDs | NCD0805R1 | [C84256](https://www.lcsc.com/product-detail/C84256.html) | 8 | 40 | Basic | 0.5320 | 0.1064 | 0.0133 | 1 % |
| C4, C5, C21-C25 | 100 nF | CC0805KRX7R9BB104 | [C49678](https://www.lcsc.com/product-detail/C49678.html) | 7 | 35 | Basic | 0.4235 | 0.0847 | 0.0121 | 1 % |
| C1, C2 | 470 µF 16 V | ERS1CM471F12OT | [C160146](https://www.lcsc.com/product-detail/C160146.html) | 2 | 11 | **Extended** | 0.4180 | 0.0836 | 0.0380 | 1 % |
| D1, D2 | BAT54WS | BAT54WS | [C7502694](https://www.lcsc.com/product-detail/C7502694.html) | 2 | 20 | **Extended** | 0.2540 | 0.0508 | 0.0127 | 0 % |
| C3 | 330 µF 25 V | ERG25V330M8X12 | [C47344178](https://www.lcsc.com/product-detail/C47344178.html) | 1 | 5 | **Extended** | 0.2255 | 0.0451 | 0.0451 | 0 % |
| D3 | SS34 | SS34 | [C8678](https://www.lcsc.com/product-detail/C8678.html) | 1 | 5 | Basic | 0.1720 | 0.0344 | 0.0344 | 0 % |
| R4, R304-R310, R312 | 1k | 0805W8F1001T5E | [C17513](https://www.lcsc.com/product-detail/C17513.html) | 9 | 45 | Basic | 0.1260 | 0.0252 | 0.0028 | 0 % |
| R301-R303 | 10k 1206 | 1206W4F1002T5E | [C17902](https://www.lcsc.com/product-detail/C17902.html) | 3 | 15 | Basic | 0.0825 | 0.0165 | 0.0055 | 0 % |
| D4 | green, +5V | KT-0805G | [C2297](https://www.lcsc.com/product-detail/C2297.html) | 1 | 5 | Basic | 0.0820 | 0.0164 | 0.0164 | 0 % |
| D6 | yellow, SBY | KT-0805Y | [C2296](https://www.lcsc.com/product-detail/C2296.html) | 1 | 5 | Basic | 0.0745 | 0.0149 | 0.0149 | 0 % |
| R1-R3, R311 | 10k 0805 | 0805W8F1002T5E | [C17414](https://www.lcsc.com/product-detail/C17414.html) | 4 | 20 | Basic | 0.0620 | 0.0124 | 0.0031 | 0 % |
| R5 | 4.7k | 0805W8F4701T5E | [C17673](https://www.lcsc.com/product-detail/C17673.html) | 1 | 5 | Basic | 0.0120 | 0.0024 | 0.0024 | 0 % |
| **23 lines** | | | | **254** | | | **53.2392** | **10.6478** | | 100 % |

JLCPCB rounds the sum to **53.24** for "Components (23 items)" above.

## Where the money goes

| Part of the price | 5 boards | Share of 137.62 |
|---|---:|---:|
| Parts | 53.24 | 39 % |
| Through-hole parts fitted by hand: manual assembly 34.77 + hand-soldering labour 3.61 | 38.38 | 28 % |
| Extended-part fee | 15.45 | 11 % |
| Bare boards (engineering fee 4.00 + board 11.30) | 15.30 | 11 % |
| Setup, stencil and nitrogen reflow | 10.70 | 8 % |
| SMT assembly | 4.55 | 3 % |

- **The four DIN 41612 slot connectors are half the parts bill**: 26.21 of 53.24 (1.31 each, 4 a
  board). Their 384 through-hole joints a board are also most of the 38.38 for hand-fitted parts.
- **Through-hole parts cost more to fit than everything else together**: J1-J6, C1-C3 and SW1 are
  fitted by hand, 38.38 for five boards, against 4.55 for placing the 244 surface-mount parts a board.
- **The 200 termination resistors** (220, 180, 330, 390 ohm, 1206) are extended parts but cheap: 4.84
  for all 1,000 of them.
- **SW1 is priced**: JLCPCB found C55159907 and fits it, 0.81 a board. (The estimate below could not
  price it.)

## The order page

![JLCPCB charge details for Bifrost, 5 boards](images/bifrost-jlcpcb-quote.png)

![JLCPCB BOM step with the price of every part](images/bifrost-jlcpcb-bom-prices.png)

## Not included

- Shipping, customs and tax.
- A power supply (ATX, or a drive power lead) and the cards.
- Prices move. This is JLCPCB's quote on the day, not an invoice: the order page has the last word.
  An earlier look at the same order showed the PCBA at 122.83; the line-by-line quote above is 122.32.

<details markdown="1">
<summary>The estimate made before the quote (2026-12-20)</summary>

Made from JLCPCB's published Economic PCBA fees and a copy of its parts list, before the board was
quoted. It came to 140.42 for assembly and parts; the quote is 122.32.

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

#### The estimate, line by line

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

#### Parts in the estimate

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

#### How the estimate was made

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

</details>
