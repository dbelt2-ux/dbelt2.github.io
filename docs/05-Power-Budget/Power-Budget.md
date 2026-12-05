---
title: Power Budget
tags:
- power-budget
- audio
---

## Overview

This power budget checks that the selected regulator and power supply can power every component in my audio subsystem at the same time, with a 25% safety margin. It follows the class power budget template. Current values come from each component's datasheet, using maximum or worst-case values.

<img width="1480" height="1369" alt="power-budget-1" src="https://github.com/user-attachments/assets/d1514d0b-b92e-4aa7-aee9-22d38366e05a" />



[Download the power budget spreadsheet (.xlsx)](https://github.com/user-attachments/files/35918990/power-budget.xlsx)

## Summary

| Item | Value |
|---|---|
| Power rails | One 5V regulated rail |
| Total current on 5V rail (with 25% margin) | 444 mA |
| 5V regulator | STMicroelectronics L7805CV, 1500 mA. **1056 mA remaining** |
| External power source | Class-provided 9V, 2000 mA wall adapter. **1548 mA remaining** |
| Battery life | Not applicable (wall supply) |

Both "remaining current" values are positive, so the regulator and wall supply can power the whole subsystem at worst-case load.

## Calculations

- **Speaker current:** The speaker draws its power through the LM386 amplifier, the same way a motor draws current through its motor driver. The LM386N-1 delivers about 325 mW into 8 Ω, so the worst-case peak speaker current is √(2 × 0.325 W ÷ 8 Ω) = **285 mA**.
- **LM386 quiescent current:** 8 mA maximum (datasheet).
- **Curiosity Nano current:** 50 mA, a conservative estimate covering the PIC18F57Q43 core running at 64 MHz, its I/O pins and the onboard debugger.
- **Red debug LED (RD3):** (5 V − 2.0 V) ÷ 330 Ω ≈ **9 mA**
- **Green power LED:** (5 V − 2.1 V) ÷ 1 kΩ ≈ **3 mA**
- **5V rail total:** 50 + 8 + 285 + 9 + 3 = 355 mA. With the 25% margin: 355 × 1.25 = **444 mA**.
- **Current drawn from the 9V supply:** The L7805 is a linear regulator, so its input current equals its output current plus its 8 mA quiescent current: 444 + 8 = **452 mA**.
- **Regulator heat:** (9 V − 5 V) × 0.444 A + 9 V × 0.008 A = **1.85 W**. With the TO-220 package's 50 °C/W junction-to-ambient rating, that is about 92 °C above room temperature, or about 117 °C at a 25 °C room. This is under the 125 °C junction limit, but with little margin.

## How I Used the Power Budget

I used the power budget to size the two parts that supply power to the board: the voltage regulator and the wall adapter. I listed every part that draws current from the 5V rail, used the worst-case value from each datasheet, and added a 25% safety margin. The speaker was the largest load by far, so I treated its peak current as continuous to stay on the safe side.

**Conclusions:**

1. **The L7805 has plenty of current capacity.** The worst-case 444 mA load uses less than a third of its 1.5 A rating.
2. **The 9V, 2 A wall adapter is more than large enough.** It has about 1548 mA of headroom at worst case.
3. **Heat, not current, is the regulator's real limit.** Because the L7805 is linear, it turns the extra 4 V into heat. At worst case it would run close to its temperature limit. This is why I chose a 9V supply instead of 12V, which would have produced about 3.2 W of heat.
4. **Real-world load is much lower than the worst case.** The speaker only plays short chimes and alerts, so the average current is far below 444 mA. The board was built and tested without a heatsink and worked correctly. Adding a heatsink or a switching regulator is listed as a Version 2.0 improvement.
5. **A battery would not work for this product.** A 9V alkaline battery (Energizer 522, about 600 mAh) would last only about 600 ÷ 452 ≈ **1.3 hours** at worst-case load, so a wall supply is required for a pet feeder that runs all day.

Full regulator and power supply comparisons are on the Component Selection page.
