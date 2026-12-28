# Early robots: GALENO to GUPITA (2012–2014)

## Summary

The oldest work in the team archive. These fire-fighting robots used AVR microcontrollers, fuzzy or PID wall following, and a map of named points in the arena. The folder starts in 2013, but the oldest code header is dated 28 February 2012.

This work was never uploaded to `MEIRO-MAZE`. It exists only in the [team archive](../INVENTORY.md#team-archive-20132018).

## Background

KRPAI had a wheeled division (*Beroda*) and a legged division (*Berkaki*). Robots had to find a candle in a model house and put it out. The 2013 rules limited wheeled robots to 31 × 31 × 27 cm and legged robots to 46 × 31 × 27 cm.

## Robots

| Robot | Season | Type | Main chip | Evidence |
|---|---|---|---|---|
| GALENA | 2013 folder name | [Unknown] | [Unknown] | The name appears only in the folder title |
| GALENO | 2012 | Wheeled (inferred) | ATmega32 | `archive:2013 - PROJECT GALENA & GALENO/KRPAI 2013/Program/MK Utama/04 Desember 2012` |
| RENATO | 2013 regional | Wheeled (inferred) | ATmega128 version from March 2013 | `archive:2013 - PROJECT GALENA & GALENO/KRPAI 2013/Regional (Bismillah)/Software` |
| AFUZA | 2014 | Wheeled (inferred) | ATmega128 | `archive:2013 - PROJECT GALENA & GALENO/KRPAI 2013/April 20 2014` |
| GUPITA | 2014 | Legged, six legs [Verified] | ATmega128 | `archive:2014 - PROJECT GUPITA & AFUZA/KRPAI BERKAKI 2014/KRPAI 2014` |

"Inferred" means that the code turns by wheel encoder counts and drives left and right motors, but no document names the division.

The April 2014 AFUZA code is stored inside the 2013 folder.

## Hardware **[Verified]** from code and board files

- Separate controllers for the main program, PING ultrasonic sensors, line tracer and motors, linked by SPI or UART.
- The 2013 motor controller is an ATmega8 that sends direction, brake and start signals to motor drivers.
- Flame search with a UV sensor and a thermal sensor moved by a servo (`get_UV`, `tpa_servo`).

## Software **[Verified]**

- **Fuzzy wall following** from 2012, with triangle, trapezium and grade membership functions.
- **Topological map.** Rooms and corridor points have names (RA to RG, C1 to C3, T1 to T3), and `node2node` moves the robot between them.
- **Start detection.** The robot compares wall distances to work out where it was placed.
- **PID wall following** in the 2014 legged code (`PID_FOLLOW_KANAN`, `PID_FOLLOW_KIRI`).

## GUPITA leg control **[Verified]**

File: `archive:2014 - PROJECT GUPITA & AFUZA/KRPAI BERKAKI 2014/KRPAI 2014/Program 2014/Servo/April/29/inv 2.c`

- 18 servos: six legs with three joints each, driven by timer interrupts.
- Inverse kinematics (`inv_kine`) with link constants 6.5, 11.5 and 2 cm.
- Moves: forward, backward, turn, sidestep, diagonal, curve.
- The main controller sends the servo controller a movement number (`send_srv`).

This is the oldest inverse kinematics found. YUME and the 2017 Bhatara Wijaya code use the same function name and the same three constants (`la`, `lb`, `lj`) with other values.

## Results and remaining problems

- Awards are listed in [achievements](../history/achievements.md).
- Developer notes in the AFUZA code say that following turned too sharply and sometimes made the robot spin, that some routes were weak, and that leaving rooms and extinguishing were still untested. **[Reported]**

## Sources

`archive:2013 - PROJECT GALENA & GALENO`, `archive:2014 - PROJECT GUPITA & AFUZA`
