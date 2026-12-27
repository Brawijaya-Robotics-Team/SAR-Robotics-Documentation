# Roadmap: quadruped

No quadruped research was found in any source. Movement and kinematics of this robot type are a suggested starting point in [research ideas](research-ideas.md). **Everything on this page is a [Proposal].**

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
