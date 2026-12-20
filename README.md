# STM32 Industrial Gateway (Rev A)

A 4-layer industrial gateway PCB built around an **STM32F407VGT6**. It bridges **10/100 Ethernet**, **CAN 2.0B** and **USB 2.0 Full Speed**, and reads one **0–10 V** and one **4–20 mA** sensor input, from a **9–36 V** industrial supply.

Designed by hand in **Altium Designer** as a design-only portfolio project: the board has not been fabricated. Every value is traced to a datasheet, and the known mistakes and limitations are documented openly.

![Top view of the board (3D render)](docs/images/3d_top.png)

## Highlights

| | |
| --- | --- |
| MCU | STM32F407VGT6, Cortex-M4F, LQFP100 |
| Ethernet | LAN8742AI PHY over RMII (REF_CLK Out mode), Pulse J0011D01BNL RJ45 with magnetics, Auto-MDIX |
| CAN | bxCAN1 + MCP2542FD transceiver, SZNUP2105L TVS, 120 Ω termination fitted, up to 1 Mbit/s |
| USB | USB 2.0 Full Speed device on a USB-C receptacle, USBLC6-2SC6 ESD protection |
| Analog | 0–10 V and 4–20 mA inputs, TVS + ADA4098 Over-The-Top buffers + RC filters into the 12-bit ADC |
| Power | 9–36 V input, reverse-polarity Schottky, 5 kW TVS, LM2593HV 5 V buck, TLV1117LV 3.3 V LDO |
| PCB | 120 × 100 mm, 4 layers (Signal / GND / 3.3 V / Signal), 1.6 mm, 98 components |
| Impedance | 90 Ω USB and 100 Ω Ethernet differential pairs, top layer, no vias, length-matched |
| Verification | Altium DRC: 0 violations, 0 waived; scripted checks of pair lengths, plane voids and drill registration |

![Angled view of the board (3D render)](docs/images/3d_angled.png)

## Documentation

- [Design documentation (Draft 0.3, PDF)](Documentation/STM32%20Industrial%20Gateway%20-%20Design%20Documentation%20%28Draft%200.3%29.pdf) — requirements, architecture, circuit design with every formula, component choices and alternatives, PCB design, verification, manufacturing outputs, limitations, and a section listing the mistakes made during the project with their fixes.
- [Schematic and PCB print (Altium Smart PDF)](STM32%20Ethernet%20+%20CAN%20+%20USB%20Board/STM32%20Ethernet%20+%20CAN%20+%20USB%20Board.pdf)

## Layout

![Top layer and top overlay in Altium](docs/images/pcb_top_overlay.png)

![Layer stack-up](docs/images/stackup.png)

## Schematics

| Power | MCU |
| --- | --- |
| ![Power sheet](docs/images/sch_power.png) | ![MCU sheet](docs/images/sch_mcu.png) |
| **Ethernet** | **Analog inputs** |
| ![Ethernet sheet](docs/images/sch_ethernet.png) | ![Analog sheet](docs/images/sch_analog.png) |
| **USB-C** | **CAN** |
| ![USB-C sheet](docs/images/sch_usb.png) | ![CAN sheet](docs/images/sch_can.png) |

## Repository layout

| Path | Contents |
| --- | --- |
| `STM32 Ethernet + CAN + USB Board/` | Altium project: `.PrjPcb`, 7 schematic sheets, `Stm32_GatewayPCB.PcbDoc`, PCB library, OutJob |
| `STM32 Ethernet + CAN + USB Board/Project Outputs …/` | Gerbers, NC drill, pick-and-place, STEP, DRC report, `Gerbers_Rev_A.zip` |
| `Release_RevA_2026-12-20/` | Release package: Gerber + drill, assembly files (BOM, pick-and-place), 3D, PDF |
| `STM32 Ethernet + CAN + USB Board.csv` | Bill of materials |
| `Documentation/` | Design documentation (PDF) |
| `DataSheet/` | Datasheets and application notes for the parts used; `Footprint-sources/` holds the capacitor series datasheets the C31/C34 footprints were taken from |
| `NUCLEO-144pins_Altium_Schematics-Layout/` | ST's NUCLEO-144 (MB1137) reference design, used as a reference for the LAN8742A circuit |
| `CubeMX/` | STM32CubeMX pin configuration (`.ioc`) |
| `3D-Screenshots/` | 3D renders of the board |

## Status and known limitations

Rev A is complete as a design (DRC clean, fabrication outputs generated) but has **not been built or tested**. Known limitations and suggested Rev B changes are listed in Section 9 of the design documentation; mistakes found during design and review are in Section 10. Main Rev B items: 1 % R2 on the VBUS divider, a lower-trip PTC on the 4–20 mA input, power-good flag routed to the MCU, a jumper on the CAN terminator, pull-downs on unused bootloader pins, and a surge-rated reverse-polarity diode.

## Acknowledgments

Design, schematic capture and layout by **Eng. Ahmed MK Alzoubi**. Claude (Anthropic) was used as a design-review assistant: checking values against datasheets, scripted checks of the board file, and drafting the documentation. An independent AI review of the documentation was also run; both its findings and the assistant's own mistakes are recorded in the documentation.

## Third-party material

The datasheets and application notes in `DataSheet/`, and the NUCLEO-144 design files in `NUCLEO-144pins_Altium_Schematics-Layout/`, are the property of their respective manufacturers (STMicroelectronics, Microchip, Texas Instruments, Analog Devices, and others). They are included unmodified for reference only; download the latest versions from the manufacturers.
