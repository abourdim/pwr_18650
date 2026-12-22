# PWR-18650 v3: TP4056 power plugin with 5 V and 3.3 V

This is a plug-in power board for `2wd_camera_robot_neo`. It is 94 × 22 mm with 3 mm rounded corners. Every part sits under the 78 mm battery holder, on the bottom side. The board only goes past the holder at the two ends, where each end has an M3 mounting hole.

![bottom](docs/render_bottom.png)

## What it does

| | |
|---|---|
| Battery | One of: an 18650 in the holder, the **J5 Phoenix** 2.54 mm terminal, or the **J6 JST PH** 2.0 mm connector. They are wired in parallel, so use only one source at a time. |
| Charging | USB-C 5 V into the TP4056 at 1 A. The red LED is on while charging, the green LED when full. |
| Power path | On USB, the board runs from USB through D2 and Q1 cuts the battery off, so charging ends properly. Without USB it runs from the cell. |
| ON / OFF | SW1 only drives the Q2 load switch (an AO3401A), so the 500 mA switch no longer carries battery current. |
| 5 V out | MT3608 boost: 5.0 V set by R4/R5 = 22k/3k, about 1 A from one cell. |
| 3.3 V out | AP2112K-3.3, up to 600 mA, from the switched battery rail (VSW). |
| Protection | DW01A + FS8205A on the cell, plus Q3 against a battery fitted backwards. |

## Plug J7 (1 × 5, 2.54 mm)

One row, one pin per signal. The same pinout is used on both power boards, so either one plugs into the same socket. The silkscreen names every pin.

| Pin | Signal |
|---|---|
| 1 | 5 V |
| 2 | GND |
| 3 | 3V3 |
| 4 | CHRG# (open drain, low = charging) |
| 5 | BAT_SENSE = VBAT / 2 |

## Output connectors

All five are on the switched rails, so SW1 turns them off with the plug. The 5 V current is shared with plug J7: about 1 A in total from the MT3608.

| Connector | Pins |
|---|---|
| **J4 USB-C** (5 V out) | VBUS = 5 V. R11 and R12 (56 kΩ) on CC1 and CC2 tell a phone or USB device it may draw default USB power. A charger plugged in here by mistake sees no device and stays off. |
| **J2 JST PH** 2-pin, 2.0 mm | 1 = 5 V, 2 = GND |
| **J3 Phoenix** 2-pin, 2.54 mm | 1 = 5 V, 2 = GND |
| **J8 JST PH** 2-pin, 2.0 mm | 1 = 3.3 V, 2 = GND |
| **J9 Phoenix** 2-pin, 2.54 mm | 1 = 3.3 V, 2 = GND |

The silkscreen marks 5V or 3V3, and G, at each pin. J4, J2, J3, then J8 and J9 are on the top edge, 5 V ones first. **Careful:** the outputs use the same 2-pin connectors and pin order as the battery inputs, so a battery lead also fits an output. Never plug the battery into an output: on J8 or J9 it would put up to 4.2 V on the 3.3 V rail. J1, the charging input, is on the bottom edge and marked CHARGE; J4 is marked 5V OUT.

## Part numbers

KiCad renumbered the parts by position on 2026-12-16, so the numbers no longer match v1.2:

| Part | Ref |
|---|---|
| Plug to main board | J7 |
| Phoenix / JST PH battery inputs | J5 / J6 |
| TP4056 / MT3608 / AP2112 / DW01A | U2 / U1 / U3 / U4 |
| Power-path FET / load switch / reverse-battery FET | Q1 / Q2 / Q3 |
| FS8205A | Q4 |
| Boost diode / power-path diode | D1 / D2 |
| Charge LED (red) / full LED (green) | D4 / D3 |
| Charge current R (1.2k) / boost divider (22k, 3k) | R8 / R4, R5 |

## Changes from v1.2

- **Plug pins 1–2:** they now carry 5 V from the MT3608. Before, they carried raw battery voltage.
- **Battery inputs:** the Phoenix and JST PH inputs were added, wired in parallel with the holder, as on neo.
- **Switch:** SW1 now switches the gate of Q2 instead of the battery current.
- **3.3 V:** the AP2112 now runs from the switched rail.

## Things to know

- **5 V current:** about 1 A is the limit from one cell. The boost draws about 1.7 A from a 3.3 V cell at that load. The power tracks are 0.6 mm wide.
- **ON side of SW1:** check with a meter which slider position connects COM to pin 2. That position is ON.
- **Through-hole pins under the holder.** J1 to J9 and SW1 all have through-hole pins or shell tabs that come out on the top side, under the battery holder. Trim them flush before you fit the holder.
- **Inductor position.** L1 sits in the middle of the board, next to the centre hole, to leave the top edge free for the five outputs.
- **Hand soldering.** Every SMD part uses a hand-solder footprint with longer pads, including the FS8205A (Q4). The TP4056 (U2) exposed pad has thermal vias, so you can solder it from the other side.
- **Rounded corners.** The board corners have a 3 mm radius, so the board is safe for kids to handle.
- **Mounting holes.** There are three M3 (3.2 mm) holes on the centre line: one at the middle of the holder, for the holder's own centre hole, and one in each end past the holder, 86.5 mm apart. Each has 3.2 mm of copper-free space and a silkscreen ring on the bottom, for a nut or standoff.
- **3D models:** the inductor uses the Bourns SRN6045 model (same 6 × 6 × 4.5 mm size) and the holder uses the MPD BH-18650-PC2 model, both from the KiCad library. The holder model shows its own two floor holes; the board has the single centre hole of your holder instead.

## Parts to double-check before ordering

- C135304: 10 µH 6 × 6 mm inductor. JLC lists Isat as 3.2 A.
- C84817 MT3608: pin 6 is NC, check it on the datasheet.
- C29277: 22 µF 0805. LCSC may mark it "not recommended for new designs".
- C14212 (FS8205A), C5339083 (holder), C17379 (1.2k).
- The holder's pad 1 is assumed to be +.

## Files

- `pwr_18650_tp4056.kicad_sch` / `.kicad_pcb`: KiCad 9 project
- `docs/`: schematic PDF and renders
- `production/`: JLCPCB Gerbers zip, BOM, positions

The board was autorouted with Freerouting. DRC finds 0 unconnected items and 0 schematic mismatches. The only warnings are silkscreen ones where the USB-C, slide-switch and holder outlines meet the board edge.
