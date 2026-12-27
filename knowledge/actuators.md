# Actuators

| Actuator | Use | Era | Evidence |
|---|---|---|---|
| PWM hobby servos | Legs | 2017 [Verified]; 2015–2016 not confirmed | `BW-research-2017/BW_2.17_Main_Controller_Ver.1.0` |
| Dynamixel AX-12A | 18 leg joints | 2018 onward | `MEIRO-research-2024/BW_Library/bw_dynamixel_ax_12a.c` |
| Dynamixel XL-320 | Library present, not seen in use | 2016 onward | `YUME-research-2016` |
| Hiwonder HX-35HM | Two joints in the 2026 design | 2025–2026 | `ws:Test_Hiwonder_HX35HM_stmkecil`, `local:KRSRI 2026/Hiwonder Research` |
| Hiwonder LX-16A | Candidate to evaluate | 2024 plan | `ws:meiro_hexapod_2026` (driver present, not called) |
| MG90 | Small joints (gripper, camera) | 2026 | `test-new-kinematics-v1/Core/Src/servo_mg90s.c` |
| Fan (BLDC) | Extinguishing flames | Fire-fighting era | `BW-research-2017` |

## Notes on the Dynamixel bus

- AX-12A servos share one half-duplex serial line; each servo has an ID.
- Compliance slope, punch and maximum torque are set at start-up in the firmware.
- SyncWrite sends one packet for many servos and keeps legs in step.

The workspace also has tests with and without a separate direction pin (`ws:AX12A_Non_DirPin`).

## Open points

Which torque problems led to looking at Hiwonder servos is **[Unknown]**; the 2024 README only mentions "higher torque and feedback".
