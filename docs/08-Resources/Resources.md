---
title: Resources
tags:
- resources
- audio
---

# Resources

## Microcontroller Code

The final MPLAB X project for the audio subsystem runs on the PIC18F57Q43 Curiosity Nano and is written in C (XC8 compiler). It does not use MCC; all pins and the clock are configured directly in `main.c`.

**What the code does:**

- Generates tones by switching RC3 on and off in software to make a square wave, which the LM386 amplifies to drive the speaker.
- Plays a two-note "ding-dong" feeding chime (1000 Hz, then 750 Hz) when AJ's board sets ribbon pin 1 (RB0) high.
- Plays three short 2000 Hz alert beeps when AJ's board sets ribbon pin 2 (RB1) high.
- Uses edge detection so each sound plays once per event, even if AJ's board holds the pin high.
- Lights the red debug LED (RD3) while a sound plays, and plays a steady 1 kHz test tone while the debug button (RD4) is held.

[Download the MPLAB X project (.zip)](https://github.com/user-attachments/files/35919915/DB_Audio_Code.zip)

## Other Design Files

All other design files are on their own pages:

- Block diagram source files: Block Diagram page
- Power budget spreadsheet: Power Budget page
- Schematic PDF and KiCad project: Schematic page
- PCB layout, KiCad project and Gerber files: PCB Design page
