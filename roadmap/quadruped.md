# Roadmap: quadruped

Movement and kinematics of this robot type are a suggested starting point in [research ideas](research-ideas.md). Apart from the next section, **everything on this page is a [Proposal].**

## Earlier work at BRT

The team already tried quadrupeds in 2017–2018. **[Verified]** as code; how well they walked is mostly **[Unknown]**.

| Experiment | Detail | Location |
|---|---|---|
| STM32F4 quadruped, August 2017 | Based on the YUME hexapod code with the middle legs switched off in the basic moves. Three joints per leg, inverse kinematics. The forward gait lifts diagonal leg pairs, like a trot | `archive:2018 - PROJECT_/RISET/QUADRUPED` |
| Arduino quadruped | Two joints per leg (coxa and tibia), eight servos, four ultrasonic sensors | `archive:2018 - PROJECT_/RISET/Quadruped 2DOF Arduino` |
| CAD | Drawings from June 2017 and 2018 | `archive:2018 - PROJECT_/MEKANIK/Quadruped2018.cdr` |

A comment in the STM32F4 code says that a 20 cm command moved the robot about 18 cm. Some functions still contain middle-leg calls. Read this code before writing a new gait, and ask the 2017–2018 members why the work stopped.

## What can be reused

| From the hexapod | Reuse |
|---|---|
| Three-joint leg inverse kinematics | High, with new dimensions and mounting angles |
| Vision pipeline and datasets | High |
| Board-to-board protocol | High |
| Distance and heading drivers | High |
| Simulation workflow | High, new model needed |
| Mission logic | Medium |
| Gaits | Low |

## What is new

- **Balance.** A hexapod keeps three feet down and stays stable. A quadruped that lifts one leg has only a small support triangle, so the body must shift before each step.
- **Gaits.** Start with a slow *crawl* (one leg at a time), then try a *trot* (diagonal pairs), which needs active balance.
- **Sensing and control rate.** Fast body-angle feedback and a steady control loop.
- **Actuators.** Four legs carry the load that six carried. Calculate joint torque first; AX-12A servos are likely to be too weak except for a small robot.
- **Power.** Recalculate current and battery for the new servos.

## Steps

1. Calculate torque and choose servos.
2. Simulate standing and crawling.
3. Build one leg and test it.
4. Build the robot; stand, shift weight, crawl.
5. Add IMU feedback, then trot.
