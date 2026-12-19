# PWF-2-18650 LM2596: power plugin from two 18650 cells

A plug-in power board that runs from two 18650 cells and makes its output with an LM2596 buck converter.

**Status: v0, work in progress.** This project was started on 2026-12-19 as a copy of `pwr_18650_ip5306` (v1). The schematic and board still hold the IP5306 circuit. Only the project name, the title block (rev v0) and the board silkscreen have changed so far. Treat everything below as the plan, not as a finished design.

## Plan

| | |
|---|---|
| Battery | Two 18650 cells (2S, 6.0–8.4 V) |
| Regulator | LM2596 buck converter |
| Plug J7 | Keep the same 1 × 5 pinout as the other power boards, so the board plugs into the same socket |

## Plug J7 (1 × 5, 2.54 mm), same as the other power boards

| Pin | Signal |
|---|---|
| 1 | 5 V |
| 2 | GND |
| 3 | 3V3 |
| 4 | KEY (pull low = press) |
| 5 | BAT_SENSE |

## To do

- Replace the IP5306 charger and boost with the LM2596 buck and its inductor, diode and capacitors.
- Choose how the 2S pack charges and how it is protected: a 2S BMS, and a charger or a charging input.
- Fit two cells: a 2 × 18650 holder, a new board outline and new mounting holes.
- Decide what pin 4 (KEY) and pin 5 (BAT_SENSE, with a divider suited to 8.4 V) do on this board.
- Update the 3.3 V regulator input for the new supply.
- Re-annotate, route, run DRC, then make the renders and production files.

## Files

- `pwf_2_18650_lm2596.kicad_sch` / `.kicad_pcb`: KiCad 9 project
- `kicad_parts/`: project symbol and footprint libraries and 3D models, copied from the IP5306 board
- `docs/`: schematic PDF and renders (empty for now)
- `production/`: JLCPCB Gerbers zip, BOM, positions (empty for now)
