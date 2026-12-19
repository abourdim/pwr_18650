# PWF-2-18650 LM2596: power plugin with 5 V and 3.3 V from two 18650 cells

A plug-in power board for `2wd_camera_robot_neo`. It runs from two 18650 cells in series (2S, 6.0–8.4 V). An LM2596 buck converter makes 5 V, and an AP2112 makes 3.3 V from that 5 V. It uses the same J7 plug as the IP5306 board, so either board fits the same socket.

![bottom](docs/render_bottom.png)

**Status: v0, schematic and board done, not ordered yet.** The project began on 2026-12-19 as a copy of `pwr_18650_ip5306` v1. ERC finds 0 violations. DRC finds 0 unconnected items and 0 mismatches with the schematic; the 26 warnings left are silkscreen from the footprints themselves (connector outlines over pads or past the board edge), the same kind the IP5306 board has. Some parts still need LCSC numbers: see "Parts to choose before ordering".

**No QFN parts.** Every IC is SOP/ESOP, SOT-23 or TO-263, so the whole board can be hand-soldered. The charger (U1) is an ESOP-8. Like the IP5306 on the first board, its ground is the exposed pad, soldered from the other side through the thermal vias.

## What it does

| | |
|---|---|
| Battery | Two 18650 holders in series (BT1 = top cell, BT2 = bottom cell), **or** a 2S pack with a balance lead on **J5** (JST PH 3-pin). Use one or the other, never both. |
| Charging | USB-C 5 V into the **LP28400A** boost charger (U1, ESOP-8). It charges the pack to 8.4 V at 1 A. |
| Balancing | One **HY2213-BB3A** per cell (U5, U6). When a cell reaches 4.20 V, it bleeds about 42 mA through an AO3400A and a 100 Ω resistor, until the other cell catches up. |
| Protection | **HY2120-CB** (U2) + **FS8205A** (Q1) on the pack minus: overcharge 4.28 V, overdischarge 2.90 V per cell, over-current about 5 A, short circuit. |
| 5 V out | **LM2596S-5.0** buck (U3), up to about 2 A. SW1 turns it on and off through its ON/OFF pin. |
| External switch | **J10 JST PH** and **J11 Phoenix**, 2-pin each, wired across SW1, for a switch on the chassis. |
| 3.3 V out | **AP2112K-3.3** (U4), up to 600 mA, fed from the 5 V rail, so SW1 turns it off too. |
| Indicators | D2 (red) is on while charging, off when full, and blinks when no battery is there. D4 (green) is on when 5 V is on. |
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
| **J4 USB-C** (5 V out) | VBUS = 5 V. R18 and R19 (56 kΩ) on CC1 and CC2 pull up to 5 V, so a device may draw default USB power. |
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

**LP28400A charger (U1).** These follow the datasheet's ESOP-8 typical application circuit.

- The ESOP-8 version is fixed at 2 cells and 8.4 V.
- **Boost path:** L1 (4.7 µH) runs from VBUS to LX. D1 (SS34) feeds C2. Q2 (AO3401A P-MOS, in place of the datasheet's LPM3413) is the pass transistor, with its gate on PB and C3 (10 nF) on PB.
- **Charge current** = 50 mV / R5. R5 = 0.05 Ω gives 1 A. That draws about 1.9 A from the USB charger. The datasheet limit is 1.5 A (R5 = 0.033 Ω).
- **Charge stages:** it ends at 5 mV / R5 = 100 mA. Below 6 V on the pack it trickle-charges at 10 mV / R5 = 200 mA.
- **Input regulation:** R3 / R4 (47K / 13K) set it at 1 V × 60 / 13 = 4.6 V. If the USB charger sags, U1 lowers the charge current instead of collapsing it.
- **VL** is an internal 5 V regulator, with C5 (10 µF) on it. D2 + R6 (2K) go from VL to STAT.
- **Ground:** U1 has no GND pin, only the exposed pad (pin 9).

**HY2213-BB3A balancers (U5, U6).** These follow the datasheet's "xxxA with N-MOSFET" example.

- VDD connects to the cell + through 100 Ω (R10 / R11), with 100 nF (C8 / C9) to the cell −.
- OUT drives the gate of the AO3400A (Q3 / Q4). The AO3400A bleeds the cell through 100 Ω 1206 (R12 / R13), which is 42 mA and 0.18 W at 4.2 V.

**HY2120-CB protection (U2).** R7 and R8 are 330 Ω, C6 and C7 are 100 nF, and R9 = 2K on CS, all as in the datasheet connection example. Q1's first FET (G1 = OD) is on the cell side, and its second FET (G2 = OC) is on the GND side.

**LM2596 (U3)**

- The 5 V version needs FB tied to 5 V.
- L2 is 33 µH, at least 3 A, 12 × 12 mm. D3 is an SS34 Schottky.
- C10 and C12 are 220 µF electrolytics. The output cap must be low-ESR electrolytic, not ceramic alone: the LM2596 needs some ESR to stay stable.
- R14 (100K) pulls ON/OFF up to VBAT, so the buck is off. SW1 in the ON position, or a switch closed on J10 or J11, pulls it to GND.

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
- **Charging while on.** The robot can run while charging. Its current comes out of the 1 A, and while it draws more than 100 mA the charger never sees "full", so it keeps topping the pack up at 8.4 V. Turn SW1 off to charge fully and quickly.
- **Balancing is slow.** At 42 mA it fixes a small difference between the cells during each charge. It is not meant to rescue a badly mismatched pair: use two cells of the same type and charge level.
- **ON side of SW1.** Check with a meter which slider position connects COM to pin 1. That position is ON.
- **Off current.** With SW1 off, the pack still supplies the LM2596 in shutdown (about 80 µA), the BAT_SENSE divider (28 µA), the HY2120 and the two HY2213 (a few µA each), and the LP28400A (about 10 µA). That adds up to about 0.13 mA.

## Parts to choose before ordering

The schematic has LCSC numbers for the parts reused from the IP5306 board at the same voltage, and for HY2120-CB (C116509) and HY2213-BB3A (C113632). Still to pick:

- **U1 LP28400ASPF** (LowPowerSemi, ESOP-8). Check LCSC stock. If it is hard to get, the Southchip SC8921 is another ESOP-8 2S boost charger, but its pinout is different, so the schematic would change.
- U3 LM2596S-5.0 (TO-263-5), D1 and D3 SS34 (SMA), Q3 and Q4 AO3400A (SOT-23)
- L1 4.7 µH at least 3.5 A, 6 × 6 mm. L2 33 µH at least 3 A, 12 × 12 mm.
- C10 220 µF 16 V and C12 220 µF 10 V low-ESR, both 6.3 × 7.7 mm electrolytics
- 10 µF 25 V and 22 µF 25 V 0805 ceramics, for C2, C4 and C11. These see up to 8.4 V, so the 10 V parts from the IP5306 board are not enough.
- 100 nF at least 25 V (C6–C9, C15), 10 nF (C3)
- Resistors: 0.05 Ω 1206, 47K, 13K, 2K, 330 Ω, 100 Ω, 100 Ω 1206, 2.2K, 200K
- D2 red LED 0805, J5 JST PH S3B-PH-K
- J10 reuses the JST PH 2-pin (C173752) and J11 the Phoenix 2-pin (C5188442) of the outputs.

## Next steps

1. Fill in the missing LCSC numbers, then regenerate `production/` with the Fabrication Toolkit plugin.
2. Check the 3D fit of the holders and the J7 position against the robot before ordering.
3. Update the robot firmware for BAT_SENSE = VBAT / 3.

## Files

- `pwf_2_18650_lm2596.kicad_sch`: schematic (KiCad 9)
- `pwf_2_18650_lm2596.kicad_pcb`: board
- `kicad_parts/`: project symbols (LP28400A, HY2120 and HY2213 added) and footprints (TO-263-5, SRR1260, SMA, 6.3 × 7.7 electrolytic and 1206 added; the ESOP-8 reuses the IP5306's HSOP-8 thermal-via footprint) and 3D models
- `docs/`: schematic PDF and renders
- `production/`: JLCPCB Gerbers zip, BOM, positions (made by the Fabrication Toolkit plugin; parts without an LCSC number have an empty LCSC column)

## Part numbers

U1 LP28400A charger, Q2 its pass P-MOS. U2 HY2120-CB, Q1 FS8205A. U5/U6 HY2213 balancers, Q3/Q4 their MOSFETs. U3 LM2596, U4 AP2112. BT1/BT2 holders, J5 2S pack input. J1 USB-C charge input, J4 USB-C 5 V output, J2/J3 5 V, J8/J9 3.3 V, J7 plug. SW1 on/off, J10 (JST) / J11 (Phoenix) external switch.
