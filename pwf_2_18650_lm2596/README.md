# PWF-2-18650 LM2596: power plugin with 5 V and 3.3 V from two 18650 cells

A plug-in power board for `2wd_camera_robot_neo`. It runs from two 18650 cells in series (2S, 6.0–8.4 V). An LM2596 buck converter makes 5 V, and an AP2112 makes 3.3 V from that 5 V. It uses the same J7 plug as the IP5306 board, so either board fits the same socket.

**Status: v0, schematic done, board not started.** The project began on 2026-12-19 as a copy of `pwr_18650_ip5306` v1. The schematic has been redrawn for this board: ERC finds 0 violations. The `.kicad_pcb` is **still the IP5306 v1 layout** and does not match the schematic yet. See "Next steps".

## What it does

| | |
|---|---|
| Battery | Two 18650 holders in series (BT1 = top cell, BT2 = bottom cell), **or** a 2S pack with a balance lead on **J5** (JST PH 3-pin). Use one or the other, never both. |
| Charging | USB-C 5 V into the **IP2326** boost charger (U1). It charges the pack to 8.4 V at about 1 A, with built-in cell balancing. |
| Protection | **HY2120-CB** (U2) + **FS8205A** (Q1) on the pack minus: overcharge 4.28 V, overdischarge 2.90 V per cell, over-current about 5 A, short circuit. |
| 5 V out | **LM2596S-5.0** buck (U3), up to about 2 A. SW1 turns it on and off through its ON/OFF pin. |
| 3.3 V out | **AP2112K-3.3** (U4), up to 600 mA, fed from the 5 V rail, so SW1 turns it off too. |
| Indicators | D1 (red) is on while charging, off when full, and blinks on a fault. D3 (green) is on when 5 V is on. |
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

## How the parts are set

**IP2326 charger (U1)**

- VSET open: 8.4 V. VIN_UVSET open: 4.65 V. VIN_OVSET open: 8.75 V. CON_SEL open: 2 cells.
- R6 = 91K 1%: charge current = 90000 / R6, about 1 A. That draws about 1.8 A from the USB charger. If the charger can't give that, the IP2326 lowers the current to keep its input above 4.65 V.
- R7 = 120K: the charge stops after 12 h.
- R5 = 51K: no thermistor.
- R9 = 150 Ω (1206) sets the balance current. The datasheet gives ICB = VCB / RCB, about 27 mA. It must stay under 40 mA.
- DP and DM are left open: it charges from 5 V only, with no fast-charge request.
- Following the datasheet's typical circuit, R4 = 0.5 Ω feeds the VIN pin, and R3 = 5.1K loads VBUS.

**HY2120-CB protection (U2):** R10 and R11 are 330 Ω, C10 and C11 are 100 nF, and R12 = 2K on CS, all as in the datasheet connection example. Q1's first FET (G1 = OD) is on the cell side, and its second FET (G2 = OC) is on the GND side.

**LM2596 (U3)**

- The 5 V version needs FB tied to 5 V.
- L2 is 33 µH, at least 3 A, 12 × 12 mm. D2 is an SS34 Schottky.
- C12 and C14 are 220 µF electrolytics. The output cap must be low-ESR electrolytic, not ceramic alone: the LM2596 needs some ESR to stay stable.
- R13 (100K) pulls ON/OFF up to VBAT, so the buck is off. SW1 in the ON position pulls it to GND.

## Things to know

- **Low-battery headroom.** The LM2596 needs about 1.5 V above its output. The 5 V holds down to about 6.5 V on the pack (3.25 V per cell). Below that, 5 V sags until the protection cuts off at 2.90 V per cell.
- **Charging while on.** The robot can run while charging. A load over 200 mA keeps the charger from seeing "full". In that case it stops at the 12 h timer. Turn SW1 off to charge fully and quickly.
- **ON side of SW1.** Check with a meter which slider position connects COM to pin 1. That position is ON.
- **Off current.** With SW1 off, the pack still supplies the LM2596 in shutdown (about 80 µA), the BAT_SENSE divider (28 µA), the HY2120 and the IP2326 (a few µA). That adds up to about 0.12 mA.
- **U1 is a QFN-24.** It has an exposed pad and thermal vias. Hand soldering it needs hot air. Every other part keeps the hand-solder footprints.

## Parts to choose before ordering

The schematic has LCSC numbers only for parts reused from the IP5306 board at the same voltage, and for IP2326 (C2832094) and HY2120-CB (C116509). Still to pick:

- U3 LM2596S-5.0 (TO-263-5), D2 SS34 (SMA)
- L1 2.2 µH, 6 × 6 mm, Isat at least 5 A, DCR under 20 mΩ (datasheet)
- L2 33 µH, 12 × 12 mm, at least 3 A
- C12 220 µF 16 V and C14 220 µF 10 V low-ESR, both 6.3 × 7.7 mm electrolytics
- 10 µF 25 V and 22 µF 25 V 0805 ceramics, for C1, C2, C4–C7 and C13. The datasheet asks for 25 V. The 10 V parts from the IP5306 board are not enough on 8.4 V.
- 100 nF at least 25 V (C3, C8–C11, C17)
- Resistors: 0.5 Ω, 51K, 91K 1%, 120K, 150 Ω 1206, 330 Ω, 2K, 2.2K, 200K
- D1 red LED 0805, J5 JST PH S3B-PH-K

## Next steps

1. Board: an outline for two 18650 holders side by side, placement, routing. Then KiCad's "Update PCB from Schematic", DRC, renders and production files.
2. Fill in the missing LCSC numbers.
3. Update the robot firmware for BAT_SENSE = VBAT / 3.

## Files

- `pwf_2_18650_lm2596.kicad_sch`: the new schematic (KiCad 9)
- `pwf_2_18650_lm2596.kicad_pcb`: still the IP5306 v1 board, to be redone
- `kicad_parts/`: project symbols (IP2326 and HY2120 added), footprints (QFN-24, TO-263-5, SRR1260, SMA, 6.3 × 7.7 electrolytic and 1206 added) and 3D models
- `docs/`: schematic PDF
- `production/`: empty for now

## Part numbers

U1 IP2326, U2 HY2120-CB, Q1 FS8205A, U3 LM2596, U4 AP2112. BT1/BT2 holders, J5 2S pack input. J1 USB-C charge input, J4 USB-C 5 V output, J2/J3 5 V, J8/J9 3.3 V, J7 plug. SW1 on/off.
