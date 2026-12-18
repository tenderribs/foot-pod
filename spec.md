# foot_pod Design Specification

## Purpose

A shoe-mounted Bluetooth LE foot pod for running. It slides into the lace pocket of a running shoe, measures foot motion with a 6-axis IMU, and reports pace, cadence and distance to a Suunto Race S watch using the standard Bluetooth Running Speed and Cadence (RSC) profile. Main use is treadmill running, where the watch has no GPS.

The board is a cut-down version of the Seeed XIAO nRF54L15 Sense (schematic: https://files.seeedstudio.com/wiki/XIAO_nRF54L15/res/202004629_XIAO_nRF54L15_V1.2_SCH_260605.pdf.pdf), with USB, charging and the onboard debugger removed and a coin cell added. Firmware is developed on the XIAO first and ported to this board; this board is primarily a PCB design learning exercise.

## Requirements

### Power
- Source: one CR1632 lithium coin cell (3.0 V nominal, 16 mm diameter, 3.2 mm thick, about 125 to 140 mAh). Usable range about 2.0 to 3.2 V.
- No regulator: the nRF54L15 (1.7 to 3.6 V) and the IMU (VDD 1.71 to 3.6 V, VDDIO 1.08 to 3.6 V) run directly from the cell. The module's internal DC-DC handles core supply.
- Reverse-polarity protection with minimal voltage drop: low-Vth P-MOSFET ideal-diode arrangement, not a series Schottky.
- Bulk capacitor of 100 to 220 µF, low leakage, to cover radio current pulses the coin cell cannot supply. A CR1632 is rated for about 4 mA continuous and 10 mA pulse.
- Current budget while running: about 0.85 mA average (IMU about 0.65 mA, MCU about 0.15 mA, BLE about 0.03 mA). Standby target: a few µA (SoC System OFF plus IMU wake-on-motion).
- No USB, no charger, no battery voltage divider (the nRF54L15 measures its own supply).

### Interfaces
- Wireless: Bluetooth LE through the module's integrated chip antenna.
- Programming and debug: SWD test pads for VDD, GND, SWDIO, SWDCLK and nRESET, laid out as a Tag-Connect TC2030-NL footprint. First flash with a CMSIS-DAP probe and pyOCD; later updates over BLE via MCUboot.
- IMU to MCU: SPI (4-wire), plus IMU INT1 to a GPIO capable of waking the SoC from System OFF. Route INT2 to a second GPIO.
- One status LED with a series resistor sized for low current (about 1 mA or less).

### Functionality and key components
| Function              | Part                                  | Order code                                                                  | Notes                                                                                                                                                                                                                    |
| --------------------- | ------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Radio + MCU           | Ezurio BL54L15µ, chip antenna variant | 453-00223R                                                                  | nRF54L15 inside; pre-certified; about 6 x 8 mm. Follow the module datasheet's reference circuit, ground-plane and antenna keep-out rules exactly. Not in the JLCPCB library: JLCPCB Global Sourcing from DigiKey/Mouser. |
| IMU                   | ST LSM6DSV16XTR                       | LCSC C5267406                                                               | 6-axis, gyro to ±4000 dps, accel to ±16 g, 4.5 KB FIFO, LGA-14 2.5 x 3.0 mm. Decouple per datasheet.                                                                                                                     |
| Battery holder        | CR1632 SMD holder                     | e.g. G-Switch GT-CR1632-1Au (LCSC C2829975) or Q&J BS-1632-1 (LCSC C969910) | Must fit within the 18 mm board width.                                                                                                                                                                                   |
| Reverse-polarity FET  | Low-Vth P-MOSFET                      | Prefer a JLCPCB Basic part                                                  |                                                                                                                                                                                                                          |
| Bulk capacitor        | 100 to 220 µF, low leakage            | Prefer a JLCPCB Basic part                                                  |                                                                                                                                                                                                                          |
| Status LED + resistor | 0402 or 0603                          | Prefer JLCPCB Basic parts                                                   |                                                                                                                                                                                                                          |

Performance targets (firmware-dependent, listed for context): pace within 3% of a measured distance on steady runs; about 100 hours of running per cell.

### Physical
- Board outline: 28 x 18 mm, 2 layers, 0.8 mm FR-4.
- All components on the top side, so JLCPCB Economic (single-sided) assembly can be used.
- Layout: battery holder at one short end, module at the other short end with its antenna at the board edge and as far from the metal cell as possible; IMU near the board centre, rigidly mounted, away from the holder clip.
- Solid ground pour on the bottom layer except inside the module's antenna keep-out. No copper, vias, mounting holes or screws in the keep-out.
- No mounting holes needed: the board sits in a 3D-printed shell or conformal coating inside the shoe's lace pocket (about 30 x 20 mm available).
- Environment: sweat and occasional outdoor runs; protection comes from the shell or coating, not the PCB.
- Manufacturing: JLCPCB PCB + assembly. Prefer JLCPCB Basic parts for passives to avoid extended-part fees.

## Open Questions

- Which CR1632 holder fits within 18 mm and keeps the total stack thin? Check holder footprints and heights before placement.
- Does the module datasheet specify a minimum ground-plane size that a 28 x 18 mm board cannot meet?
- Will JLCPCB Economic assembly accept the LGA IMU and the globally sourced module, or does the order need Standard assembly? Confirm with a quote once the BOM exists.
- Exact GPIO assignment for SPI, IMU interrupts, LED and SWD: choose from the module pinout, keeping IMU traces short.
