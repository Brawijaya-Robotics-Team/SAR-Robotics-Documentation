# Electronics

## Controllers

| Chip | Role | Era |
|---|---|---|
| STM32F407VG | Main controller | 2015–2024 |
| STM32F103C8 | Sensor and gripper boards | 2019–2024 |
| STM32F411CE (Black Pill) | Main controller of the new design | 2025–2026 |
| Jetson Nano | Vision and navigation | 2024–2026 |

The 2026 Jetson extension board uses a symbol named "Jetson Nano Orlin", so it may be designed for a Jetson Orin Nano **[Unknown]**. The two have different power requirements.

Old projects use CooCox CoIDE with the Standard Peripheral Library; new ones use STM32CubeIDE with HAL. CoIDE is no longer maintained, so expect work when reopening old projects.

## KiCad boards in `local:KRSRI 2026/Elektrik`

Component lists read from the schematics **[Verified]**. Boards were not checked for correctness, and which of them was manufactured is **[Unknown]**.

| Board | File | Main parts |
|---|---|---|
| STM32 mainboard (final) | `local:KRSRI 2026/Elektrik/Meiro Final Board/STM32 Mainboard.kicad_sch` | STM32F411CEU6, connectors for AX-12 and HX-35HM servos, two TCS3200 connectors, 74HC126 and 74HC04, level shifters, two Mini560 regulators, 6 A fuse, surge and reverse-polarity parts |
| Earlier main board | `local:KRSRI 2026/Elektrik/Meiro_Board_23.kicad_sch` | VL53L0X connectors, servo connectors, Jetson socket, L7805 and XL4014 regulators, fuse |
| Jetson extension | `local:KRSRI 2026/Elektrik/JETSON v1/Jetson Nano Extension Board (1).kicad_sch` | VL53L0X connectors, two TCA9548A multiplexers, CMPS12 |
| Debugging board 2.0 | `local:KRSRI 2026/Elektrik/Debugging_Board_Meiro Ver 2.0.kicad_sch` | 74HC126 buffer, regulators, level shifting |

## Power

### Jetson Nano supply history

| Year | What happened | Label |
|---|---|---|
| 2024 | The Jetson Nano was fed straight from an XL step-down module with no extra capacitor. The voltage was unstable and the Jetson sometimes switched off | [Reported] by a team member |
| 2025 | Plan: add SMD capacitors and four voltage regulators so that more current can be drawn | [Reported]; no 2025 schematic was found |
| 2026 | L7805 regulators were used | [Reported]; which board ran in the competition is [Unknown] |

Whether these changes solved the problem is **[Unknown]**.

### What the two main board schematics show

Connections were read from a netlist exported from each file **[Verified]**. They describe the design, not a measured board.

| | `Meiro_Board_23` (file dated Oct 2025) | `Meiro Final Board/STM32 Mainboard` (file dated May 2026) |
|---|---|---|
| Buck modules | Two XL4014, outputs joined together | Two Mini560, separate outputs |
| 5 V regulators | Four L7805 in parallel, fed by the XL4014 modules | No L7805 |
| Jetson supply | Jetson socket on the 5 V rail shared with sensors and logic | No Jetson socket; one Mini560 goes to a screw terminal |
| Capacitors on the supply | Only 0.1 µF parts | 470 µF, 2200 µF and 4700 µF, plus surge protectors |
| Fuse | Covers the servo rail and the regulators | 6 A fuse covers **only the two Mini560 modules**; the 12 V servo rail is **not fused** |

### Points to check before reusing these designs **[Proposal]**

- **L7805 in parallel.** An L7805 is a linear regulator rated at about 1.5 A. Parallel parts do not share current evenly, they need an input of about 7 V or more, and they turn the extra voltage into heat (for example 12 W at 8 V input and 4 A). A Jetson Nano developer kit can ask for up to 4 A at 5 V.
- A safer design gives the Jetson its **own switching regulator** (5 V, 4–5 A or more) with a large capacitor close to its connector.
- Joining the outputs of two buck modules can make them share current badly.
- **Add a fuse to the servo rail** of the May 2026 design before powering it from a battery.
- Measure the voltage at the Jetson under full load, with the servos moving, using an oscilloscope.

### Current draw

The 2023 README reports 3.4 A average at 11.1 V while walking **[Reported]**; no measurement data was found. The 2024 mechanical notes mention an added second battery that was hard to service.
