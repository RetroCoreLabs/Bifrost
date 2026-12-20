# Board files

Everything to download for Bifrost rev 1 in one place: the 4-slot ND-100 bus backplane (C connector)
for LOKI and ND-100 cards, 187 x 124.5 mm. Routed and checked; not ordered and not built yet.

**[Open the interactive BOM](hardware/bifrost-rev1-ibom.html)** ·
**[Download the gerbers](../hardware/kicad/rev1/Bifrost-manufacturing/Bifrost-gerbers.zip)**

![Bifrost rev 1 in 3D](images/bifrost-rev1-3d.png)

[![Interactive BOM of Bifrost rev 1: parts list on the left, board front and back on the right](hardware/bifrost-rev1-ibom.png)](hardware/bifrost-rev1-ibom.html)

| What | File |
|---|---|
| Interactive BOM: board front and back with every part, track and net. Click a row to light up its parts | [bifrost-rev1-ibom.html](hardware/bifrost-rev1-ibom.html) |
| Schematic: one A1 sheet with the power entry, the four slots and both termination banks | [bifrost-rev1-schematic.pdf](hardware/bifrost-rev1-schematic.pdf) |
| Gerbers and drill files, to upload to JLCPCB | [Bifrost-gerbers.zip](../hardware/kicad/rev1/Bifrost-manufacturing/Bifrost-gerbers.zip) |
| BOM for JLCPCB assembly | [bom-jlcpcb.csv](../hardware/kicad/rev1/Bifrost-manufacturing/bom-jlcpcb.csv) |
| Placement file for JLCPCB assembly (CPL) | [positions.csv](../hardware/kicad/rev1/Bifrost-manufacturing/positions.csv) |
| KiCad 9 project | [hardware/kicad/rev1](../hardware/kicad/rev1) |

Read with it:

- [The manufacturing files](../hardware/kicad/rev1/Bifrost-manufacturing/README.md), with the pin 1
  and polarity check to do before paying.
- [Ordering](ORDERING.md): order options, part availability and how to pre-order the DIN connectors.
- [Estimated cost](COST.md): about 28 USD a board for assembly and parts in a batch of five, without
  the bare boards, shipping and tax. An estimate, not a quote.
- [Design notes](DESIGN.md): connector orientation, signal table, termination, power entry, layout.
