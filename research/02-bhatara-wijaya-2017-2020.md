# Bhatara Wijaya, fire fighting (2017–2020)

## Summary

Four years of a fire-fighting hexapod. The main program grew from year to year in the same project, `BW_2.17_Main_Controller_Ver.1.0`. The big changes are the move to Dynamixel servos and, later, stair climbing.

## Background

Contest: KRPAI. The READMEs of all four repositories are unfilled templates, so this page comes from code and folder names.

## Hardware

| Part | Detail | Evidence |
|---|---|---|
| Main controller | STM32F407VG | All four years |
| Sensor boards | STM32F103C8 for rangefinder (2019) and line tracer (2020) | `BW-research-2019/Rangefinder_SYSTEM`, `BW-research-2020/Tracer` |
| Legs, 2017 | PWM servo pulses computed from leg angles | `BW-research-2017/BW_2.17_Main_Controller_Ver.1.0` |
| Legs, 2018 onward | Dynamixel AX-12A | `BW-research-2018/SOFTWARE uK UTAMA NASIONAL` |
| Distance | PING, infrared proximity, bumper | Called from `main` |
| Rangefinder board (2019) | PING, Sharp infrared, UV reading | `BW-research-2019/Rangefinder_SYSTEM` |
| Fire | UVTron, flame sensor, extinguisher (BLDC fan in 2017) | Mission functions |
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

## Notes on unused code

Phoenix gait files appear from 2018, but no call to them from the rest of the program was found. The robot used the team's own movement functions.

## Results and remaining problems

**[Unknown]**.

## Sources

`BW-research-2017`, `BW-research-2018`, `BW-research-2019`, `BW-research-2020`, `local:KRPAI 2019`
