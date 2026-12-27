# Mechanical

## Robot layout

Six legs with three joints each, plus a gripper. The 2024 proposal describes an aluminium and acrylic frame in three levels, with the user interface and Jetson Nano on top **[Reported]**.

## Design files

| Version | Location | Format |
|---|---|---|
| 2024 | `local:KRSRI 2024/Mekanik-20250502T025936Z-1-001/Mekanik` | Inventor, DWG, PDF |
| 2025 | `local:KRSRI 2025/Mekanik` | Leg images and a slimmer variant (17 cm wide) |
| MEIRO23 | `local:KRSRI 2026/Mekanik/MEIRO 23 VER` | Inventor parts, several gripper versions, STL |
| MEIRO23 | `local:KRSRI 2026/Mekanik/MEIRO SOLIDWORKS` | Assembly with collision models, STEP |
| Arena | `local:KRSRI 2026/Mekanik/Arena DAE`, `local:KRSRI 2026/Mekanik/Arena OBJ` | 2024 field meshes |

CAD files were listed, not opened or checked. Meshes used in simulation are in `MEIRO-gazebo-sim/meshes`.

## Research notes from 2024

From `local:KRSRI 2024/Riset/RnD Mechanic.docx` **[Reported]**:

| Item | Finding |
|---|---|
| Jetson mount | A smaller mount was found, but opening it for maintenance is hard |
| Camera | Mounted behind the gripper; height adjustment is still poor |
| Distance sensor mount | An upper mount was proposed; it needs a new third level |
| Feet | 3D-printed shoes with rubber pads still catch on the bump obstacle. CNC metal was an option if budget allowed |
| Gripper | Idea of two 3-DOF grippers, front and back, not built |
| Frame | A hinge on the top level cracked |
| Battery | The lower position makes servicing hard; a new body size may be needed |
