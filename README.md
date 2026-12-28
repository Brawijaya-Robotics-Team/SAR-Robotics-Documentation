# SAR Robotics Documentation

Knowledge base of the fire-fighting and rescue robots built by **Brawijaya Robotics Team (BRT)**, Universitas Brawijaya. It covers the work of the former fire-fighting and SAR division from 2012–2013 onward (GALENO, GUPITA, YUME, Bhatara Wijaya, MEIRO and others) and prepares the ground for future hexapod, quadruped and robodog research.

This repository contains documentation only. The source code stays in the original repositories, listed in [INVENTORY.md](INVENTORY.md).

## Background

| Name | Meaning | Note |
|---|---|---|
| KRPAI | *Kontes Robot Pemadam Api Indonesia* (Indonesian Fire-Fighting Robot Contest) | Former competition name |
| KRSRI | *Kontes Robot SAR Indonesia* (Indonesian Search and Rescue Robot Contest) | Name since about 2020–2021 |

The task stayed similar: an autonomous robot on a rescue mission. KRPAI had a wheeled and a legged division, and the early team built both types. Most of this documentation is about the legged robots. BRT used to have separate divisions (KRAI, KRSRI, KRSTI, KRSBI, KRTMI). They are being merged, and SAR research is no longer limited to one contest or to hexapods.

## Where to start (new members)

1. [Timeline](history/timeline.md) and [achievements](history/achievements.md): what happened and when.
2. [Latest work, 2025–2026](research/05-meiro-2025-2026.md): the current state.
3. [Lessons learned](lessons-learned/README.md): mistakes you do not need to repeat.
4. [Locomotion and kinematics](knowledge/locomotion-and-kinematics.md): how the robot walks.
5. [Open questions](OPEN-QUESTIONS.md): what nobody has written down yet.

## Contents

| Folder | Content |
|---|---|
| [history/](history/) | [Timeline](history/timeline.md), [achievements](history/achievements.md) |
| [research/](research/) | One page per era, from [2012–2014](research/00-early-robots-2012-2014.md) to [2025–2026](research/05-meiro-2025-2026.md) |
| [knowledge/](knowledge/) | [Locomotion](knowledge/locomotion-and-kinematics.md), [actuators](knowledge/actuators.md), [sensors](knowledge/sensors.md), [electronics](knowledge/electronics.md), [mechanical](knowledge/mechanical.md), [vision](knowledge/vision.md), [navigation](knowledge/navigation.md), [communication](knowledge/communication.md), [simulation](knowledge/simulation.md) |
| [lessons-learned/](lessons-learned/README.md) | Problems, causes, status |
| [roadmap/](roadmap/) | [Research ideas](roadmap/research-ideas.md), [hexapod](roadmap/hexapod.md), [quadruped](roadmap/quadruped.md), [robodog](roadmap/robodog.md) |
| [templates/](templates/research-documentation-template.md) | Template for new research |

## How to read the labels

| Label | Meaning |
|---|---|
| **[Verified]** | Seen directly in code or a design file. A path is given. |
| **[Reported]** | Written in a README, report or proposal, but not confirmed from code. |
| **[Unknown]** | No source found. |
| **[Proposal]** | A suggestion made while writing this documentation, not a past decision. |

Source paths are written like this:

| Form | Location |
|---|---|
| `repo-name/path` | Repository in the `MEIRO-MAZE` GitHub organization |
| `local:folder/path` | Team working folder that is not a `MEIRO-MAZE` repository |
| `ws:folder/path` | STM32CubeIDE workspace folder |
| `archive:folder/path` | Team archive of 2013–2018, not on GitHub. See [inventory](INVENTORY.md#team-archive-20132018) |

"Verified" means the code exists and says so. It does **not** mean the robot was tested with it.
