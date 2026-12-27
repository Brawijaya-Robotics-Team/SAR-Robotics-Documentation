# Timeline

Team names follow repository names and descriptions. How the three teams relate to each other (rename, succession or parallel teams) is [not documented](../OPEN-QUESTIONS.md).

```mermaid
timeline
    title Legged rescue robots at BRT
    2015-2016 : YUME : STM32F407, PING, colour and UV flame sensors
    2017-2020 : Bhatara Wijaya, fire fighting : Dynamixel servos from the 2018 code : stair climbing in 2020
    2021-2022 : Bhatara Wijaya, SAR : sensor boards : gripper in 2022 code
    2023-2024 : MEIRO : missions with victims : Jetson Nano camera in 2024
    2025-2026 : MEIRO : STM32F411, new kinematics, simulation
```

| Year | Change | Evidence |
|---|---|---|
| 2015 | Code for red and blue field fire search, PID wall and carpet following | `YUME-research-2015/YUME_Main_Controller_Ver.2.0` |
| 2016 | Room-to-room navigation functions, compass (CMPS11), bumper | `YUME-research-2016/YUME_2.16_Main_Controller_Ver.1.0` |
| 2017 | Leg angles converted to PWM servo pulses | `BW-research-2017/BW_2.17_Main_Controller_Ver.1.0` |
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
| 2015–2022 | No record found | [Unknown] |
| 2023 | Best run: 4 victims rescued, failed at obstacle R5, finish not reached | [Reported] by the 2023 README |
| 2024 | Regional qualifier: 3 of 5 victims rescued. The README names both R9 and R10 as the limit | [Reported] by the 2024 README |

The 2023 and 2024 numbers were not checked against official results.
