# Navigation and mission logic

## What was used

The robot follows a **scripted mission**: a fixed sequence of actions for a known arena.

| Technique | Meaning | Since | Evidence |
|---|---|---|---|
| Fuzzy wall following | Steering from fuzzy rules on wall distance | 2012 | `archive:2013 - PROJECT GALENA & GALENO/KRPAI 2013/Program/MK Utama/04 Desember 2012/fuzzy.c` |
| Topological map | Move between named points with `node2node` | 2012 | `archive:2013 - PROJECT GALENA & GALENO/KRPAI 2013/Program/MK Utama/04 Desember 2012` |
| Wall following with PID | Keep a set distance to a wall | 2014 | `archive:2014 - PROJECT GUPITA & AFUZA/KRPAI BERKAKI 2014/Robot/Software/pid.txt` |
| Room-to-room functions | One function per route | 2016 | `YUME-research-2016` |
| Line and carpet following | Use floor colour | 2015 | `BW-research-2017` |
| Step counting | Move until a counter is reached | 2017 | `MEIRO-research-2024/BW_Library` |
| Compass correction | Turn to a saved heading | 2020 | `BW-research-2020/Main Code` |
| Any-side wall following | Walk with front, back, left or right leading | 2022 | `BW-research-2022/Main Controller - 19 Mei 2022` |
| Mission steps | Home → victim → safety zone → finish | 2023 | `MEIRO-research-2023/Main Controller Maze` |

Strength: predictable and runs on a microcontroller. Weakness: tied to one arena layout, needs retuning when rules change.

## Fuzzy wall following

Fuzzy control is not new here: the 2012–2014 AVR robots GALENO, RENATO and AFUZA already had it, with their own membership functions. See the [early robots](../research/00-early-robots-2012-2014.md).

The team later tried fuzzy and fuzzy-PID control on the hexapod. The robot still walked somewhat tilted at times **[Reported]** by a team member. Which code version was tested is **[Unknown]**.

In the stored hexapod code **[Verified]**:

| Snapshot | Functions | Called? |
|---|---|---|
| 2019–2021 | `Fuzzy_Follow_kanan` and `Fuzzy_Follow_kiri` in `bw_pid_controller.c` | Calls are commented out |
| 2022–2024 | Same functions | No calls |
| 2026 (`ws:meiro_hexapod_2026/Core/Src/pid_controller.c`) | `Fuzzy_Follow_Kanan` and `Fuzzy_Follow_Kiri`, using VL53L0X | No calls yet |

No fuzzy-tuned PID was found.

Check these before reusing the code (read from the source, not tested):

- **2019–2024:** the "large error" block clears `ERROR_DATA[2]` (medium) where it should clear `ERROR_DATA[4]` (large). The medium membership is lost and the large one can keep an old value. The 2026 version is corrected.
- **2019–2026:** the "small error" membership rises as the error grows, then restarts from zero, instead of falling. The output does not change smoothly.
- **2026:** one line in `Fuzzy_Follow_Kanan` uses `error_data[2]` in lower case. No such variable was found, so this file is expected not to compile.

A tilted walk can also come from gait timing, servo offsets or heading feedback, so test those separately. A newer approach is described in [research ideas](../roadmap/research-ideas.md#amo-fcaco-fuzzy-wall-following).

## Planned (2026 concept, not built)

From `local:KRSRI 2026/Software/ROS-JetsonNano/MEIRO_JETSON_CONCEPT.md`:

- A **waypoint graph** (places and allowed moves) with a state machine for decisions.
- Local obstacle avoidance with VFH+ or a careful DWA, fed by a laser-scan made from the distance sensors.
- A separate safety stop.
- Full SLAM (building a map while moving) is **not** recommended as the backbone: few range points, no wheel odometry, drift.

Planned ROS nodes are listed there; only the compass node exists (`local:KRSRI 2026/Software/ROS-JetsonNano/hexapod_navigation`).

The 2023 README claims VFH navigation with an occupancy grid. No such code was found, so treat VFH as **not yet implemented**.
