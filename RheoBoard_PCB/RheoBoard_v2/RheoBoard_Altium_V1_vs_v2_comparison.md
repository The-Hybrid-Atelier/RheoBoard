# RheoBoard Altium comparison: Pressure-V1 vs v2

Compared 2026-11-24 from the files on disk. Nothing was opened in Altium, so no DRC/ERC was run. Everything below was read directly from the binary Altium files (PcbDoc, SchDoc), the fab outputs and the v2 BOM workbook.

**Which "V1":** this is the older Altium project `RheoBoard-Pressure-V1` (PCB1.PcbDoc, Schematic1.SchDoc, library `DuongHaUI.IntLib`). It is not the KiCad V1 that was ordered from JLCPCB on 2026-10-09. Where v2 carries over or fixes an item from that KiCad review, it is marked "KiCad item #".

## 1. At a glance

| | Altium Pressure-V1 | Altium v2 |
|---|---|---|
| Board outline | 86.0 x 89.0 mm | 136.04 x 88.34 mm |
| Layers | 2 (all parts on top) | 2 (all parts on top) |
| Placed components | 158 | 133 records (131 unique designators) |
| Schematic components | 158 | 135 (adds 2 off-board valve symbols VALE_1/VALE_2) |
| Pads / vias / track segments | 417 / 135 / 2455 | 341 / 184 / 3029 |
| Drilled holes (matches drill report) | 167 | 223 |
| Nets | 71 | 71 |
| Sheets | 1 flat sheet | MAIN + POWER + overview |
| Library | DuongHaUI.IntLib, Vietnamese descriptions, MPN only in Comment | RheoBoard_v2.IntLib, full MPN/manufacturer/stock data |
| Purchasing BOM | none in project (BomDoc only) | BOM_RheoBoard_v2.xlsx, 43 priced lines, about $334 for 5 boards (about $66.8 parts per board) |

## 2. Circuit changes

| Function | Pressure-V1 | v2 |
|---|---|---|
| Input | PJ-082B jack, F1 fuse, DMP6023LE P-FET, TPS259472 eFuse | 2.1 x 5.5 mm jack J6, DMG3415U P-FET (D8) with 5.1 V zener (D9) and 100 k gate pull-down. **No fuse and no eFuse** |
| Buck converters | 3 x TPS563203: 4.5 V, 5.4 V, 3.3 V | 2 x TPS563203 (4.5 V, 6.0 V) + 1 x TPS56339 (3.3 V) |
| Valve rail | 5.4 V, on-board valves (P3/P4, 0.8 mm holes) | 6.0 V, off-board FA0520E valves via JST XH J8/J9 |
| Pumps | "Pump Mini 5V" on 3.0 mm holes | ZR370-02PM 4.5 V pumps, 9 mm bores plus slots |
| I2C | TCA9517 buffer (U8) isolating HOST_3V3 | buffer removed; 4 Qwiic ports (J1, J3, J4, J5) and header J2 all on the board's 3.3 V |
| MPRLS reset | TLV803EA29 supervisor (U7) drives RES | supervisor removed; RES pulled up by R6 and brought to test pad TP1 only; EOC to TP2 only |
| PCA9685 supply | 3.3 V | 4.5 V |
| PCA9685 address | A0..A5 broken out as nets | hard-wired A0, A2, A4 = 1 (A1, A3, A5 = 0), which works out to 0x55 under the datasheet addressing scheme; the KiCad V1 was 0x40 |
| Low-side drivers | 4 x AO3400 | 8 x AO3400A (4 LED groups, 2 valves, 2 pumps) |
| Indicators | 11 LEDs 0603 | 13 LEDs 0805 (6 red, 7 green), including valve-on and pump-on indicators |
| Controls | 4 SMD buttons plus 5-pin JP1 | 4 THT tactile switches with RC debounce plus 4-pin J7 |
| Bulk capacitance | 4 x 22 uF electrolytic | 4 x 100 uF polymer (C28-C31) |
| Passives | mixed 0603 / 0805 / 1206 | 0805 throughout, except 22 uF 0603 |

Rail check (from the v2 netlist, with TI reference voltages): 4.5 V rail 0.6 x (1 + 130k/20k) = 4.50 V, 6 V rail 0.6 x (1 + 270k/30k) = 6.00 V, 3.3 V rail 0.802 x (1 + 75k/24k) = 3.31 V. TPS563203 pin mapping (1 VIN, 2 SW, 3 GND, 4 BST, 5 EN, 6 FB) matches the TI datasheet. The TPS56339 mapping (3 VIN, 4 FB, 5 EN, 6 BOOT with 30 ohm R21) also matches.

## 3. Design rules and fab

- Rules are otherwise identical. Changed: clearance 8 mil to 10 mil, max track width 50 mil to 35 mil, via rule (min 23.6 mil pad / 11.8 mil hole to 15 mil / 15 mil, preferred 21.7 mil).
- Vias: V1 is 134 x 0.70/0.40 mm plus 1 x 0.60/0.30 mm (annular ring 0.15 mm). v2 is 64 x 0.60/0.45 mm (ring 0.075 mm), 2 x 0.65/0.40 mm (0.125 mm) and 118 x 1.27/0.71 mm (0.279 mm).
- v2 fab package: 12 files (9 Gerber/profile, 3 drill). The JLCPCB zip and the "original-Altium-for-review" zip are identical, and all 12 files are byte-identical to the Gerber/NC-Drill folders. The Altium outputs are newer than the PcbDoc.
- Drill totals reconcile in both projects: v2 223 = 39 pad holes + 184 vias, V1 167 = 32 + 135.
- Schematic-to-PCB parity: V1 is clean (158 of 158, footprints match). v2 is clean for every placed part; the only schematic-only items are VALE_1 / VALE_2, the off-board valves.

## 4. Things to review in v2

1. **No overcurrent protection.** V1 had F1 and a TPS259472 eFuse. v2 has reverse-polarity protection (D8/D9) only; no fuse or eFuse is in the BOM or on the PCB. Intended, or an omission?
2. **64 vias with a 0.075 mm annular ring** (0.60 mm pad, 0.45 mm hole). JLCPCB lists 0.13 mm minimum annular ring for plated holes, but its own via guidance is inconsistent, so confirm in the JLCPCB production-file review you already planned.
3. **MPRLS reset and EOC.** V1 drove RES from a supervisor; v2 pulls RES high with R6 and offers only a test pad. This is the same power-up concern as KiCad item #5. EOC is also test-pad only (polling).
4. **Qwiic 3.3 V tied to the board's 3.3 V** on all five I2C connectors, so a host powering the Qwiic port can back-feed or fight the buck (same as KiCad item #6). V1's TCA9517 isolation is gone.
5. **PCA9685 at 4.5 V with a 3.3 V I2C bus.** The datasheet input-high threshold is 0.7 x VDD, which is 3.15 V at 4.5 V. That leaves about 0.15 V margin against a 3.3 V bus, and less if the bus sags. Worth a check on the bench. The address also changes from 0x40 to 0x55, so firmware needs to follow.
6. **J2 / J7 holes are 0.635 mm** for 2.54 mm headers. The BOM states that the Samtec TS-104-T-A "-A" lead option recommends 0.635 mm. I did not verify that against Samtec's drawing; a normal 0.64 mm square post will not fit a hole that size.
7. **Designator hygiene.** MOSFETs are named D1, D3, D5, D7, D14, D15, D20, D21 and the P-FET is D8; rail LEDs are `lLED1-3` (lowercase L); three test points are all named `GND` (duplicate designators); PUMP1/PUMP2 test points sit beside PUMP_1/PUMP_2 pumps; J8/J9 footprint is named `CONN_SMD_TOP_P2.50` but is through-hole; schematic description for D12/D13/D18/D19 says DO214AB while the footprint is DO214AA (SMB, which is correct for B340B).
8. **Thin board.** The README quotes a 0.4 mm finished thickness (design stack 0.411 mm) for a 136 x 88 mm board carrying two pumps with 9 mm bores and four 100 uF polymer caps. Worth confirming that is intentional.
9. **Open items from the BOM:** 5 budget-candidate parts with checks still open, and the overview sheet has 8 missing linked images (per the README).

## 5. Fixed or improved from V1 / KiCad review

- J8/J9 valve headers now have 1.05 mm holes at 2.50 mm pitch, which fits JST XH pins (KiCad item #3).
- Power-jack and valve connectors are now in the BOM with supplier part numbers; BOM covers every placed part.
- Checked in the v2 netlist: each tactile switch has pin 3 on GND with an RC debounce to header J7; each valve and pump has a flyback diode (D12/D13/D18/D19) from its drain to the supply rail and an indicator LED across the drain; the LED polarity guide is in the JLCPCB README.
- Rails compute to the intended voltages; the pin maps of PCA9685 and MPRLS are consistent between both versions.

## 6. Not covered

No Altium DRC/ERC, no copper-clearance or silkscreen-overlap check, no 3D check, and the circuit comparison covers power, drivers, sensor, I2C and controls. It is not an exhaustive net-by-net equivalence because the designators were renumbered.
