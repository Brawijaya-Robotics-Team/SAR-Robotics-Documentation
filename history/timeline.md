# Timeline

Names follow repositories and archive folders. From 2013 to 2017 each archive folder names two robots. For 2015 and 2016 documents confirm one legged and one wheeled robot. How the later team names relate to each other is [not documented](../OPEN-QUESTIONS.md).

```mermaid
timeline
    title Fire-fighting and rescue robots at BRT
    2012-2013 : GALENO and RENATO : AVR controllers, fuzzy wall following
    2014 : AFUZA and GUPITA : oldest legged code found, with inverse kinematics
    2015-2016 : YUME (legged) : ALTAMIS and ZHAFINA (wheeled) : move to STM32F407
    2017-2020 : Bhatara Wijaya, fire fighting : quadruped test in 2017 : Dynamixel servos from the 2018 code : stair climbing in 2020
    2021-2022 : Bhatara Wijaya, SAR : sensor boards : gripper in 2022 code
    2023-2024 : MEIRO : missions with victims : Jetson Nano camera in 2024
    2025-2026 : MEIRO : STM32F411, new kinematics, simulation
```

| Year | Change | Evidence |
|---|---|---|
| 2012 | GALENO: fuzzy wall following on ATmega32 | `archive:2013 - PROJECT GALENA & GALENO/KRPAI 2013/Program/MK Utama/04 Desember 2012` |
| 2013 | RENATO: regional contest software, move to ATmega128 | `archive:2013 - PROJECT GALENA & GALENO/KRPAI 2013/Regional (Bismillah)/Software` |
| 2014 | GUPITA: six legs, 18 servos, inverse kinematics | `archive:2014 - PROJECT GUPITA & AFUZA/KRPAI BERKAKI 2014/KRPAI 2014/Program 2014/Servo/April/29/inv 2.c` |
| 2015 | ALTAMIS: first wheeled robot on STM32F4 | Progress report in `archive:2016 - PROJECT YUME & ZHAFINA` |
| 2015 | Code for red and blue field fire search, PID wall and carpet following | `YUME-research-2015/YUME_Main_Controller_Ver.2.0` |
| 2016 | Room-to-room navigation functions, compass (CMPS11), bumper | `YUME-research-2016/YUME_2.16_Main_Controller_Ver.1.0` |
| 2017 | Bhatara Wijaya: room algorithm and flame tracking with PID | `BW-research-2017/BW_2.17_Main_Controller_Ver.1.0` |
| 2017 | Quadruped walking code, revised in August | `archive:2018 - PROJECT_/RISET/QUADRUPED` |
| 2018 | Main program calls Dynamixel AX-12A movement code | `BW-research-2018/SOFTWARE uK UTAMA NASIONAL` |
| 2020 | Stair climbing and compass correction | `BW-research-2020/Main Code` |
| 2020 → 2021 | Repository descriptions change from "Firefighter Robot" to "SAR Robot" | GitHub descriptions |
| 2022 | Wall following with any body side facing forward; gripper calls | `BW-research-2022/Main Controller - 19 Mei 2022` |
| 2023 | Mission steps from start to victims, safety zones and finish | `MEIRO-research-2023/Main Controller Maze` |
| 2024 | Camera link to Jetson Nano | `MEIRO-research-2024/BW_Library/bw_jetson_coms.c` |
| 2025 | New vision model (SSD-MobileNet), sensor test programs | `victim-detection-v2`, `test-CMPS12` |
| 2026 | New inverse kinematics, ROS 2 and PyBullet simulation, new PCB | `test-new-kinematics-v1`, `MEIRO-gazebo-sim`, `local:KRSRI 2026/Elektrik` |

## Competition results

| Year | Result | Status |
|---|---|---|
| 2014–2018 | Seven regional awards, see [achievements](achievements.md) | [Reported] by a team poster |
| 2013, 2019–2022 | No record found | [Unknown] |
| 2023 | Best run: 4 victims rescued, failed at obstacle R5, finish not reached | [Reported] by the 2023 README |
| 2024 | Regional qualifier: 3 of 5 victims rescued. The README names both R9 and R10 as the limit | [Reported] by the 2024 README |

The poster and the 2023 and 2024 numbers were not checked against official results.
