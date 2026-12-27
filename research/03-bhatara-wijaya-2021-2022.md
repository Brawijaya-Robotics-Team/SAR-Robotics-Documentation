# Bhatara Wijaya, SAR (2021–2022)

## Summary

The first SAR years. The fire-fighting program was carried over and new mission code was added. In 2022 the wall following was rewritten so that any side of the body can lead.

## Background

The contest became KRSRI around this time. Both READMEs are unfilled templates.

## Hardware

| Part | Detail |
|---|---|
| Main controller | STM32F407VG |
| Sensor boards | STM32F103C8: rangefinder V1.3 and tracer V1.4 (folder dates February 2021) |
| Servos | Dynamixel AX-12A |
| Sensors | CMPS11, PING, TCS3200; VL53L0X and Pixy camera libraries present |
| Gripper | Called from the 2022 main program |

## Software

- 2021 (`BW-research-2021/MAIN BOARD`): the main program still calls the 2017 room algorithm, stair climbing and flame functions. A file for a 2021 algorithm exists. **[Verified]**
- 2022 (`BW-research-2022/Main Controller - 19 Mei 2022`):
  - Wall following named by the leading side: front, back, left, right (`BW_FaceDepan_...`, `BW_FaceBelakang_...`, `BW_FaceKiri_...`, `BW_FaceKanan_...`), each with an obstacle variant. **[Verified]**
  - Gripper commands (`DynaGrip`) and a test menu for actuators and sensors. **[Verified]**

The Pixy camera library is present; whether a Pixy camera was mounted is **[Unknown]**.

## Changed since the previous era

The contest purpose moved from extinguishing flames to handling victims. Old flame functions remain in the code.

## Results and remaining problems

**[Unknown]**.

## Sources

`BW-research-2021`, `BW-research-2022`
