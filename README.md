# Project NUEVO — Autonomous Manipulation Robot

UCLA MAE 162E Mechatronics Capstone | Winter–Spring 2026  
**Nima Elyasi — Hardware Systems Integration & Validation**

![Robot during the course](assets/project-overview.jpg)

[Demo video](assets/robot-demo.mp4) · [CAD files](cad/) · [Wiring](hardware/) · [Test data](validation/open-loop-motor-test/) · [Final presentation](https://docs.google.com/presentation/d/1jdB4T4XE4xaxopDtcBzYr28kgXWBGsbE/edit) · [Team code](https://github.com/jkep-chun/Project-NUEVO)

Our team of six built a mobile robot that responds to traffic signals, collects and stacks burger ingredients, navigates an obstacle course and identifies the designated customer for delivery.

| SolidWorks model | Built robot |
|---|---|
| ![Robot CAD model](assets/engineering/robot-cad-assembly.png) | ![Assembled prototype](assets/engineering/robot-prototype.jpg) |

## My work

I focused on integrating the robot's hardware with its software and testing it as a complete system.

- Raspberry Pi–Arduino communication over UART.
- Stepper and servo motor integration.
- Limit-switch integration, debouncing and homing.
- Electrical wiring, hardware debugging and subsystem testing.

## Mechanical design

| End effector | Exploded view |
|---|---|
| ![Gripper CAD](assets/engineering/end-effector-cad.png) | ![Modular gripper parts](assets/engineering/modular-gripper-exploded.png) |

We initially tried a rotating spatula to pick up ingredients. It was sensitive to alignment, so we switched to a compliant claw design using elastic bands and limit-switch feedback. The gripper uses two geared arms driven by one servo, with a lead-screw lift for vertical motion. Separating the printed parts made it easier to iterate.

[SolidWorks and STEP](cad/solidworks-6.2/) · [Printable STL files](cad/print-stl/) · [DXF files](cad/fabrication-dxf/) · [Drawings](cad/drawings/) · [Full June 2 assembly archive](https://drive.google.com/file/d/13o-OQHrEFGMmbAq6Yq77uxzIGPmVnCvc/view) (105 MB, Drive access required)

## Electrical and control systems

![Annotated wiring from our final report](assets/engineering/annotated-wiring.png)

We used a Raspberry Pi 5 running ROS 2 for perception, navigation and mission logic. An Arduino Mega handled motor commands and sensor feedback. The two communicated over UART using TLV messages.

![System architecture](assets/architecture.png)

| Hardware | Purpose |
|---|---|
| Raspberry Pi 5 / Arduino Mega 2560 | High-level autonomy / low-level control |
| RPLIDAR C1 / Pi Camera Module 3 | Localization, obstacle detection and vision |
| DC motors | Differential drive with PI velocity control |
| NEMA 17 / MG996R | Lead-screw lift and gripper |
| Limit switches | Homing and contact feedback |
| 12 V, 3 Ah NiMH battery | Power |

[Wiring diagram](hardware/) · [Firmware](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/firmware) · [Board design](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/nuevo_board) · [ROS 2 workspace](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/ros2_ws)

## Testing

![Open-loop motor response](validation/open-loop-motor-test/velocity-response.png)

We logged 790 samples across two open-loop motor tests with a PWM command of 150. The motors responded differently to the same command. The velocity units were not documented in the original CSVs, so the plot uses the recorded values. The team also worked on deadband compensation, PI tuning and smoothing the waypoint paths.

| Gripper testing | Pure pursuit navigation |
|---|---|
| ![Physical gripper prototype](assets/engineering/compliant-gripper-prototype.jpg) | ![Team trajectory plot](assets/engineering/pure-pursuit-trajectory.jpg) |

[Motor data and analysis](validation/open-loop-motor-test/) · [Validation notes](docs/validation.md) · [Engineering case study](docs/engineering-case-study.md)

The [demo](assets/robot-demo.mp4) contains edited excerpts of the robot during testing and competition, not a continuous timed run.

## Team

Aren Adamian, Inderpreet Singh, Jacob Chun, Alexander Kano, Devin VonTickner and Nima Elyasi.

This repository documents our team project and my contribution to hardware integration. The original code is maintained in [Project-NUEVO](https://github.com/jkep-chun/Project-NUEVO). The [final presentation](https://docs.google.com/presentation/d/1jdB4T4XE4xaxopDtcBzYr28kgXWBGsbE/edit) may require Drive access.
