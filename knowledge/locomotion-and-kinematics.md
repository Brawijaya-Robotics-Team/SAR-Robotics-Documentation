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
| 2015–2017 | Static gait functions; in 2017 leg angles are converted to servo pulses | `BW-research-2017/BW_2.17_Main_Controller_Ver.1.0` |
| 2018–2022 | Dynamixel movement functions with interpolation; fixed-distance moves (for example 4 cm forward) | `BW-research-2018/SOFTWARE uK UTAMA NASIONAL` |
| 2020 | Stair climbing | `BW-research-2020/Main Code` |
| 2023–2024 | Interpolated walking, turning, obstacle and climbing variants | `MEIRO-research-2024/BW_Library/bw_dynamixel_hexapod_cmd.c` |
| 2026 | New IK and gait module | `test-new-kinematics-v1/Core/Src/meiro_kinematic.c` |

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
