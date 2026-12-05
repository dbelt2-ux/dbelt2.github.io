---
title: PCB Design
tags:
- pcb design
- audio
---

# PCB Design

## Overview

This is the printed circuit board for the **audio subsystem** of Team 206's pet feeder. It was laid out in KiCad, milled on the LPKF ProtoMat S63 in Peralta 109, then hand-soldered and tested.

**Board specifications**

| Item | Value |
|---|---|
| Size | 100 mm × 100 mm |
| Layers | 2 (top and bottom copper), plated through-holes |
| Copper | 0.5 oz/ft² |
| Solder mask / silkscreen | None |
| Minimum signal trace | 0.381 mm (15 mil) |
| Power traces (+5 V and 9 V input) | 1.016 mm (40 mil) |
| Minimum clearance | 0.254 mm (10 mil) |
| Minimum annular ring | 0.381 mm (15 mil) |
| Ground plane | GND pour on both layers |
| Vias | None |

**Layout:**

- The **Curiosity Nano** sits on the left edge, with its USB end hanging over the top of the board so the programming cable can plug in. It mounts in female headers using a custom footprint (`DB_Curiosity_Nano`) from my own footprint library, `DB_Audio_FP`.
- The **2x12 GPIO breakout (J5)** is right next to the Nano. Its pins are ordered to match the Nano's pin order, so most connections are short, straight traces.
- The **power section** (barrel jack, fuse and L7805 regulator) is in the bottom-right corner. Its 9 V input and 5 V traces are 40 mil wide. The layout leaves room for a TO-220 heatsink, but the board was built and tested without one.
- The **audio section** (LM386, volume pot, filter and output parts) is in the top-right, and the speaker header (J3) is on the right edge.
- The **ribbon header (J2)** to the team hub board is on the top edge.
- The **debug parts** (debug LED, power LED, button, test points) are along the bottom.

**Routing:** Right-side Nano pins are routed on the bottom layer. Left-side pins are routed on the top layer around the end of the Nano. Every trace stays on one layer, so the board has no vias. The worst-case current draw is about 450 mA (see the Power Budget page), so 40 mil power traces are enough for 0.5 oz copper.

**Verification:** KiCad's Design Rules Check passes with **0 errors and 0 unconnected items**, using the Peralta mill rules. The schematic parity check also passes, and the Gerber files pass the design-for-manufacturing check with no errors. My initials (**DB**) are on the top copper layer.

## KiCad Layout



**Figure 1:** Top copper layer (F.Cu) with ground pour.

<img width="2524" height="2524" alt="pcb-layout-front" src="https://github.com/user-attachments/assets/fdddff58-1c4f-4f8e-b1a8-0777200893b0" />


**Figure 2:** Bottom copper layer (B.Cu) with ground pour, viewed from the top of the board.

<img width="2524" height="2524" alt="pcb-layout-back" src="https://github.com/user-attachments/assets/9614a3fa-76a5-4b3f-ad14-bc1af1e2b3d0" />


**Figure 3:** KiCad 3D render, front of the board.

<img width="1427" height="1766" alt="pcb-render-front" src="https://github.com/user-attachments/assets/9af8fb4a-56e5-4784-9858-3feb52acd8ab" />


**Figure 4:** KiCad 3D render, back of the board.

<img width="1427" height="1766" alt="pcb-render-back" src="https://github.com/user-attachments/assets/c599d3cd-7763-423e-9720-0c47cac466d9" />


## Physical Board

**Figure 5:** Milled PCB before soldering.

<img width="1627" height="1587" alt="plain-pcb" src="https://github.com/user-attachments/assets/224b41d4-cf59-49a5-8aee-01929ac182e2" />


**Figure 6:** Finished PCB after soldering and testing, front.

<img width="2089" height="1532" alt="PCB-front" src="https://github.com/user-attachments/assets/892c9c2b-4146-474b-8602-3afb1de6c87e" />


**Figure 7:** Finished PCB after soldering and testing, back.

<img width="2141" height="1397" alt="PCB-back" src="https://github.com/user-attachments/assets/3bd05f06-986e-47d6-b903-61b914dc4c90" />


## Resources
 
- The PCB layout (top and bottom layers) as a PDF is available [here](https://github.com/user-attachments/files/34603415/DB_PCB_Layout.pdf)
- The KiCad project, including my custom symbol and footprint libraries, is available [here](https://github.com/user-attachments/files/34603430/DB_Audio_Subsystem3.zip)
- The Gerber and drill files submitted for manufacturing are available [here](https://github.com/user-attachments/files/34603440/DonovanBelt206.zip)
