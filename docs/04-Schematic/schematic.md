---
title: Schematic
---

# Schematic

## Overview

This schematic shows the final design of the **audio subsystem** of Team 206's Automatic Pet Feeder. A PIC18F57Q43 Curiosity Nano generates a square-wave tone on RC3, which is filtered and amplified by an LM386 audio amplifier to drive an off-board speaker. The board receives two digital signals from the team hub (AJ's board) through an 8-pin IDC ribbon cable: one to play the feeding chime and one to play the alert tone.

**Power:** A 9 V wall adapter enters through a through-hole barrel jack and a removable 1 A fuse, then an L7805 linear regulator produces the 5 V rail. The regulator has 0.33 µF input and 0.1 µF output capacitors, a 10 µF bulk capacitor supports the rail, and a green LED shows when 5 V is present. Jumpers JP1 and JP2 isolate the amplifier and the microcontroller from the 5 V rail for troubleshooting.

**Controller:** The PIC18F57Q43 Curiosity Nano (custom symbol) is powered through VBUS with a 0.1 µF bypass capacitor. It is programmed through the Curiosity Nano's onboard USB debugger. RB0 (feeding chime) and RB1 (alert tone) connect to the ribbon cable along with ground. Five additional I/O lines are also routed to the ribbon cable as spares.

**Audio:** The square wave from RC3 passes through a 1 kΩ / 47 nF low-pass filter and a 1 µF coupling capacitor, then a 10 kΩ volume potentiometer into the LM386 (gain of 20). The output drives the speaker through a 220 µF coupling capacitor, with a 10 Ω / 47 nF network for stability.

**Debug and expansion:** A red debug LED (RD3), a hardware-debounced push button with a 10 kΩ pull-up (RD4), four test points (+5 V, GND, AUDIO_PWM, amplifier output), an 8-pin expansion header, and a 2x12 header that breaks out all unused GPIO pins.

<img width="3508" height="2481" alt="DB_Audio_Schematic" src="https://github.com/user-attachments/assets/06e133c7-0fdb-4f84-8727-c83bfab9cefc" />


**Figure 1:** Audio subsystem schematic.

## Resources

- [Download the schematic (PDF)](https://github.com/user-attachments/files/35918769/DB_Audio_Schematic.pdf)

- [Download the KiCad project (.zip)](https://github.com/user-attachments/files/35918785/DB_Audio_Subsystem3.1.zip)



.
