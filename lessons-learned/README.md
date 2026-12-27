# Lessons learned

## Robot problems

"Status" is what the sources show, not a new test.

| Problem | Cause | What was tried | Status | Source |
|---|---|---|---|---|
| Jetson Nano supply unstable, sometimes switched off | Fed straight from an XL step-down module without extra capacitor | 2025: capacitors and four regulators planned; 2026: L7805 | Not confirmed solved, see [power history](../knowledge/electronics.md#jetson-nano-supply-history) | Team member |
| Walks somewhat tilted with fuzzy or fuzzy-PID control | Unknown | – | Open, see [fuzzy code notes](../knowledge/navigation.md#fuzzy-wall-following) | Team member |
| Feet catch on the bump obstacle | Foot shape | 3D-printed shoes with rubber pads | Not solved | 2024 mechanical notes |
| Gripper failed during competition | Damaged rubber part in the gripper gear | Replacement needed | Affected the result | 2024 mechanical notes |
| Slipping when going down stairs | Unknown | – | 2 of 5 runs slipped | 2023 README |
| Inaccurate foot positions | Inverse kinematics equations | New module written in 2026 | Not yet proven on the robot | 2024 README |
| Unsteady motion on rough ground | Foot path, gait, PID gains | Redesign planned | Open | 2024 README |
| Hard to service Jetson and battery | Mount and body layout | Smaller Jetson mount | Open | 2024 mechanical notes |
| Cracked top-level hinge | Unknown | New design drawn, not printed | Open | 2024 mechanical notes |

## Documentation and code problems

| Problem | Example | What to do |
|---|---|---|
| Templates never filled in | All READMEs from 2015 to 2022 | Write the README while the work is fresh |
| README describes things the code does not have | VFH navigation (2023); COBS + CRC-8 (serial link) | Link every claim to a file |
| README and files disagree | YOLOv5n vs YOLOv8n; R9 vs R10 | Update the README with the code |
| Missing files and links | `regional.onnx`; rulebook links to a `docs/` folder that does not exist | Test the steps on a clean clone |
| Old features carried along | Fire-fighting and Phoenix code years after use | Delete unused code; Git keeps history |
| Versions kept as copied folders | Dated folder names | Use commits, tags and branches |
| Work only on one computer | 2026 firmware, boards, CAD, datasets | Push early and often |

## Habits for new research

1. Use the [template](../templates/research-documentation-template.md).
2. Record every competition result, including failures and their cause.
3. Keep one place for dimensions (firmware, CAD and simulation must agree).
4. Keep passwords, keys and personal data out of repositories.
