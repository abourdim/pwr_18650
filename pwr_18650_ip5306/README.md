# PWR-18650 IP5306: power plugin with 5 V and 3.3 V

This is a plug-in power board for `2wd_camera_robot_neo`. It is 94 × 22 mm with 3 mm rounded corners. Every part sits under the 78 mm battery holder, on the bottom side. The board only goes past the holder at the two ends, where each end has an M3 mounting hole.

![bottom](docs/render_bottom.png)

## What it does

| | |
|---|---|
| Battery | One of: an 18650 in the holder, the **J6 Phoenix** 2.54 mm terminal, or the **J5 JST PH** 2.0 mm connector. Use only one source at a time. |
| Charging | USB-C 5 V into the IP5306 at up to 2.1 A. It charges and powers the robot at the same time. |
| 5 V out | IP5306 boost, up to 2.1 A, switched by SW1 through Q1. |
| 3.3 V out | AP2112K-3.3, up to 600 mA. It runs from the battery like on neo, and turns on with SW1. |
| Protection | DW01A + FS8205A on the cell (over-charge, over-discharge, over-current about 3 A, short circuit). |
| Indicators | 4 LEDs show 25 / 50 / 75 / 100 % charge (D1 to D4). |
| KEY | SW2 on the edge, or pull plug pin 4 (J7.4) low: a short press wakes the boost, a long press turns it off. |

## Plug J7 (1 × 5, 2.54 mm)

One row, one pin per signal. The same pinout is used on both power boards, so either one plugs into the same socket. The silkscreen names every pin.

| Pin | Signal |
|---|---|
| 1 | 5 V |
| 2 | GND |
| 3 | 3V3 |
| 4 | KEY (pull low = press) |
| 5 | BAT_SENSE = VBAT / 2 |

## Output connectors

All five are on the switched rails, so SW1 turns them off with the plug. The 5 V current is shared with plug J7: up to 2.1 A in total from the IP5306.

| Connector | Pins |
|---|---|
| **J4 USB-C** (5 V out) | VBUS = 5 V. R9 and R10 (56 kΩ) on CC1 and CC2 tell a phone or USB device it may draw default USB power. A charger plugged in here by mistake sees no device and stays off. |
| **J2 JST PH** 2-pin, 2.0 mm | 1 = 5 V, 2 = GND |
| **J3 Phoenix** 2-pin, 2.54 mm | 1 = 5 V, 2 = GND |
| **J8 JST PH** 2-pin, 2.0 mm | 1 = 3.3 V, 2 = GND |
| **J9 Phoenix** 2-pin, 2.54 mm | 1 = 3.3 V, 2 = GND |

The silkscreen marks 5V or 3V3, and G, at each pin. The outputs are on the top edge, 5 V ones first: J4, J2, J3, then J8 and J9. **Careful:** the outputs use the same 2-pin connectors and pin order as the battery inputs, so a battery lead also fits an output. Never plug the battery into an output: on J8 or J9 it would put up to 4.2 V on the 3.3 V rail. J1, the charging input, is on the bottom edge and marked CHARGE; J4 is marked 5V OUT.

## Things to know

- **Light-load sleep.** The IP5306 turns its boost off when the 5 V load stays under 45 mA for 32 s. The 3.3 V rail stays on, because it comes from the battery. To wake the boost, the ESP32 can pull J7.4 low for 100 ms–2 s, or you can press SW2.
- **ON side of SW1.** Check with a meter which slider position connects COM to pin 1. That position is ON: it turns on Q1, and LDO_EN stays high.
- **Through-hole pins under the holder.** J1 to J9 and SW1 all have through-hole pins or shell tabs that come out on the top side, under the battery holder. Trim them flush before you fit the holder.
- **Inductor position.** L1 sits in the middle of the board, next to the centre hole, to leave the top edge free for the five outputs.
- **Current.** The power tracks are 0.6 mm wide and there are ground pours on both layers. Up to about 1.5 A at 5 V is comfortable. For the full 2.1 A, order 2 oz copper.
- **Hand soldering.** Every SMD part uses a hand-solder footprint with longer pads. The IP5306 (U2) exposed pad has thermal vias, so you can solder it from the other side by heating the vias.
- **Rounded corners.** The board corners have a 3 mm radius, so the board is safe for kids to handle.
- **Mounting holes.** There are three M3 (3.2 mm) holes on the centre line: one at the middle of the holder, for the holder's own centre hole, and one in each end past the holder, 86.5 mm apart. Each has 3.2 mm of copper-free space and a silkscreen ring on the bottom, for a nut or standoff.
- **3D models:** the inductor uses the Bourns SRN6045 model (same 6 × 6 × 4.5 mm size), the holder uses the MPD BH-18650-PC2 model, and the IP5306 uses a SOIC-8 stand-in. The holder model shows its own two floor holes; the board has the single centre hole of your holder instead.

## Parts to double-check before ordering

- C135299: 1 µH inductor, 6 × 6 mm. Check that its saturation current is at least 4.5 A.
- C29277: 22 µF 0805 10 V. LCSC may mark it "not recommended for new designs".
- C14212 (FS8205A), C5339083 (holder): same as the first board.
- The holder's pad 1 is assumed to be +, as on the first board.

## Files

- `pwr_18650_ip5306.kicad_sch` / `.kicad_pcb`: KiCad 9 project
- `docs/`: schematic PDF and renders
- `production/`: JLCPCB Gerbers zip, BOM, positions

The board was autorouted with Freerouting. DRC finds 0 unconnected items and 0 schematic mismatches. The only warnings are silkscreen ones where the USB-C, slide-switch, Phoenix and holder outlines meet the board edge.

## Part numbers

KiCad renumbered the parts by position on 2026-12-16. The main ones are: IP5306 U2, AP2112 U1, DW01A U3, FS8205A Q2, load switch Q1, plug J7, battery inputs J5 (JST PH) and J6 (Phoenix), USB-C 5 V output J4 with CC resistors R9/R10, JST and Phoenix outputs J2/J3 (5 V) and J8/J9 (3.3 V).
