# Order RheoBoard v2 bare PCBs

Upload the [v2 fabrication ZIP](RheoBoard_v2-JLCPCB-bare-board.zip) to JLCPCB. It contains the nine Gerber layers and three NC drill programs exported from Altium on November 24, 2026. The [original Altium review download](RheoBoard_v2-original-Altium-for-review.zip) contains the same files. Both downloads preserve the Altium output byte for byte under fabrication filenames. [JLCPCB ordering guide](https://jlcpcb.com/help/article/how-do-i-place-an-order)

## Quote settings for five bare boards

| Quote setting | Select |
|---|---|
| Board | FR-4, 2 layers, 1 design, single PCB, quantity 5 |
| Size | 136.042 × 88.340 mm |
| Finished thickness | 0.4 mm nominal |
| Outer copper | 1 oz on both faces |
| Solder mask / silkscreen | Green / white |
| Surface finish | ENIG |
| Via covering | Tented, following the supplied mask openings |
| Electrical test | Flying probe |
| Confirm production file | Yes, with “Do not confirm automatically” selected |
| PCB assembly / stencil | Off / off |

The design stack is 0.411 mm. Select **Review Before Payment** and request approval of the production files. [JLCPCB thickness and fabrication limits](https://jlcpcb.com/capabilities/pcb-capabilities)

## Production artwork review

Compare the manufacturer's artwork with the [top and bottom preview](RheoBoard_v2-bare-board-preview.png). The profile has eight 3.2 mm routed openings. The drill files contain 214 plated round holes, two 9 mm unplated pump bores and seven plated slots. Four slots serve the pumps and three serve power jack J6. [Altium drill report](../NC-Drill/RheoBoard_V2.DRR)

Ask JLCPCB to review the copper at the board edge and the bottom copper around all four pump slots. Each pump slot extends beyond its individual bottom pad in the supplied plot. Confirm the bores, slots and routed openings in the production files before approving fabrication. [Production-file confirmation](https://jlcpcb.com/help/article/how-to-confirm-the-production-file)

## LED orientation for hand assembly

Match the OSRAM package’s cathode mark to pad 1. Use the [component-side orientation guide](RheoBoard_v2-LED-orientation.png) with the pump footprints on the right. Several white polarity dots touch nearby lettering.

| Cathode faces | References |
|---|---|
| Right | LED1–LED6, lLED1, lLED2 |
| Left | lLED3 (3.3 V rail indicator) |
| Down | D10, D11, D16, D17 |

The three rail references start with a lowercase `l`. This guide covers the six red LS R976 and the seven green LG R971 LEDs in the v2 purchasing BOM. Both package drawings show the cathode mark on page 9. [Red LS R976](https://look.ams-osram.com/m/330c725e4ebb09ab/original/LS-R976.pdf#page=9) · [Green LG R971](https://look.ams-osram.com/m/2da6f2ceeebf8fac/original/LG-R971.pdf#page=9)
