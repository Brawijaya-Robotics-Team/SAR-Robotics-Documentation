# Simulation

| Tool | Content | Location |
|---|---|---|
| ROS 2 Humble, RViz2, Gazebo | URDF/XACRO model of MEIRO23 (18 joints), meshes, worlds, launch files | `MEIRO-gazebo-sim` |
| PyBullet (Ubuntu 22.04) | Scripts that load the model and test kinematics; beginner guide in Indonesian | `MEIRO-PyBullet-sim` |

Start with `MEIRO-gazebo-sim/QUICKSTART.md`, or `MEIRO-PyBullet-sim/PYBULLET_BEGINNER_GUIDE_MEIRO23.md`. Neither was run while writing this page.

## Check before trusting results

| Issue | Detail |
|---|---|
| Joint effort limit | The model allows 15 N·m. An AX-12A is rated at about 1.5 N·m, so the simulated robot can be far stronger than the real one (check the datasheet for your voltage) |
| Leg lengths | Differ from the firmware, see [kinematics](locomotion-and-kinematics.md#leg-dimensions-two-sources-disagree) |
| Mass | Model estimates: about 0.86 kg body; verify by weighing |
| ROS versions | Simulation uses ROS 2 Humble; the Jetson Nano concept uses ROS 1 Melodic. Code does not move between them without porting |
