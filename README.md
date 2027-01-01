# OrchiCyb KINETIC

**Manipulation Lab — recorded simulation and joint-state replay.**

[Project page](https://www.orchicyb.com/projects/kinetic-panda) · [OrchiCyb](https://www.orchicyb.com/) · [Collaboration](https://www.orchicyb.com/collaboration)

**Status:** Public research prototype

<img width="1401" height="785" alt="Zrzut ekranu 2027-01-1 o 16 22 24" src="https://github.com/user-attachments/assets/1a21e556-7392-420f-b99d-4779d3ec1211" />

*Offline replay with Joint 2 command and simulated position comparison. Public interface capture, 1 January 2027.*

## Overview

KINETIC makes commanded and observed robotic motion inspectable. It is a browser-based research workbench built around a recorded Franka Panda simulation.

Unlike a live digital twin, the workbench replays an existing physics recording. Its purpose is to examine how a simulated machine follows a reference trajectory and how its motion is represented by recorded data.

## Research question

How closely does simulated joint motion follow its reference actuator targets for a selected model and trajectory?

## Method

The underlying recording was computed using MuJoCo. It contains positions, velocities, actuator reference values and geometry transformations. The browser synchronises replay time and the selected joint's telemetry.

<img width="1392" height="779" alt="Zrzut ekranu 2027-01-1 o 16 24 15" src="https://github.com/user-attachments/assets/7fc0d2b3-bbf4-4c61-b3b4-45464dbeae93" />

<img width="431" height="660" alt="Zrzut ekranu 2027-01-1 o 16 30 23" src="https://github.com/user-attachments/assets/263ea2a6-4f1f-44c1-88cd-f24399692bec" />

| Recording parameter | Displayed value |
|---|---:|
| Reference machine | Franka Panda |
| Simulation engine | MuJoCo 4.1.0 |
| Recorded samples | 161 |
| Simulated duration | 8 s |
| Joint channels | 7 |

The command and position traces remain distinct. The interface provides replay controls, joint selection, reference comparison, velocity, tracking error and CSV export.

## Example observation

The captured Joint 2 channel displays a run RMSE of 0.0077 rad. This is a result for the displayed simulation recording and not an independent hardware accuracy benchmark.

<img width="1259" height="706" alt="Zrzut ekranu 2027-01-1 o 16 31 48" src="https://github.com/user-attachments/assets/04e88e93-9f4c-4198-b187-13deb84d7681" />


## Try it

Select a joint, start or scrub the replay and compare the reference and observed position traces. Export the joint evidence if available. Use [OBSERVER](https://www.orchicyb.com/projects/observer-panda) for residual analysis or [SYNAPSE](https://www.orchicyb.com/projects/synapse-panda) for decision rules.

## Limitations

This version does not calculate new physics in the browser or connect to a physical robot. Results are specific to the model, recording and trajectory. Simulator-reported contacts are not a physical safety assessment. In the capture environment WebGL was unavailable, so the geometry panel shows the fallback while telemetry remains visible.

## Repository scope

This repository presents the project through public research documentation. It does not distribute the full OrchiCyb platform, commercial product designs, private firmware or production systems. Third-party assets and datasets retain their respective terms. See [model credits and licences](https://www.orchicyb.com/model-credits) where applicable.

---

OrchiCyb · Independent robotics studio
