# Bhatara Wijaya, fire fighting (2017–2020)

## Summary

Four years of a fire-fighting hexapod. The main program grew from year to year in the same project, `BW_2.17_Main_Controller_Ver.1.0`. The big changes are the move to Dynamixel servos and, later, stair climbing.

## Background

Contest: KRPAI. The READMEs of all four repositories are unfilled templates, so this page comes from code, folder names and, for 2017–2018, the [team archive](../INVENTORY.md#team-archive-20132018).

## Hardware

| Part | Detail | Evidence |
|---|---|---|
| Main controller | STM32F407VG | All four years |
| Sensor boards | STM32F103C8 for rangefinder (2019) and line tracer (2020) | `BW-research-2019/Rangefinder_SYSTEM`, `BW-research-2020/Tracer` |
| Legs, 2017 | PWM servo pulses computed from leg angles | `BW-research-2017/BW_2.17_Main_Controller_Ver.1.0` |
| Legs, 2018 | 18 Dynamixel AX-18A [Reported]; the code still uses the AX-12A library name but has AX-18 timing values | `archive:2018 - PROJECT_/KRPAI_UniversitasBrawijaya_BhataraWijaya.pptx`, `BW-research-2018/SOFTWARE uK UTAMA NASIONAL` |
| Legs, 2019 onward | Dynamixel AX-12A library | `BW-research-2019` |
| Distance | PING, infrared proximity, bumper | Called from `main` |
| Rangefinder board (2019) | PING, Sharp infrared, UV reading | `BW-research-2019/Rangefinder_SYSTEM` |
| Fire | UVTron, flame sensor, extinguisher (BLDC fan in 2017, water pump in 2018 [Reported]) | Mission functions |
| Heading | CMPS11 | Called from `main` |

```mermaid
flowchart LR
    R[Rangefinder board F103] -- UART --> M[Main controller F407]
    T[Line tracer board F103] -- UART --> M
    C[CMPS11 compass] --> M
    M --> L[Leg servos]
    M --> E[Extinguisher]
```

## Software by year

| Year | What changed |
|---|---|
| 2017 | Room algorithm `H_2017_Algorithm`, flame tracking with PID, extinguishing with fan |
| 2018 | Dynamixel movement and interpolation; "obstacle" handling such as furniture |
| 2019 | Inverse kinematics experiments, I²C LCD, EEPROM, VL53L0X library added |
| 2020 | Stair climbing (`BW_Climb_Stairs`), compass correction, PID tuning menu |

All **[Verified]** as code, except that the 2019 VL53L0X library was not seen being called from the main program.

Useful folders: `BW-research-2019/Inverse Kinematics`, `BW-research-2020/Main Code/2020.03 - 9 MARET - TANGGA CORONA` (the folder name means "9 March, stairs, corona").

## The 2018 robot **[Reported]**

From the team presentation: 230 × 245 × 260 mm, aluminium and acrylic, two 3-cell 2200 mAh batteries in parallel, five PING sensors, an infrared sensor for the "dog" obstacle, a line sensor and a UVTron. An STM32F407 ran the robot and an ATmega8 read the sensors.

The 2017–2018 software plan also listed RTOS, reading servo position and torque, and new inverse kinematics.

## Quadruped research (2017–2018)

The archive contains two four-legged experiments. See the [quadruped roadmap](../roadmap/quadruped.md#earlier-work-at-brt).

## Notes on unused code

Phoenix gait files appear from 2018, but no call to them from the rest of the program was found. The robot used the team's own movement functions.

## Results and remaining problems

Awards for 2017 and 2018 are in [achievements](../history/achievements.md). Results for 2019 and 2020 are **[Unknown]**.

The 2018 trial log (27 February to 22 June 2018) has 245 runs marked success and 90 marked fail, about 73%. **[Reported]** Frequent causes written next to failed runs:

- candle or "cat" obstacle hit, often with a faulty Sharp infrared reading;
- robot stuck or program stopped;
- wrong room or navigation, sometimes after a line sensor error;
- flame missed by the UV sensor, or hidden by furniture.

## Sources

`BW-research-2017`, `BW-research-2018`, `BW-research-2019`, `BW-research-2020`, `local:KRPAI 2019`, `archive:2017 - PROJECT BHATARA WIJAYA & TIRTAYASA`, `archive:2018 - PROJECT_/PERHITUNGAN SKOR TRIAL 2018.xlsx`
