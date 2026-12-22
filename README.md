# PWR-18650: plug-in power boards

Power boards for `2wd_camera_robot_neo` that run from one 18650 cell and give 5 V and 3.3 V. Both are 94 × 22 mm and use the same 1 × 5 plug (J7), so either one fits the same socket.

| Board | Charging | 5 V out | 3.3 V out |
|---|---|---|---|
| [pwr_18650_ip5306](pwr_18650_ip5306/) | USB-C, up to 2.1 A (IP5306) | up to 2.1 A | up to 600 mA |
| [pwr_18650_tp4056](pwr_18650_tp4056/) | USB-C, 1 A (TP4056) | about 1 A (MT3608) | up to 600 mA |

J7 pin 4 differs: it is KEY on the IP5306 board and CHRG# on the TP4056 board.

Each folder is a complete KiCad 9 project with its own parts library, documents and production files. Open the `.kicad_pro` file inside the folder.
