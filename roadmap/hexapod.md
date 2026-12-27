# Roadmap: hexapod

## Plans already written by the team

| Plan | Source |
|---|---|
| VL53L0X as main navigation sensor | 2024 README |
| Evaluate stronger smart servos | 2024 README |
| Correct inverse kinematics, redesign gait, retune PID | 2024 README |
| Distance estimation and victim posture classification | victim-detection-v2 README |
| Waypoint graph, local avoidance, safety stop | 2026 concept document |

Broader topics, such as AMO-FCACO, LiDAR and reinforcement learning, are in [research ideas](research-ideas.md).

## Suggested order **[Proposal]**

1. **Protect the work.** Put local-only firmware, boards, CAD and datasets into Git.
2. **One set of dimensions.** Measure the robot; update firmware and simulation model.
3. **Walk reliably.** Test the new tripod gait on the stand, then on flat floor.
4. **One firmware.** Join gait, sensors and communication in a single project.
5. **One protocol.** Choose UART or SPI, add a checksum, document it on both sides.
6. **Missions.** Obstacles, stairs, victim pick-up; keep a test log with success rates.
7. **Higher autonomy.** Waypoint graph on the Jetson.

Each step is done when it works repeatedly and is written down.
