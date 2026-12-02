# RheoBoard v2 Altium design

Open [RheoBoard_v2.PrjPcb](Altium/RheoBoard_v2.PrjPcb) in Altium Designer. Keep the [Altium folder](Altium/) together so the project can find its schematics, board, libraries, CAM documents and ActiveBOM.

| Design file | Contents |
| --- | --- |
| [MAIN.SchDoc](Altium/MAIN.SchDoc) | Controller interface, sensor and actuator circuits |
| [POWER.SchDoc](Altium/POWER.SchDoc) | Power supplies |
| [RheoBoard_v2.SchDoc](Altium/RheoBoard_v2.SchDoc) | System overview. Eight linked images are missing from the original delivery. |
| [RheoBoard_v2.PcbDoc](Altium/RheoBoard_v2.PcbDoc) | Two-layer board layout |
| [ActiveBOM](Altium/RheoBoard_v2.BomDoc) | Native Altium bill of materials from the November 24, 2026 compile |
| [Purchasing BOM (Excel)](BOM/BOM_RheoBoard_v2.xlsx) | Component quantities, supplier part numbers and v1.05 parts that also fit v2 |

The [compiled parts library](Altium/RheoBoard_v2.IntLib) includes all 43 symbol types used in the schematics. To edit the library, open the [symbols](Altium/Libraries/RheoBoard_v2.SchLib) or [footprints](Altium/Libraries/RheoBoard_v2.PcbLib).

## Board illustrations

| Component-side overview | Angled assembly view |
| --- | --- |
| [![v2 board overview and dimensions](Previews/v2-board-overview.png)](Previews/v2-board-overview.png) | [![v2 pumps, external valve connectors and electronics](Previews/v2-board-perspective.png)](Previews/v2-board-perspective.png) |

| Top and bottom copper | FA0520E valve holder |
| --- | --- |
| [![v2 copper layers at the same scale and orientation](Previews/v2-copper-routing.png)](Previews/v2-copper-routing.png) | [![J8 and J9 on the v2 board, with a separate view of one FA0520E seated in the holder](Previews/fa0520e-valve-holder-on-pcb-v2.png)](Previews/fa0520e-valve-holder-on-pcb-v2.png) |

## Bare-board artwork

[Fabrication ZIP for JLCPCB](Manufacturing/JLCPCB/RheoBoard_v2-JLCPCB-bare-board.zip) · [Order settings and artwork review](Manufacturing/JLCPCB/README.md)

[Gerber layers](Manufacturing/Gerber/) · [Board profile](Manufacturing/Gerber/RheoBoard_V2.GM) · [Plated round holes](Manufacturing/NC-Drill/RheoBoard_V2-RoundHoles-Plated.TXT) · [Non-plated round holes](Manufacturing/NC-Drill/RheoBoard_V2-RoundHoles-NonPlated.TXT) · [Plated slots](Manufacturing/NC-Drill/RheoBoard_V2-SlotHoles-Plated.TXT) · [Drill tool sizes and counts](Manufacturing/NC-Drill/RheoBoard_V2.DRR)

The top and bottom views show the November 24 artwork and drills. The two cream rectangles on the component side are part of the top silkscreen.

![Top and bottom of the v2 bare PCB rendered from the Gerbers and NC drills](Previews/RheoBoard_v2-Gerber.png)

## 3D model

The board views show the two pumps and valve connectors J8 and J9. The [STEP model](3D/RheoBoard_v2.step) comes from the previous v2 export and also includes both external valves.

![RheoBoard v2 with both pumps and the external valve connectors visible](Previews/RheoBoard_v2-STEP.png)
