# PWR-18650: plug-in power boards

Power boards for `2wd_camera_robot_neo` that run from 18650 cells and give 5 V and 3.3 V. They all use the same 1 × 5 plug (J7), so any of them fits the same socket.

| Board | Cells | Size | Charging | 5 V out | 3.3 V out | Status |
|---|---|---|---|---|---|---|
| [pwr_18650_ip5306](pwr_18650_ip5306/) | 1 | 94 × 22 mm | USB-C, up to 2.1 A (IP5306) | up to 2.1 A | up to 600 mA | v1, sent for manufacture |
| [pwr_18650_tp4056](pwr_18650_tp4056/) | 1 | 94 × 22 mm | USB-C, 1 A (TP4056) | about 1 A (MT3608) | up to 600 mA | v1, sent for manufacture |
| [pwf_2_18650_lm2596](pwf_2_18650_lm2596/) | 2 in series | 94 × 46 mm | USB-C, about 1 A (CN3302) | up to about 2 A (LM2596) | up to 600 mA | v0, not ordered yet |

Two pins of plug J7 differ between the boards:

| Board | Pin 4 | Pin 5 (BAT_SENSE) |
|---|---|---|
| pwr_18650_ip5306 | KEY | VBAT / 2 |
| pwr_18650_tp4056 | CHRG# | VBAT / 2 |
| pwf_2_18650_lm2596 | not connected | VBAT / 3 |

Each folder is a complete KiCad 9 project with its own parts library, documents and production files. Open the `.kicad_pro` file inside the folder.
