# Micromouse — electronics architecture

**Revision documented:** November 29, 2026. The [five-sheet schematic](Micromouse_Schematics.pdf) and linked PCB images are the latest supplied design files. They describe circuit connectivity and PCB design; they do not claim tested motion or competition performance.

## System and power interfaces

```text
BNO080 IMU (I²C + INTN) ─────┐
Six IR receivers (IR_1–IR_6) ├──► STM32F405RGT6 ◄── motor feedback
Six switched IR emitters ◄───┤           │
SWD/UART, reset, button ─────┘           │ four PWM nets, PC8 nSLEEP
                                         ▼
                                    DRV8833PWP
                                      │      │
                                   Motor 1  Motor 2

Battery input ─► fuse/protection provision ─► 3.3 V and 5 V buck regulators
                                        └────► DRV8833 VM supply
```

## Microcontroller and host interfaces (sheet 2)

The MCU is **STM32F405RGT6W**. The latest sheet documents an external crystal (`Y2`) with **6.2 pF C10/C11**, 2.2 µF VCAP capacitors, reset/BOOT0 support, red/blue/green test LEDs, SWD connector `J2`, and UART/Bluetooth connector `J1`. A new **SW2 user button** connects to `USER_BTN_N` on **PC10** with **R11 10 kΩ** and **C9 1 µF**.

| Signals | STM32 pins | Use |
|---|---|---|
| `SCL` / `SDA` | PB8 / PB9 | I²C to BNO080 |
| `INTN` | PC4 | IMU interrupt |
| `SWDIO` / `SWCLK` | PA13 / PA14 | Debug/programming |
| `UART_TX` / `UART_RX` | PB10 / PB11 | UART3/Bluetooth connector |
| `M1_PWM_A` / `M1_PWM_B` | PA8 / PA9 | Motor 1 direction/speed inputs |
| `M2_PWM_A` / `M2_PWM_B` | PA10 / PA11 | Motor 2 direction/speed inputs |
| `M_NSLEEP` / `M_NFAULT` | PC8 / PC9 | DRV8833 enable/status |
| `M1_C_A` / `M1_C_B` | PC6 / PC7 | Motor 1 feedback connections |
| `M2_C_A` / `M2_C_B` | PA0 / PA1 | Motor 2 feedback connections |
| `IR_1`–`IR_4` | PC0–PC3 | IR receiver inputs |
| `IR_5` / `IR_6` | PA2 / PA3 | IR receiver inputs |
| `IR_GPIO_1` / `IR_GPIO_2` | PC11 / PC12 | IR emitter control |
| `IR_GPIO_3` | PD2 | IR emitter control |
| `IR_GPIO_4`–`IR_GPIO_6` | PB3–PB5 | IR emitter control |

The MCU's pins and net labels are transcribed from the supplied schematic, not from an independent board-level test.

## BNO080 IMU (sheet 1)

A **BNO080** provides inertial measurements over I²C. The sheet shows supply and I/O decoupling, host/boot/reset lines, 2.2 kΩ pull-ups, and a local oscillator. The drawing's note lists **0x4A** as the intended 7-bit address; the final address/strap should be checked against the actual assembled configuration when integrating firmware.

## Six position IR detection (sheet 4)

Each of the six **TSAL6200 IR emitters** has a **P-channel MOSFET high-side switch (`Q2`–`Q7`)** driven from its own `IR_GPIO_*` line. The IR receiver circuits present six inputs (`IR_1`–`IR_6`) to the MCU. The updated 3D and PCB views show the radial sensor placement and routing around the perimeter.

## Power delivery (sheet 3)

Battery input `J3` feeds `V_BAT` through the switch/protection stage shown with `XF1` and `Q1`. Two separate buck-regulator circuits `U3/U4` produce the **3.3 V** and **5 V** rails. Both use **2.2 µH inductors** and locally placed input/output capacitors. Component current, thermal performance and regulator stability must be checked against the final BOM and lab results.

## DRV8833 motor driver (sheet 5)

`U5` is a **DRV8833PWP** dual H-bridge with independent PWM input pairs, output connectors and `M_NFAULT`. In this revision, **R29 10 kΩ pulls `M_NSLEEP` LOW**, so the device remains disabled by default while the MCU resets or initializes. The firmware must establish defined motor input states, then **drive PC8 HIGH** and allow the driver wake-up time before motion.

Motor supply decoupling includes **C26/C27 (22 µF each)** and **C28 (100 µF bulk)**, in addition to the driver's local pump/logic capacitors.

## Revision gallery and schematic

- [Micromouse 3D PCB rendering](../media/micromouse_pcb_3d.png)
- [Micromouse routing screenshot](../media/micromouse_pcb_layout.png)
- [November 29 five-sheet schematic](Micromouse_Schematics.pdf)
- [Schematic sheet index and revision notes](SCHEMATIC_NOTES.md)

Firmware and the CAD-native design files are maintained separately. This public overview records the engineering design without asserting final electrical or competition validation.
