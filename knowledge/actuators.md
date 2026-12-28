# Actuators

| Actuator | Use | Era | Evidence |
|---|---|---|---|
| DC motors with encoders | Wheels of ALTAMIS and ZHAFINA | 2015–2016 | [2015–2016 page](../research/01-yume-2015-2016.md#the-wheeled-robots) |
| PWM hobby servos | Legs | 2014–2017 | `archive:2014 - PROJECT GUPITA & AFUZA/KRPAI BERKAKI 2014/KRPAI 2014/Program 2014/Servo/April/29/inv 2.c`, `BW-research-2017/BW_2.17_Main_Controller_Ver.1.0` |
| Hitec HS-5685, HS-7945, HS-7965 | Tibia, femur, coxa in the 2017 torque sheet [Reported] | 2017 | `archive:2017 - PROJECT BHATARA WIJAYA & TIRTAYASA/PROJECT BHATARA WIJAYA/MECHANICAL` |
| Dynamixel AX-18A | 18 leg joints [Reported] | 2018 | `archive:2018 - PROJECT_/KRPAI_UniversitasBrawijaya_BhataraWijaya.pptx` |
| Dynamixel AX-12A | 18 leg joints | From the 2018 code onward | `MEIRO-research-2024/BW_Library/bw_dynamixel_ax_12a.c` |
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
