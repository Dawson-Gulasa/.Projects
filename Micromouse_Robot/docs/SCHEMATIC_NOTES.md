# Micromouse — November 29, 2026 schematic index

The [five-sheet schematic](Micromouse_Schematics.pdf) supersedes the November 16 design snapshot previously linked here.

| Page | Sheet | Main detail |
|---|---|---|
| [1](Micromouse_Schematics.pdf#page=1) | IMU | BNO080, I²C, host boot/reset, oscillator and decoupling |
| [2](Micromouse_Schematics.pdf#page=2) | MCU | STM32F405RGT6W, 6.2 pF crystal capacitors, SWD/UART, status LEDs and PC10 user pushbutton |
| [3](Micromouse_Schematics.pdf#page=3) | Voltage regulators | Battery input, protection provision, 3.3 V and 5 V buck stages |
| [4](Micromouse_Schematics.pdf#page=4) | IR Sensors | Six TSAL6200 emitters switched by Q2–Q7 P-channel MOSFETs and six IR receiver networks |
| [5](Micromouse_Schematics.pdf#page=5) | Motor Driver | DRV8833PWP, motor/feedback connectors, nFAULT, **nSLEEP default-off pull-down**, and C28 bulk capacitor |

## Important revisions from the prior design

- **Motor enable defaults off:** Sheet 5 shows **R29 = 10 kΩ to GND on `M_NSLEEP`**. This replaces the older description that said the driver was pulled high during reset. The schematic's firmware note requires safe PWM states before driving PC8 high, then waiting for wake-up.
- **IR emitter switching:** Sheet 4 shows six independent P-channel MOSFET-controlled IR emitter branches with 220 Ω series resistors, plus six receivers with 10 kΩ bias resistors.
- **User input:** Sheet 2 adds a PC10-connected `USER_BTN_N` circuit with R11 and C9, alongside the MCU reset button.
- **Motor supply bulk capacitance:** Sheet 5 includes **C28 = 100 µF** alongside 22 µF local supply capacitors C26 and C27.
- **Pin mapping:** `IR_1`–`IR_4` enter PC0–PC3 and `IR_5`/`IR_6` enter PA2/PA3. Motor feedback uses PC6/7 and PA0/1. See [ARCHITECTURE.md](ARCHITECTURE.md) for the complete interface table.

## Engineering review focus

Before performance claims are added, the team can verify startup motor states, buck rail regulation/current margin, IR detection and calibration, IMU host communication, motor/encoder feedback, and the programming/debug interfaces.

These points are **documentation and review items**, not evidence of testing or approval. All component values come from the provided schematic revision.
