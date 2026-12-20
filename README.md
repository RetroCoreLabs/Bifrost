<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/Bifrost-logo-light.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/Bifrost-logo-dark.png">
    <img alt="Bifrost - ND-100 bus backplane" src="assets/Bifrost-logo-dark.png" width="640">
  </picture>
</p>

# Bifrost

A 4-slot ND-100 bus backplane (C connector only) for [LOKI](https://github.com/RetroCoreLabs/LOKI)
cards, a LOKI-style CPU card, or real ND-100 cards that only need the C connector.

Documentation site, with search and every document in a menu: <https://retrocorelabs.github.io/Bifrost/>.
Source and issues: <https://github.com/RetroCoreLabs/Bifrost>.

![Bifrost rev1](docs/images/bifrost-rev1-3d.png)

**[Open the interactive BOM](https://retrocorelabs.github.io/Bifrost/docs/hardware/bifrost-rev1-ibom.html)** — board
front and back with every part, track and net. **[Board files](docs/FILES.md)** — everything to
download in one place.

[![Interactive BOM of Bifrost rev1](docs/hardware/bifrost-rev1-ibom.png)](https://retrocorelabs.github.io/Bifrost/docs/hardware/bifrost-rev1-ibom.html)


## What it is

- Four female DIN 41612 3x32 sockets (HCTL HC-CZ254-3-32-Z-11.5-G0-F, the mate of LOKI's
  right-angle male), 20.32 mm slot pitch. Slot 1 (left) is the CPU slot.
- Wired as a real ND-100 C-connector backplane (ND-100-BUS-C-CONNECTOR, ND termination
  sheet 880630):
  - BD0-23 and all control lines bussed to every slot.
  - Termination at **both** ends of the bus, exactly as ND's termination sheet 880630 says
    ("Every Control-line is terminated by four resistors, one 180 Ω to +5V and one 390 Ω to
    Ground at each end ..."): BD0-23 220 ohm to +5V / 330 ohm to GND, control lines
    180 / 390 ohm. BREF, BDRY, BINACK, BMCL, BMEM, BMINH are pulled up to **+5V standby**,
    as on ND's backplanes. The sheet is quoted in full in [docs/DESIGN.md](docs/DESIGN.md#termination).
  - Daisy chains INIDENT/OUTIDENT (a22/c22), INGRANT/OUTGRANT (a23/c23) and
    INCONTR/OUTCONTR (a21/c21) are **not** bussed: OUT of slot n goes to IN of slot n+1.
    Slot 1's IN pins are pulled up (inactive), slot 4's OUT pins are open.
  - PA0-3 card position code hard-wired per slot as in the ND-110 manual: 0000 in the rightmost slot (furthest from the CPU), counting up towards the CPU.
  - Power pins: GND rows 1/11/24/32, +5V rows 2/31, +12V row 28, +5V standby row 30,
    POW.SENSE row 29. +-15 V and analogue return (rows 25-27, "Not Used" by ND) are bussed
    between the four slots only; the board has no source for them.
- Power from a PC power supply: **either** the ATX 24-pin (J5) **or** a drive 4-pin
  Molex (J6). Use only one, unless both come from the same supply.
  - The POWER switch grounds ATX PS_ON#, and switches the Molex path through two P-MOSFETs
    (AO4407A) - the switch itself carries almost no current.
  - ATX +5VSB feeds +5V standby; with the Molex input, +5V feeds it through a Schottky.
  - ATX PWR_OK drives POW.SENSE through solder jumper JP1 (cut it if a card needs the
    opposite polarity); a 10k pull-up holds POW.SENSE high with the Molex input.
  - Green LED = +5V, red LED = +12V, yellow LED = +5V standby.
- Bus monitor LEDs: seven red LEDs (MCL, I10, I11, I12, I13, I15, REQ) light while BMCL,
  BINT10-13, BINT15 or BREQ is asserted, driven by a 74HCT540 on +5V that only reads the bus
  (about 1 µA per line).
- 2-layer, 2.0 mm thick FR-4, 187 x 124.5 mm, M3 corner holes and ten M3 holes for
  card-guide rails above and below the slots.

**Fill the slots from the left.** An empty slot (or an unpowered card) between the CPU and a
controller breaks the IDENT/GRANT/CONTR chains, exactly as in an ND crate.

## Files

- `hardware/kicad/rev1/Bifrost.kicad_pro` - KiCad 9 project (schematic + board)
- `hardware/kicad/rev1/footprints/Bifrost.pretty` - female DIN socket and MTS-102 toggle footprints
- [docs/FILES.md](docs/FILES.md) - every file to download on one page
- [docs/DESIGN.md](docs/DESIGN.md) - design notes, part choices, layout and checks
- [docs/ORDERING.md](docs/ORDERING.md) - JLCPCB order files, part availability and how to pre-order the DIN connectors
- [docs/COST.md](docs/COST.md) - what a batch of five is estimated to cost, and how the estimate is made
- `hardware/kicad/rev1/Bifrost-manufacturing/` - gerbers, BOM and placement file for JLCPCB, with the
  [pin 1 and polarity check](hardware/kicad/rev1/Bifrost-manufacturing/README.md) to do before paying

## Status

rev1, routed. KiCad DRC: 0 errors, 0 warnings, 0 unconnected, schematic parity clean; ERC: 0 errors, 0 warnings.
Manufacturing files for JLCPCB are made ([docs/ORDERING.md](docs/ORDERING.md)). Not ordered and not built yet.

## Estimated cost

Assembly and parts for five boards at JLCPCB, every part fitted: about 140 USD, 28 USD a board
(estimate of 2026-12-20, not a quote). **The bare boards are not in that sum**: the board is larger
than 100 x 100 mm and 2.0 mm thick, so only JLCPCB's quote form prices it. Shipping and tax come on
top. The sum, the parts and what it leaves out: [docs/COST.md](docs/COST.md).

## Documentation site

<https://retrocorelabs.github.io/Bifrost/> is built from the Markdown files of this repository by
MkDocs with the Material theme, on every push to `main` (`.github/workflows/docs.yml`). The page
tree on the left is made from the folders: a new `.md` file is on the site without further work.
What is left out, and the addresses of the earlier site that are forwarded, are in
`docs-site/mkdocs.yml`.

Build it before pushing a change to a document, from the repository root, into a folder outside the
checkout. It must end without a warning:

```
python -m venv ../bifrost-site-venv
../bifrost-site-venv/bin/pip install -r docs-site/requirements.txt
../bifrost-site-venv/bin/mkdocs build --strict -f docs-site/mkdocs.yml -d ../bifrost-site-out
```

On Windows the two programs are in `..\bifrost-site-venv\Scripts\`.
