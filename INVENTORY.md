# Inventory

State as of December 2026. All links to old repositories are kept in this file, so only this file needs editing if the repositories are transferred to the BRT organization. See [labels and path forms](README.md#how-to-read-the-labels).

## GitHub repositories (`MEIRO-MAZE`)

"Period" comes from the repository name or its README. Commit dates are not research dates: much old code was uploaded in 2025.

| Repository | Period | Purpose | Main computer | Language | Status | Visibility |
|---|---|---|---|---|---|---|
| [YUME-research-2015](https://github.com/MEIRO-MAZE/YUME-research-2015) | 2015 | Legged fire-fighting robot | STM32F407VG | C | Unknown | Public |
| [YUME-research-2016](https://github.com/MEIRO-MAZE/YUME-research-2016) | 2016 | Hexapod, flame and range sensing | STM32F407VG | C | Unknown | Public |
| [BW-research-2017](https://github.com/MEIRO-MAZE/BW-research-2017) | 2017 | Fire-fighting hexapod | STM32F407VG | C, Arduino | Unknown | Public |
| [BW-research-2018](https://github.com/MEIRO-MAZE/BW-research-2018) | 2018 | Fire-fighting hexapod, Dynamixel servos | STM32F407VG | C | Unknown | Public |
| [BW-research-2019](https://github.com/MEIRO-MAZE/BW-research-2019) | 2019 | Main controller, rangefinder board, IK library | STM32F407VG, F103C8 | C | Unknown | Public |
| [BW-research-2020](https://github.com/MEIRO-MAZE/BW-research-2020) | 2020 | Main controller, stair climbing, tracer board | STM32F407VG, F103C8 | C | Unknown | Public |
| [BW-research-2021](https://github.com/MEIRO-MAZE/BW-research-2021) | 2021 | SAR robot | STM32F407VG, F103C8 | C | Unknown | Private |
| [BW-research-2022](https://github.com/MEIRO-MAZE/BW-research-2022) | 2022 | SAR robot, gripper | STM32F407VG, F103C8 | C | Unknown | Private |
| [MEIRO-research-2023](https://github.com/MEIRO-MAZE/MEIRO-research-2023) | 2022–2023 | KRSRI 2023 hexapod | STM32F407VG, F103C8 | C | Completed [Reported] | Private |
| [MEIRO-research-2024](https://github.com/MEIRO-MAZE/MEIRO-research-2024) | 2023–2024 | KRSRI 2024 hexapod with Jetson camera | STM32F407VG, Jetson Nano | C | v1.0 released [Reported] | Private |
| [victim-detection-v1](https://github.com/MEIRO-MAZE/victim-detection-v1) | 2023–2024 | YOLO victim detection | Jetson Nano | Python | v1.0 released [Reported] | Private |
| [victim-detection-v2](https://github.com/MEIRO-MAZE/victim-detection-v2) | 2024–2025 | SSD-MobileNet victim detection | Jetson Nano | Python | v1.1 released [Reported] | Private |
| [STM32-serial-communication-to-jetson-nano-v1](https://github.com/MEIRO-MAZE/STM32-serial-communication-to-jetson-nano-v1) | 2024–2025 | UART link STM32 ↔ Jetson | STM32F407VG | C | v1.1 released [Reported] | Private |
| [test-CMPS12](https://github.com/MEIRO-MAZE/test-CMPS12) | 2025 | Compass and tilt sensor test | STM32F411CE | C | Experimental | Public |
| [test-VL53L0X](https://github.com/MEIRO-MAZE/test-VL53L0X) | 2025 | Multiple distance sensor test | STM32F411CE | C | Experimental | Public |
| [test-old-kinematics](https://github.com/MEIRO-MAZE/test-old-kinematics) | 2026 | Older gait program on F411 | STM32F411CE | C | Experimental | Private |
| [test-new-kinematics-v1](https://github.com/MEIRO-MAZE/test-new-kinematics-v1) | 2026 | New inverse kinematics and gaits | STM32F411CE | C | Experimental | Private |
| [MEIRO-gazebo-sim](https://github.com/MEIRO-MAZE/MEIRO-gazebo-sim) | 2026 | ROS 2 robot model and Gazebo simulation | PC | Python, XACRO | Active development [Reported] | Private |
| [MEIRO-PyBullet-sim](https://github.com/MEIRO-MAZE/MEIRO-PyBullet-sim) | 2026 | PyBullet simulation and guide | PC | Python | Experimental | Private |
| [.github](https://github.com/MEIRO-MAZE/.github) | 2025 | Organization profile page | – | Markdown | – | Public |

Credits written in repository READMEs: Luhur Pambudi (MEIRO-research-2024, victim-detection-v1); Rachmat Gifari (victim-detection-v2, serial communication, sensor tests); Rahmat (Gazebo model). Other contributors: see [open questions](OPEN-QUESTIONS.md).

## Local only: STM32CubeIDE workspace

These folders have no matching repository. They exist only in a local workspace unless someone copied them elsewhere.

| Folder | Content | Chip |
|---|---|---|
| `ws:meiro_hexapod_2026` | Integration firmware skeleton for 2026 | F407VG |
| `ws:Testing_MEIRO_2026` | Servo response and movement tests | F407VG |
| `ws:test_hexapod`, `ws:test_gait_hex` | Early gait experiments with AX-12 | F411CE |
| `ws:test_servoax12`, `ws:AX12A_Non_DirPin`, `ws:test_uart` | Servo bus tests | F411CE, F407VG |
| `ws:Test_Hiwonder_HX35HM`, `ws:Test_Hiwonder_HX35HM_stmbesar`, `ws:Test_Hiwonder_HX35HM_stmkecil` | Hiwonder HX-35HM servo tests | F407VG, F411CE |
| `ws:Test_MG90` | Small PWM servo test | F411CE |
| `ws:Test_VL53L0X`, `ws:Multiplexer` | Distance sensor and I²C multiplexer tests | F407VG, F411CE |
| `ws:Test_ICM20948_try1` | ICM-20948 motion sensor test | F407VG |
| `ws:Test-SPI-w-Jetson` | SPI link to Jetson | F411CE |
| `ws:Debugging_JetsonNano` | Serial debugging with Jetson | F411CE |
| `ws:MEIRO_rev2` | CubeMX configuration only; main loop is empty | F411CE |

Five workspace folders have the same `main.c` as a repository: `Test_CMPS12_stmKecil` (test-CMPS12), `Test_VL53L0X_stmkecil` (test-VL53L0X), `Test_Hexapod_2026` (test-old-kinematics), `Test_Hexapod_2026_ver2` (test-new-kinematics-v1), `Test_JetsonCom` (serial communication).

## Local only: working folders

| Folder | Content |
|---|---|
| `local:KRPAI 2019` | Snapshot of the 2019 main controller |
| `local:KRSRI 2024/Berkas` | Proposal, progress report, rule briefing notes |
| `local:KRSRI 2024/Riset` | Mechanical research notes |
| `local:KRSRI 2024/Mekanik-20250502T025936Z-1-001/Mekanik` | 2024 CAD files |
| `local:KRSRI 2025/Mekanik` | Leg design images |
| `local:KRSRI 2025/Vision MEIRO Final` | Vision experiments |
| `local:KRSRI 2025/Software Rahmat` | Learning code and reference libraries |
| `local:KRSRI 2026/Elektrik` | KiCad boards |
| `local:KRSRI 2026/Mekanik` | Inventor and SolidWorks models, arena meshes |
| `local:KRSRI 2026/Software/JETSON` | Jetson tests: camera, compass, SPI, distance sensors |
| `local:KRSRI 2026/Software/ROS-JetsonNano` | ROS 1 concept and first package |
| `local:KRSRI 2026/Software/Vision` | Victim datasets and newer vision scripts |
| `local:KRSRI 2026/Hiwonder Research` | Servo driver and vendor examples |

**Risk:** this work has no version control that we found. Back it up.

## Third-party references

Not written by the team. Check each license before reusing code.

| Item | Source | License | Location |
|---|---|---|---|
| AxelFlow | `github.com/SrikarBharadwajR/AxelFlow` | GPL v3 | `local:KRSRI 2025/Software Rahmat/AxelFlow` |
| hexapod-kinematics-library | `github.com/mithi/hexapod-kinematics-library` | Apache | `local:KRSRI 2025/Software Rahmat/hexapod-kinematics-library` |
| Hexapod MATLAB material | C. Urrea and L. Valenzuela; `github.com/Lazerkill/Briggs` | See license file | `local:KRSRI 2026/Software/Pergerakan/Hexapod MATLAB` |
| hexapod-spider-wep | `github.com/enesvardar/hexapod-spider-wep` | Unknown | `local:KRSRI 2026/Software/Pergerakan/hexapod-spider-wep` |
| jetson-inference | Added as a submodule or copy | See its files | `local:KRSRI 2026/Software/Vision/victim-detection-v2/extern` |
| Phoenix hexapod code | Open-source Phoenix code (Zenta and others) | Check file headers | `MEIRO-research-2024/BW_Phoenix_Code.c` |
