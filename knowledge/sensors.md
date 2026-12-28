# Sensors

| Sensor | Measures | Era | Where to look |
|---|---|---|---|
| PING ultrasonic (later "Laser PING") | Distance | 2013–2024 | `MEIRO-research-2024/BW_Library/bw_ping_receiver.c` |
| Sharp infrared | Distance | 2019, 2023 sensor boards | `BW-research-2019/Rangefinder_SYSTEM` |
| Infrared proximity | Nearby obstacle | 2015–2020 | `YUME-research-2015` |
| Bumper | Contact | 2016–2021 | `BW-research-2017` |
| VL53L0X | Time-of-flight distance | 2023 board; 2025–2026 arrays | `MEIRO-research-2023/Tracer Gripper Maze Ver2`, `test-VL53L0X` |
| CMPS11 | Compass heading | 2016–2024 | `MEIRO-research-2024/BW_Library/bw_cmps11.c` |
| CMPS12 | Heading, pitch, roll | 2025–2026 | `test-CMPS12` |
| ICM-20948 | Motion sensor | 2026 test | `ws:Test_ICM20948_try1` |
| TCS3200 | Colour (floor, lines, victims) | 2015–2026 | `MEIRO-research-2023/Tracer Gripper Maze Ver2` |
| TPA81 thermal array on a servo | Flame direction | 2015–2016 wheeled robots | [2015–2016 page](../research/01-yume-2015-2016.md#the-wheeled-robots) |
| UVTron, flame sensor | Flame | Fire-fighting era | `YUME-research-2016` |
| Sound activation | Start signal | Fire-fighting era | `YUME-research-2015` |
| Camera | Victim detection | 2024 onward | [Vision](vision.md) |

## Practical notes

**Several VL53L0X on one bus.** All start with the same I²C address. Two solutions were tried: change addresses one by one using the XSHUT pin (`test-VL53L0X`), or use a TCA9548A multiplexer (`local:KRSRI 2026/Software/JETSON/Test VL53L0X Jetson`, which includes a wiring guide).

**CMPS12.** It can be read over I²C (`test-CMPS12`) or serial (`local:KRSRI 2026/Software/JETSON/Test CMPS12 Jetson`). The test program also compares the sensor's filtered pitch and roll with a complementary filter.

**Sparse distance data.** The 2026 concept notes that about eight ranges at 5–12 Hz leave wide blind angles. This limits mapping; see [navigation](navigation.md).
