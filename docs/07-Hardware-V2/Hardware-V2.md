---
title: Hardware V2.0
tags:
- hardware-v2
- audio
---

# Hardware Version 2.0

## Overview

The Version 1.0 audio board was built, tested and worked as designed: it plays the feeding chime and alert tone when AJ's board signals it, and every test point measured as expected. Building and testing the board still showed several things I would change in a second version. Each improvement below references the part on my schematic (see the Schematic page) that it affects.

## Improvements

### 1. Regulator heat (U1, L7805)

The power budget shows the L7805 can dissipate about 1.85 W at worst-case load, which would put it near its 125 °C junction limit without a heatsink. The board worked without one because the speaker only plays short sounds, but there is little margin. In Version 2.0, I would replace U1 with the Murata OKI-78SR-5/1.5 switching regulator, which I compared on the Component Selection page. It uses the same 3-pin footprint and pinout as the L7805, so it drops into the existing layout with no rerouting, and at about 90% efficiency it produces very little heat. If cost mattered more, the cheaper fix would be to keep the L7805 and add the TO-220 heatsink.

### 2. Defined input states on the ribbon cable (J2, RB0 and RB1)

RB0 and RB1 are driven by AJ's board. If the ribbon cable is unplugged, those pins float and could randomly read high, which could play a sound by accident. In Version 2.0, I would add a 10 kΩ pull-down resistor from each line to ground so the inputs always read low when nothing is driving them. I would also add a small series resistor (about 1 kΩ) on each line to protect the PIC if the boards are ever connected incorrectly.

### 3. Reverse-polarity protection (J1, F1)

The power input has a fuse (F1) but nothing to stop a wrong adapter from applying reversed voltage. In Version 2.0, I would add a Schottky diode (such as a 1N5819) in series after the fuse. Its roughly 0.4 V drop still leaves about 8.6 V for the regulator, above the L7805's 7 V minimum input.

### 4. Amplifier efficiency and idle power (U3, LM386)

The LM386 is a class-AB amplifier, so it wastes more power as heat than a class-D part and always draws its quiescent current, even when no sound is playing. In Version 2.0, I would consider the PAM8302A class-D amplifier, which I also compared on the Component Selection page. It is more efficient, provides more output power, and has a shutdown pin that the PIC could use to turn the amplifier off between sounds. The trade-off is that it is surface-mount, so it is harder to hand-solder and needs more careful layout.

### 5. Smaller board (J5 and the expansion header)

The 2x12 GPIO breakout (J5) and the 8-pin expansion header were added for debugging and future expansion, and neither was needed in the final design. Now that the design is proven, Version 2.0 could remove them and shrink the board well below its current 100 mm × 100 mm, which saves material and milling time and makes the board easier to fit inside the feeder.

## Summary

| # | Change | Schematic parts affected | Benefit |
|---|---|---|---|
| 1 | Switching regulator (or heatsink) | U1 | Much less heat, more thermal margin |
| 2 | Pull-down and series resistors on ribbon inputs | J2, RB0, RB1 | No false triggers when unplugged, input protection |
| 3 | Reverse-polarity diode | J1, F1 | Protects the board from a wrong adapter |
| 4 | Class-D amplifier with shutdown | U3 | Higher efficiency, lower idle power |
| 5 | Remove unused headers, shrink board | J5, expansion header | Smaller, cheaper, easier to mount |
