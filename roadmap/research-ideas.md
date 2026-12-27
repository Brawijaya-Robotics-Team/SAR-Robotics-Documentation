# Research ideas

Ideas that can be tried next. None of them is mandatory and there is **no timeline**. The list was proposed by a team member in December 2026 **[Reported]**; the notes under each idea were added while writing this documentation **[Proposal]**.

The suggested starting point is **movement and kinematics** of new robot types. The other ideas can follow in any order.

| Idea | Main thing needed first |
|---|---|
| [Quadruped and robodog movement, kinematics](#movement-and-kinematics) | Joint torque calculation and a simulation model |
| [Navigation with AMO-FCACO and other methods](#navigation) | A fast, trustworthy simulator |
| [2D or 3D LiDAR on legged robots](#lidar) | Payload, power and computer check |
| [Reinforcement learning and other AI methods](#reinforcement-learning-and-ai) | Accurate robot model and a training computer |
| [Vision](#vision) | Labelled data and a test set |
| [Depth camera](#depth-camera) | A camera that suits short range |
| [LLM and vision-language models](#llm-and-vision-language-models) | A stronger computer and a clear use |
| [Other rescue topics](#other-rescue-topics) | Depends on the topic |
| [Simulation tools](#simulation-tools) | Choosing one tool per purpose |

## Movement and kinematics

Start with inverse kinematics of one leg, then standing, then a slow gait. Details are in the [quadruped](quadruped.md) and [robodog](robodog.md) roadmaps. The same work also helps the hexapod, whose [leg dimensions still disagree between sources](../knowledge/locomotion-and-kinematics.md#leg-dimensions-two-sources-disagree).

## Navigation

### AMO-FCACO fuzzy wall following

Reference: C.-F. Juang, Y.-H. Jhan, Y.-M. Chen and C.-M. Hsu, "Evolutionary Wall-Following Hexapod Robot Using Advanced Multiobjective Continuous Ant Colony Optimized Fuzzy Controller", *IEEE Transactions on Cognitive and Developmental Systems*, 10(3), 585–594, 2018. [doi:10.1109/TCDS.2017.2681181](https://doi.org/10.1109/TCDS.2017.2681181). The PDF is copyrighted, so it is not stored in this repository.

AMO-FCACO means *advanced multi-objective front-guided continuous ant colony optimization*. In short, a fuzzy controller reads four distance sensors and sets the leg swing angles, which changes both speed and heading. The optimizer learns the fuzzy rules in simulation, balancing two goals: keep the right distance to the wall, and walk fast. The result is a set of controllers with different trade-offs to choose from.

| | Paper | MEIRO hexapod |
|---|---|---|
| Joints per leg | 2 (12 motors) | 3 (18 servos) |
| Distance sensors | 4 infrared, left front only | VL53L0X around the body (planned) |
| Simulator | Webots | Gazebo and PyBullet models exist |
| Controller | Runs on a 25 MHz microcontroller | STM32F411 is faster |

What to watch when adapting it:

- The paper reports that its controller fails in **narrow alleys**, because it only senses one side. Use sensors on both sides for the rescue arena.
- The paper tests on flat ground.
- Training needs about 4,000 simulated runs, so the simulator must be fast, repeatable and match the real robot.
- Compare against the current PID wall following with the same two measures: distance error and speed.

The team's earlier hand-written fuzzy code is described in [navigation](../knowledge/navigation.md#fuzzy-wall-following). AMO-FCACO tunes the rules automatically, but it does not fix problems in the gait, servo calibration or sensors.

### Other methods to compare

- Other optimizers for the same fuzzy controller, such as PSO or NSGA-II (both are compared in the paper).
- VFH+ or DWA for local obstacle avoidance, with a waypoint graph for the mission (see the [2026 concept](../knowledge/navigation.md#planned-2026-concept-not-built)).

## LiDAR

| Question | Why it matters |
|---|---|
| 2D or 3D? | 3D sees height and obstacles but costs more and needs more computing |
| Body tilt | A walking robot tilts, so a 2D scan plane moves; use the IMU to correct it |
| Weight and power | Recalculate servo load and the supply for the computer and sensor |
| Contest rules | Check whether LiDAR is allowed |

A LiDAR gives far more points than a ring of distance sensors, so mapping and localisation become worth testing.

## Reinforcement learning and AI

Possible topics: learned walking and recovery, terrain classification, better victim detection, learned navigation.

- Train in simulation first. Transfer to the real robot needs a model with measured mass, size and servo behaviour.
- AX-12A servos are position controlled and give limited feedback, which limits what a learned policy can do.
- Training needs a computer with a suitable GPU. The robot computer only needs to run the trained model.

## Vision

Proposed by a team member. It builds directly on the [existing victim detection](../knowledge/vision.md).

| Topic | What to measure |
|---|---|
| Compare detection models on the robot computer, with TensorRT or quantization | Frames per second and accuracy |
| Victim distance and posture estimation (already planned in victim-detection-v2) | Distance error, classification accuracy |
| Segmentation of floor, stairs, obstacles and safety zone | Accuracy and speed |
| Synthetic training images from the simulator | Gain over real images only |
| Robustness to lighting and motion blur while walking | Accuracy per condition |

## Depth camera

Proposed by a team member. A depth camera gives distance for each pixel. Common families are stereo cameras (such as RealSense or OAK-D) and time-of-flight cameras.

| Method | Use |
|---|---|
| Detection box plus depth | Distance and position of a victim |
| Ground plane fitting (RANSAC) on the point cloud | Find obstacles, steps and holes |
| Height map (2.5D elevation map) | Choose where to place each foot |
| Visual-inertial odometry, RGB-D SLAM (such as RTAB-Map) | Localisation and mapping |
| Learned locomotion with depth input | Walking over terrain the robot can see |

Before buying, check the **minimum range** (the arena is small), weight, power, and software support for the robot computer.

## LLM and vision-language models

Proposed by a team member. A language model suits **high-level** decisions, not leg control or safety stops.

| Possible use | Note |
|---|---|
| Turn an operator command into a mission plan | Limit it to a fixed list of robot actions and check every output |
| Describe the scene and report on victims | Vision-language model |
| Help the operator during teleoperation | Can run on the operator's computer |

A Jetson Nano is too limited for a useful language model. A Jetson Orin can run small quantized models, or the model can run on another computer over a network. Check the contest rules on wireless links and remote computing first.

## Other rescue topics

Added while writing this documentation **[Proposal]**.

| Topic | Why it helps rescue |
|---|---|
| Thermal camera | Find warm victims in smoke or darkness |
| Sound source localisation with microphones | Find victims who call out of sight |
| Foot contact sensing and terrain-adaptive gait | Steadier walking on rubble |
| Fault-tolerant gait | Keep walking when a servo or leg fails |
| Fall detection and self-recovery | No human can reach the robot |
| Teleoperation with assisted autonomy | Real rescue work often has an operator |

## Simulation tools

| Tool | Good for | Note |
|---|---|---|
| Gazebo | ROS 2 integration | A MEIRO model already exists |
| PyBullet | Quick kinematics and gait tests | A MEIRO model already exists |
| Webots | Reproducing the AMO-FCACO paper | Used by the paper |
| MuJoCo | Contact-rich locomotion and learning | Light enough to start on a normal computer |
| Isaac Sim / Isaac Lab | Large parallel reinforcement learning | Needs a strong NVIDIA RTX GPU; [Isaac Sim 6.0 lists an RTX 4080 with 16 GB as the minimum](https://docs.isaacsim.omniverse.nvidia.com/6.0.0/installation/requirements.html) |
| LeRobot | Robot learning: datasets, policies, hardware interfaces | A [library](https://github.com/huggingface/lerobot), not a physics simulator |

Before trusting any simulation, fix the [known model problems](../knowledge/simulation.md#check-before-trusting-results).

## Computer limits

The Jetson Nano software stops at JetPack 4.6 (Ubuntu 18.04). Newer tools such as ROS 2 Humble do not run on it directly. Check which computer the next robot uses before planning LiDAR or AI work (see [open question 20](../OPEN-QUESTIONS.md)).
