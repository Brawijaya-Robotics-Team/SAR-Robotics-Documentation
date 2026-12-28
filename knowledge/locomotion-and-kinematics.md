# Locomotion and kinematics

## Terms

| Term | Meaning |
|---|---|
| Coxa, femur, tibia | The three leg segments, from body to foot |
| Forward / inverse kinematics (IK) | Joint angles → foot position / foot position → joint angles |
| Gait | Order in which legs lift and move |
| Tripod gait | Two groups of three legs take turns. Fast |
| Ripple gait | Legs move in an overlapping sequence. Smoother and slower |

## History

| Era | Method | Evidence |
|---|---|---|
| 2014 | GUPITA: first inverse kinematics found, 18 servos | `archive:2014 - PROJECT GUPITA & AFUZA/KRPAI BERKAKI 2014/KRPAI 2014/Program 2014/Servo/April/29/inv 2.c` |
| 2015–2017 | YUME and Bhatara Wijaya: the same `inv_kine` approach on STM32F4, angles converted to servo pulses | `YUME-research-2015/YUME_Main_Controller_Ver.2.0/YUME_Library/yume_hexapod_cmd.h`, `BW-research-2017/BW_2.17_Main_Controller_Ver.1.0` |
| 2017 | Quadruped version of the same code | `archive:2018 - PROJECT_/RISET/QUADRUPED` |
| 2018–2022 | Dynamixel movement functions with interpolation; fixed-distance moves (for example 4 cm forward) | `BW-research-2018/SOFTWARE uK UTAMA NASIONAL` |
| 2020 | Stair climbing | `BW-research-2020/Main Code` |
| 2023–2024 | Interpolated walking, turning, obstacle and climbing variants | `MEIRO-research-2024/BW_Library/bw_dynamixel_hexapod_cmd.c` |
| 2026 | New IK and gait module | `test-new-kinematics-v1/Core/Src/meiro_kinematic.c` |

## Measured results from an earlier hexapod **[Reported]**

A student thesis in the archive tested inverse kinematics on an STM32F4 hexapod with hobby servos and a gait that lifts two legs at a time:

| Commanded distance | Average error |
|---|---|
| 3 cm | 0.5 cm (16.7%) |
| 10 cm | 0.6 cm (6%) |
| 30 cm | 0.8 cm (2.7%) |

On a 244 cm straight run it drifted by 2.5° on average, and 2 of 6 runs failed because the robot walked too far sideways. The thesis blames missing position feedback, servo accuracy and the mechanics. Compare this with the [tilted walk](navigation.md#fuzzy-wall-following) reported later: drift without feedback is an old problem.

## The 2026 module **[Verified]**

- Inverse kinematics per leg, rotation matrices and body pose control.
- Tripod and ripple gaits with swing and stance paths.
- Forward, backward, sideways, turning and omnidirectional movement.
- Stair cycles, open loop and with IMU feedback.
- Synchronised write to all servos; a callback can stop a gait when a sensor triggers.
- Stated references: a Garuda journal paper on inverse and body kinematics, Oscar Liang's IK article, the Phoenix algorithm.

Tripod groups: A = front-left, middle-right, rear-left; B = front-right, middle-left, rear-right.

The test loop in `test-new-kinematics-v1/Core/Src/main.c` stands, marches in place, demonstrates body poses and walks forward and backward. No test results were recorded, so hardware performance is **[Unknown]**.

## Leg dimensions: two sources disagree

| Segment | Firmware (`test-new-kinematics-v1/Core/Inc/global_variables.h`) | Robot model (`MEIRO-gazebo-sim/docs/robot_specifications.md`) |
|---|---|---|
| Coxa | 22.5 mm | 22.53 mm |
| Femur | 50.0 mm | 46.985 mm |
| Tibia | 75.0 mm | about 47.76 mm |

Measure the real robot and correct the wrong one before trusting IK or simulation results. The tibia difference is large.

## Where to start

Read the header `test-new-kinematics-v1/Core/Inc/meiro_kinematic.h`, then try the motion in [simulation](simulation.md) before using hardware.
