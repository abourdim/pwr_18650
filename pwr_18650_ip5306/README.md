# PWR-18650 IP5306: power plugin with 5 V and 3.3 V

This is a plug-in power board for `2wd_camera_robot_neo`. It is 100 × 22 mm with 3 mm rounded corners: 78 mm for the MPD BH-18650-PC holder plus a 22 mm output end. The holder sits on top and most parts are on the bottom. The output connectors sit on top of the output end, past the holder.

![bottom](docs/render_bottom.png)

## What it does

| | |
|---|---|
| Battery | One of: an 18650 in the holder, the **J3 Phoenix** 2.54 mm terminal, or the **J2 JST PH** 2.0 mm connector. Use only one source at a time. |
| Charging | USB-C 5 V into the IP5306 at up to 2.1 A. It charges and powers the robot at the same time. |
| 5 V out | IP5306 boost, up to 2.1 A, switched by SW1 through Q1. |
| 3.3 V out | AP2112K-3.3, up to 600 mA. It runs from the battery like on neo, and turns on with SW1. |
| Protection | DW01A + FS8205A on the cell (over-charge, over-discharge, over-current about 3 A, short circuit). |
| Indicators | 4 LEDs show 25 / 50 / 75 / 100 % charge (D1 to D4). |
| KEY | SW2 on the edge, or pull plug pin 7 (J4.7) low: a short press wakes the boost, a long press turns it off. |

## Plug J4 (2 × 4, 2.54 mm)

The plug sits in the same position, with the same pinout, as on the TP4056 board (PWR-18650 v2), where it is also J4.

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | 5 V (VOUT) | 2 | 5 V (VOUT) |
| 3 | GND | 4 | GND |
| 5 | 3V3 | 6 | BAT_SENSE = VBAT / 2 |
| 7 | KEY (pull low = press) | 8 | 3V3 |

The first board has CHRG# on pin 7, an open-drain output. On this board pin 7 is KEY, an input to the IP5306 through 10 kΩ. If the main board only reads pin 7, it works with either plugin.

## Output connectors (top side, on the output end)

All three are on the switched rails, so SW1 turns them off with the plug. The 5 V current is shared with plug J4: up to 2.1 A in total from the IP5306.

| Connector | Pins |
|---|---|
| **J5 USB-C** (5 V out) | VBUS = 5 V. R12 and R13 (56 kΩ) on CC1 and CC2 tell a phone or USB device it may draw default USB power. A charger plugged in here by mistake sees no device and stays off. |
| **J6 JST PH** 3-pin, 2.0 mm | 1 = 5 V, 2 = 3.3 V, 3 = GND |
| **J7 Phoenix** 3-pin, 2.54 mm | 1 = 5 V, 2 = 3.3 V, 3 = GND |

The silkscreen marks 5V, 3V3 and G at each pin. These outputs are 3-pin, so a 2-pin battery lead cannot go into them by mistake. R12 and R13 are on the bottom side under the output end. J1, the USB-C on the bottom next to the plug, is still the charging input.

## Things to know

- **Light-load sleep.** The IP5306 turns its boost off when the 5 V load stays under 45 mA for 32 s. The 3.3 V rail stays on, because it comes from the battery. To wake the boost, the ESP32 can pull J4.7 low for 100 ms–2 s, or you can press SW2.
- **ON side of SW1.** Check with a meter which slider position connects COM to pin 1. That position is ON: it turns on Q1, and LDO_EN stays high.
- **Through-hole pins under the holder.** J2, J3, J4 and SW1 are through-hole parts whose pins come out on the top side, under the battery holder. Trim them flush before you fit the holder.
- **Current.** The power tracks are 0.6 mm wide and there are ground pours on both layers. Up to about 1.5 A at 5 V is comfortable. For the full 2.1 A, order 2 oz copper.
- **Hand soldering.** Every SMD part uses a hand-solder footprint with longer pads. The IP5306 (U2) exposed pad has thermal vias, so you can solder it from the other side by heating the vias.
- **Rounded corners.** The board corners have a 3 mm radius, so the board is safe for kids to handle.
- **Mounting holes.** The two 3.2 mm holes of the battery holder go through the board, 55.6 mm apart. Each has 3 mm of clear space on the bottom side, marked by a silkscreen ring, for an M3 nut or standoff. The holder floor has the same holes, so an M3 screw can go from inside the holder through the board into a standoff.
- **3D models:** the inductor uses the Bourns SRN6045 model (same 6 × 6 × 4.5 mm size), the holder uses the MPD BH-18650-PC2 model, and the IP5306 uses a SOIC-8 stand-in.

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

KiCad renumbered the parts by position on 2026-12-16. The main ones are: IP5306 U2, AP2112 U1, DW01A U3, FS8205A Q2, load switch Q1, plug J4, Phoenix J3, JST PH J2.
