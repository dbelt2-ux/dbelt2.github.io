---
title: Individual Block Diagram
tags:
- Block-Diagram
- Audio
---

## Overview

This block diagram shows the final audio subsystem of Team 206's Automatic Pet Feeder. It lays out how the hardware on my board is connected, which microcontroller pins and peripherals are used, and how my board communicates with my teammates' boards.

**Power source:** The subsystem is powered by a 9V, 1A unregulated wall supply, which feeds an L7805 voltage regulator that provides 5V at up to 1.5A.

**Power levels:** All components on the board run from the 5V regulated rail, including the PIC18F57Q43 Curiosity Nano and the LM386 audio amplifier. The 9V rail is used only as the input to the regulator.

**Sensors:** This subsystem has no sensors of its own. Its inputs are two digital signals from AJ's board, which tell it when to play a sound.

**Actuator:** An 8 Ω PUI Audio speaker, driven by an LM386 audio amplifier. The microcontroller generates tones by switching pin RC3 on and off in software, creating a square wave. The amplifier boosts that signal and drives the speaker over two pins.

**Team connections:** My board connects only to AJ's board, which acts as the hub of our team's design. The two boards are linked by an 8-pin ribbon cable:

| Ribbon Pin | Direction | My MCU Pin | Purpose |
|---|---|---|---|
| 1 | AJ → Donovan | RB0 | Play feeding chime |
| 2 | AJ → Donovan | RB1 | Play alert tone |
| 3–7 | — | — | Unused |
| 8 | — | GND | Shared ground |

Both signals are 5V digital, one pin each. Every ribbon cable pin connects directly to a microcontroller pin, not to a sensor or actuator.

## Block Diagram

<img width="1234" height="1500" alt="block-diagram (1)" src="https://github.com/user-attachments/assets/43612203-29f3-44c5-a034-70b263ff84b4" />



**Source files:** [block-diagram-source.zip](https://github.com/user-attachments/files/35900451/block-diagram-source.zip)



## How Each Block Meets the Product Requirements

| Block | What it does | Product requirement it supports |
|---|---|---|
| 9V wall supply | Provides power from a standard outlet | The feeder runs continuously from wall power without batteries that need replacing |
| L7805 regulator | Steps 9V down to a stable 5V rail | All electronics receive the safe, stable voltage they are rated for |
| PIC18F57Q43 Curiosity Nano | Reads the two signals from AJ's board and generates tones with PWM | Each subsystem is controlled by its own PIC microcontroller, as required by the course |
| Ribbon cable connection (RB0, RB1, GND) | Receives "feeding" and "alert" commands from the hub board | The subsystems communicate so the feeder works as one system |
| LM386 amplifier | Boosts the PWM signal to a level that can drive a speaker | The chime and alerts are loud enough for the pet and owner to hear |
| 8 Ω PUI Audio speaker | Plays the feeding chime and alert tone | The feeder gives an audible cue when food is dispensed and when food is low |
