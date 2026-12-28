# Roadmap: robodog

A robodog here means a quadruped with dog-like legs, built for dynamic movement. No such research was found; the 2017–2018 quadrupeds used hobby servos. **Everything on this page is a [Proposal].** Read the [quadruped roadmap](quadruped.md) first.

## Differences from a servo quadruped

| Area | Servo quadruped | Robodog |
|---|---|---|
| Actuators | Smart servos, position control | Geared brushless motors with torque control |
| Communication | Serial servo bus | CAN is common |
| Control | Planned foot positions | Balance and force control, hundreds of times per second |
| Sensing | Compass and tilt | Fast IMU, joint feedback, foot contact |
| Computing | Microcontroller + Jetson Nano | A stronger onboard computer may be needed |
| Cost and risk | Moderate | High: powerful motors and large batteries |

## What can be reused

Vision, datasets, mission ideas, documentation habits and simulation experience. Little of the low-level firmware.

## Steps

1. Study existing open-source designs and their licenses.
2. Simulate first.
3. Build and test a single motor joint, then one leg.
4. Add an emergency stop and battery protection **before** powering a full robot.
5. Decide on the full build only after the single-leg results and a budget.
