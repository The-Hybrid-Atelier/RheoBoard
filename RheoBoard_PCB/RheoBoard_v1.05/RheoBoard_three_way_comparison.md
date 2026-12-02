# RheoBoard: Pressure-V1 vs v1.05 vs v2, three-way comparison

Date: 2026-11-25. Sources: Altium Pressure-V1 (Downloads), KiCad v1.05 and Altium v2 (Documents/RheoBoard/RheoBoard_PCB). Parsed from the project files directly, not opened in the EDA tools.

## Verdict

**v1.05 is the best base to build and order from.** It is the only one that carries the protection chain, the I2C buffer and a complete JLCPCB package at the same time. v2 is the best-documented and best-costed design but it dropped input protection and I2C isolation. Pressure-V1 is the oldest prototype and has several fab-blocking defects; retire it.

Caveat on v1.05: the .kicad_pcb was saved 2026-11-24, ten days after the Gerbers, drill, CPL and fab zip (2026-11-13/14). Re-export fab outputs before ordering, and re-run DRC.

## Comparison table

| Item | Pressure-V1 (Altium) | v1.05 (KiCad 10) | v2 (Altium) |
|---|---|---|---|
| Board size | 86 × 89 mm | 109 × 126.4 mm | 136.04 × 88.34 mm |
| Layers / thickness | 2 / about 0.4 mm core (12.6 mil) | 2 / 1.6 mm | 2 / 0.4 mm design stack (README) |
| Parts | 158 | 162 footprints (137 SMD, 15 THT, 4 mounting) | 133 records |
| Vias | 135 (0.7/0.4, ring 0.15 mm) | 310 (0.6/0.3, ring 0.15 mm) | 184 (64 at 0.6/0.45 ring 0.075 mm; 118 at 1.27/0.71) |
| Input protection | Jack, F1 (20 A fuse, useless), Q1 P-FET, TPS259472 eFuse | F1 2 A time-delay fuse, SMBJ13A TVS, DMP6023LE P-FET, 10 V zener, TPS259472 eFuse | Reverse polarity only: DMG3415U P-FET + 5.1 V zener. No fuse, no eFuse |
| Rails | 3 × TPS563203 (4.5 / 5.4 / 3.3 V) | 3 × TPS563203. Dividers check: 4.52 V, 5.40 V, 3.33 V | 2 × TPS563203 (4.5, 6.0 V) + TPS56339 (3.3 V). Verified |
| Reset supervisor | TLV803 | TLV803EA29 on /RES, test point TP3 | None; RES pulled high, test pad only |
| I2C isolation | TCA9517 present but symbol pinout wrong, host I2C broken | TCA9517A U13, pin mapping correct (host nets on 5/6/7/8) | None; Qwiic 3.3 V tied to board 3.3 V on 5 connectors |
| PWM driver | PCA9685 | PCA9685 on 3.3 V; A0 to A5 via jumpers JP2-JP7 with pulldowns (default 0x40) | PCA9685 on 4.5 V, A0/A2/A4 = 1 (0x55); VIH margin about 0.15 V |
| Pressure sensor | MPRLS; reset circuit OK | MPRLS U5; RES and EOC test points TP3/TP2 | MPRLS; RES test pad TP1, EOC TP2 |
| Drivers / LEDs | 4 × AO3400, 11 LEDs | 4 × AO3400A, 4 × SS34, 11 LEDs | 8 × AO3400A, 13 LEDs |
| Pumps / valves | Mini 5 V pumps; on-board valves | ZR370-02PM pumps; XH valve connectors on +5V4 | ZR370-02PM; off-board 6 V valves via XH |
| Switches | not recorded | 4 × TL3301 + button header J19 | 4 THT tactile with RC debounce + J7 |
| Design rules | 8 mil clearance, 50 mil max width | 0.2 mm clearance, 0.2 mm min track, per-net width floors in .kicad_dru (trunk 1 mm, VIN 0.8 mm) | 10 mil clearance, 35 mil max width |
| Fab outputs | Stale; drill/Gerber offset (27.975, 48.975) mm | Present: Gerbers, drills (414 PTH, 3 NPTH), CPL, BOM, zip; zip files byte-identical to Gerber folder. PCB newer than outputs | 12 fab files byte-identical to Altium output; drill totals reconcile (223 = 39 + 184) |
| BOM / assembly | LCSC on 4 of 158 parts; no BOM/CPL; library fields order wrong parts | 142 positions, 51 BOM groups, 46 LCSC codes, CPL, no-pumps variants | Full MPN library, priced BOM (about $334 for 5 boards, about $66.8 parts per board); 5 open budget candidates |
| Known blockers | U8 pinout, F1 value, 13 vias in SMD pads, SS34 footprint mismatch, drill offset, no CPL | Stale fab outputs; thermal qualification open (per .kicad_dru); 1% parts required for R45, R46, R60, R61, R74, R76, R78-R81 | No input protection, no I2C buffer, thin via rings (0.075 mm), designator oddities (MOSFETs named D*, lLED1-3), 8 missing images in overview sheet |

## Scorecard (higher is better, 1 to 5)

| Criterion | Pressure-V1 | v1.05 | v2 |
|---|---|---|---|
| Electrical robustness | 2 | 5 | 3 |
| Manufacturing readiness | 1 | 4 | 4 |
| Documentation / cost data | 1 | 3 | 5 |
| Size / integration | 4 | 2 | 3 |
| **Overall** | **Retire** | **Best** | **Second; port protection back in** |

## Corrections to the earlier two-way report

The earlier V1 vs v2 report credited Pressure-V1 with working I2C isolation and fuse protection. The precheck shows the TCA9517 symbol is wrong (host I2C does not work) and F1 is a 20 A part. Those advantages belong to v1.05, not Pressure-V1. Pressure-V1 was also about 0.4 mm thick, as v2 is.

## Recommended next steps

1. Open v1.05 in KiCad, run DRC/ERC, re-export Gerbers, drill, CPL and BOM, then re-zip.
2. Confirm the 1% resistor list and the TCA9517A host-side pull-ups before ordering.
3. If board size matters, merge v2's layout density and BOM discipline into v1.05 rather than the reverse.
4. If you stay on v2, add a fuse/TVS and an I2C buffer, and enlarge the 0.6/0.45 vias.

## Not verified

Layout quality (routing, return paths, thermals) was not judged. Thermal qualification of the v1.05 input trunk is open per its own rules file. v1.05 relation to the KiCad "RheoboardV1" in the Project review is unconfirmed.
