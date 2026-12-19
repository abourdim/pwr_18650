# PWF-2-18650 LM2596: power plugin with 5 V and 3.3 V from two 18650 cells

A plug-in power board for `2wd_camera_robot_neo`. It runs from two 18650 cells in series (2S, 6.0–8.4 V). An LM2596 buck converter makes 5 V, and an AP2112 makes 3.3 V from that 5 V. It uses the same J7 plug as the IP5306 board, so either board fits the same socket.

![bottom](docs/render_bottom.png)

**Status: v0, schematic and board done, not ordered yet.** The project began on 2026-12-19 as a copy of `pwr_18650_ip5306` v1. ERC finds 0 violations. DRC finds 0 unconnected items and 0 mismatches with the schematic; the 26 warnings left are silkscreen from the footprints themselves (connector outlines over pads or past the board edge), the same kind the IP5306 board has. Some parts still need LCSC numbers: see "Parts to choose before ordering".

**Every part is easy to hand-solder.** There are no QFN parts, no parts with a pad underneath, and nothing finer than 1.27 mm pitch. The ICs are SO-8, SOT-23 or TO-263, the passives are 0805 or 1206, and all of them use hand-solder footprints with longer pads.

## What it does

| | |
|---|---|
| Battery | Two 18650 holders in series (BT1 = top cell, BT2 = bottom cell), **or** a 2S pack with a balance lead on **J5** (JST PH 3-pin). Use one or the other, never both. |
| Charging | USB-C 5 V into the **CN3302** boost charger (U1, SO-8, no pad underneath). It charges the pack to 8.4 V at about 1 A. |
| Balancing | One **HY2213-BB3A** per cell (U3, U4). When a cell reaches 4.20 V, it bleeds about 42 mA through an AO3400A and a 100 Ω resistor, until the other cell catches up. |
| Protection | **HY2120-CB** (U2) + two **AO3400A** (Q3, Q4) back to back on the pack minus: overcharge 4.28 V, overdischarge 2.90 V per cell, over-current about 4.5 A, short circuit. |
| 5 V out | **LM2596S-5.0** buck (U5), up to about 2 A. SW1 turns it on and off through its ON/OFF pin. |
| External switch | **J10 JST PH** and **J11 Phoenix**, 2-pin each, wired across SW1, for a switch on the chassis. |
| 3.3 V out | **AP2112K-3.3** (U6), up to 600 mA, fed from the 5 V rail, so SW1 turns it off too. |
| Indicators | D4 (red, CHG) is on while charging. D3 (green, FULL) is on when charging is done. D6 (green, ON) is on when 5 V is on. |
| BAT_SENSE | J7 pin 5 = VBAT / 3 (200K / 100K): 2.8 V at a full pack. |

## Plug J7 (1 × 5, 2.54 mm), same pinout as the IP5306 board

| Pin | Signal |
|---|---|
| 1 | 5 V |
| 2 | GND |
| 3 | 3V3 |
| 4 | not connected (the IP5306 board uses it for KEY) |
| 5 | BAT_SENSE = **VBAT / 3** (the IP5306 board gives VBAT / 2: change the factor in the firmware) |

## Output connectors

As on the IP5306 board, all of them are switched by SW1.

| Connector | Pins |
|---|---|
| **J4 USB-C** (5 V out) | VBUS = 5 V. R17 and R18 (56 kΩ) on CC1 and CC2 pull up to 5 V, so a device may draw default USB power. |
| **J2 JST PH** 2-pin, 2.0 mm | 1 = 5 V, 2 = GND |
| **J3 Phoenix** 2-pin, 2.54 mm | 1 = 5 V, 2 = GND |
| **J8 JST PH** 2-pin, 2.0 mm | 1 = 3.3 V, 2 = GND |
| **J9 Phoenix** 2-pin, 2.54 mm | 1 = 3.3 V, 2 = GND |

## External on/off switch: J10 / J11

A chassis switch can plug into **J10** (JST PH 2-pin, 2.0 mm) or **J11** (Phoenix 2-pin, 2.54 mm). Pin 1 = BUCK_OFF (marked SW) and pin 2 = GND (marked G).

- Closing the switch turns the board ON, exactly like SW1 in its ON position.
- J10, J11 and SW1 are all in parallel: the board is on when **any** of them is closed. Leave SW1 OFF when you use an external switch.
- Use a plain on/off switch with no power on it. Only about 0.1 mA flows, so any small toggle or slide switch will do.
- Never plug a battery or an output lead into J10 or J11. They use the same connectors, and putting 5 V or 8.4 V on pin 1 would turn the board off.

## How the parts are set

**CN3302 charger (U1).** These follow the datasheet's protected circuit (Fig. 2) and its 1 A column (5 V in, 2 cells).

- **Boost path:** VBUS, then R3 (60 mΩ 1206) to sense the current, then Q1 (AO4435 P-MOS, SO-8), then L1 (4.7 µH, 3 A). Q2 (AO4468 N-MOS, SO-8) is the switch, and D2 (SS34) feeds the pack and C2 (22 µF 25 V 1206).
- **Current:** U1 holds the average inductor current at 0.105 V / R3 = 1.75 A. From 5 V that is about 1 A into the pack at 7.4 V, a little less near full. The USB charger must give at least 2 A. If it sags, U1 lowers the current down to 2.7 V input instead of collapsing it.
- **Q1 and D1 (SS34):** with a flat or shorted pack, Q1 limits the current instead of letting USB 5 V flow straight through L1 and D2 into the battery. D1 carries the inductor current while Q1 is off.
- **End of charge:** U1 stops at 8.4 V and starts again when the pack falls to 8.1 V. There is no timer. The HY2120 still cuts off at 4.28 V per cell, as a second guard.
- **CE** is tied to VBUS, so U1 is always enabled when USB is plugged in.
- **STAT** is high while charging, which lights D4 red through R5 (2K). It goes low when done, which lights D3 green from VBUS through R4 (2K).
- **Ground:** pin 4 is a normal pin, with no pad underneath.

**HY2213-BB3A balancers (U5, U6).** These follow the datasheet's "xxxA with N-MOSFET" example.

- VDD connects to the cell + through 100 Ω (R9 / R10), with 100 nF (C5 / C6) to the cell −.
- OUT drives the gate of the AO3400A (Q5 / Q6). The AO3400A bleeds the cell through 100 Ω 1206 (R11 / R12), which is 42 mA and 0.18 W at 4.2 V.

**HY2120-CB protection (U2).** R6 and R7 are 330 Ω, C3 and C4 are 100 nF, and R8 = 2K on CS, all as in the datasheet connection example. Q3 and Q4 replace the FS8205A of the IP5306 board, which is a TSSOP-8 with 0.65 mm pitch. They are two AO3400A in SOT-23 with their drains joined: Q3 (gate = OD) is on the cell side, Q4 (gate = OC) on the GND side. At about 22 mΩ each, the 200 mV over-current threshold trips at about 4.5 A.

**LM2596 (U5)**

- The 5 V version needs FB tied to 5 V.
- L2 is 33 µH, at least 3 A, 12 × 12 mm. D5 is an SS34 Schottky.
- C7 and C9 are 220 µF electrolytics. The output cap must be low-ESR electrolytic, not ceramic alone: the LM2596 needs some ESR to stay stable.
- R13 (100K) pulls ON/OFF up to VBAT, so the buck is off. SW1 in the ON position, or a switch closed on J10 or J11, pulls it to GND.

## Board

- **94 × 46 mm**, 2 layers, 3 mm rounded corners. Same length as the IP5306 board, twice as wide.
- **Top side:** only the two 18650 holders, side by side. BT1 (top cell) is on the upper half, BT2 (bottom cell) on the lower half, turned 180°, so the link between the two cells (BAT_M) is short, at the right-hand end.
- **Bottom side:** every other part. Outputs along the top edge as on the IP5306 board (J4 USB-C 5 V, J2/J3 5 V, J8/J9 3.3 V). Along the bottom edge: J5 2S pack, J1 USB-C charge, J11/J10 external switch, SW1.
- **Mounting:** M3 holes at both ends on the centre line, 86.5 mm apart, as on the IP5306 board, plus each holder's centre hole.
- **J7** sits on the centre line in the same place relative to the end holes as on the IP5306 board, so the board plugs into the same socket.
- **Tracks:** power nets 0.8 mm, GND 0.4 mm, 3.3 V 0.4 mm, signals 0.25 mm; GND pours on both sides. Routed with Freerouting.
- **Through-hole pins under the holders** (J7 and the connectors) must be trimmed flush on the top side before fitting the holders.
- **Silkscreen:** reference numbers are hidden, as on the IP5306 board. Use the BOM and `docs/` renders to find parts; the connectors, LEDs and switch are labelled.

## Things to know

- **Low-battery headroom.** The LM2596 needs about 1.5 V above its output. The 5 V holds down to about 6.5 V on the pack (3.25 V per cell). Below that, 5 V sags until the protection cuts off at 2.90 V per cell.
- **Charging while on.** The robot can run while charging, and its current comes out of the charge current. Once the pack reaches 8.4 V, U1 stops, the robot drains the pack to 8.1 V, and U1 starts again, so the pack cycles between the two. Turn SW1 off to charge fully and quickly.
- **Balancing is slow.** At 42 mA it fixes a small difference between the cells during each charge. It is not meant to rescue a badly mismatched pair: use two cells of the same type and charge level.
- **ON side of SW1.** Check with a meter which slider position connects COM to pin 1. That position is ON.
- **Off current.** With SW1 off, the pack still supplies the LM2596 in shutdown (about 80 µA), the BAT_SENSE divider (28 µA), the HY2120 and the two HY2213 (a few µA each), and the CN3302 (about 5 µA). That adds up to about 0.13 mA.

## Parts to choose before ordering

The schematic has LCSC numbers for the parts reused from the IP5306 board at the same voltage, and for CN3302 (C559039), HY2120-CB (C116509) and HY2213-BB3A (C113632). Still to pick:

- **U1 CN3302** (Consonance, SOP-8): LCSC lists it as C559039, but check that it is in stock.
- Q1 AO4435 and Q2 AO4468 (SO-8), Q3–Q6 AO3400A (SOT-23)
- U5 LM2596S-5.0 (TO-263-5), D1, D2 and D5 SS34 (SMA)
- L1 4.7 µH at least 3 A, 6 × 6 mm. L2 33 µH at least 3 A, 12 × 12 mm.
- C7 220 µF 16 V and C9 220 µF 10 V low-ESR, both 6.3 × 7.7 mm electrolytics
- C1 22 µF 1206 (10 V is enough), C2 22 µF 25 V 1206, C8 10 µF 25 V 0805. C2 and C8 see up to 8.4 V, so the 10 V parts from the IP5306 board are not enough.
- 100 nF at least 25 V (C3–C6, C12)
- Resistors: 60 mΩ 0.25 W 1206 (R3), 2K, 330 Ω, 100 Ω, 100 Ω 1206, 2.2K, 200K
- D4 red LED 0805, J5 JST PH S3B-PH-K
- J10 reuses the JST PH 2-pin (C173752) and J11 the Phoenix 2-pin (C5188442) of the outputs.

## Next steps

1. Fill in the missing LCSC numbers, then regenerate `production/` with the Fabrication Toolkit plugin.
2. Check the 3D fit of the holders and the J7 position against the robot before ordering.
3. Update the robot firmware for BAT_SENSE = VBAT / 3.

## Files

- `pwf_2_18650_lm2596.kicad_sch`: schematic (KiCad 9)
- `pwf_2_18650_lm2596.kicad_pcb`: board
- `kicad_parts/`: project symbols (CN3302, HY2120 and HY2213 added) and footprints (hand-solder SO-8 with 2.55 mm pads, TO-263-5, SRR1260, SMA, 6.3 × 7.7 electrolytic, 1206 resistor and capacitor added) and 3D models
- `docs/`: schematic PDF and renders
- `production/`: JLCPCB Gerbers zip, BOM, positions (made by the Fabrication Toolkit plugin; parts without an LCSC number have an empty LCSC column)

## Part numbers

U1 CN3302 charger, Q1 its P-MOS, Q2 its N-MOS switch, R3 its current sense. U2 HY2120-CB, Q3/Q4 its MOSFETs. U3/U4 HY2213 balancers, Q5/Q6 their MOSFETs. U5 LM2596, U6 AP2112. BT1/BT2 holders, J5 2S pack input. J1 USB-C charge input, J4 USB-C 5 V output, J2/J3 5 V, J8/J9 3.3 V, J7 plug. SW1 on/off, J10 (JST) / J11 (Phoenix) external switch.
