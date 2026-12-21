# Project NUEVO — Autonomous Manipulation Robot

**UCLA Mechanical & Aerospace Engineering · MAE 162E · Winter–Spring 2026**  
**Nima Elyasi | Hardware Systems Integration & Validation | Six-person capstone team**

![Actual robot during signal response, ingredient pickup and course traversal](assets/project-overview.jpg)

[**Watch the demo**](assets/robot-demo.mp4) · [**Original capstone presentation**](https://docs.google.com/presentation/d/1jdB4T4XE4xaxopDtcBzYr28kgXWBGsbE/edit) · [**CAD & fabrication files**](cad/) · [**Wiring & electronics**](hardware/) · [**Motor test data**](validation/open-loop-motor-test/) · [**Team source**](https://github.com/jkep-chun/Project-NUEVO)

## Project

A mobile robot designed to recognize course signals, navigate a constrained obstacle course, collect and stack mock burger ingredients using a custom compliant gripper, identify the target customer and execute the delivery sequence. The prototype integrated mechanical design, embedded controls, perception and autonomous mission sequencing in a physical robot.

| CAD | Built prototype |
|---|---|
| ![Original full robot CAD render](assets/engineering/robot-cad-assembly.png) | ![Actual assembled robot](assets/engineering/robot-prototype.jpg) |

## My contributions

My focus was **hardware systems integration and validation** across the mechanical, electrical and software interfaces.

- **Embedded communication:** Raspberry Pi–Arduino UART communication and serial command integration.
- **Sensors and actuators:** stepper and servo integration, limit-switch operation and debouncing, homing and contact feedback.
- **System bring-up:** wiring, subsystem integration, hardware debugging, troubleshooting and integrated robot testing.

The system design, CAD, control algorithms and software were collaborative team achievements. The source artifacts below are credited accordingly.

## Mechanical design & fabrication

| End effector CAD | Modular exploded assembly |
|---|---|
| ![Gear-linked compliant gripper](assets/engineering/end-effector-cad.png) | ![Modular three-body gripper design](assets/engineering/modular-gripper-exploded.png) |

The initial rotating spatula concept was sensitive to height and alignment. The team redesigned the end effector as a geared compliant claw mechanism with elastic-band contact, a larger servo, and limit-switch feedback. Modular printed bodies supported rapid iteration without reprinting the entire assembly.

- [Native SolidWorks CAD and STEP parts](cad/solidworks-6.2/)
- [Printable STL files and revisions](cad/print-stl/)
- [DXF fabrication files](cad/fabrication-dxf/)
- [Original mechanical drawings](cad/drawings/)
- [Full June 2 SolidWorks assembly archive](https://drive.google.com/file/d/13o-OQHrEFGMmbAq6Yq77uxzIGPmVnCvc/view) (105 MB; Drive access required)

## Electrical integration & embedded control

![Annotated original prototype wiring](assets/engineering/annotated-wiring.png)

The Raspberry Pi 5 and ROS 2 handled high-level mission sequencing and sensor processing. An Arduino Mega 2560 handled low-level actuator control and hardware feedback, communicating via UART/TLV. The lift and gripper used stepper and servo actuation with physical contact and homing/end-of-travel switches.

![Functional system architecture](assets/architecture.png)

| Subsystem | Implementation |
|---|---|
| Compute | Raspberry Pi 5, ROS 2, task-based FSM |
| Embedded | Arduino Mega 2560, UART/TLV serial bridge |
| Perception | Camera Module 3, RPLIDAR C1, filtered scans and AMCL |
| Drivetrain | Differential drive, PWM deadband compensation, PI velocity control and pure pursuit |
| Manipulator | NEMA 17 lead-screw lift, MG996R servo, compliant two-arm gripper |
| Power | 12 V, 3 Ah NiMH battery; nominal 36 Wh |

[Wiring and electronics documentation](hardware/) · [Original Arduino firmware](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/firmware) · [Original team board files](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/nuevo_board) · [ROS 2 workspace](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/ros2_ws)

## Testing and engineering iteration

![Measured open-loop velocity response for both motors at PWM 150](validation/open-loop-motor-test/velocity-response.png)

**Open-loop velocity test:** 790 recorded samples across two motor traces, at PWM 150 with a command step at 1.0 s. The traces show different responses under the documented command. The source velocity units were not recorded, so the graph uses the raw logged field. The team also documented drivetrain deadband compensation, PI retuning, and rounded waypoint paths.

| Pickup iteration | Navigation iteration |
|---|---|
| ![Compliant gripper prototype](assets/engineering/compliant-gripper-prototype.jpg) | ![Original team pure pursuit trajectory plot](assets/engineering/pure-pursuit-trajectory.jpg) |

[Raw motor CSVs and analysis](validation/open-loop-motor-test/) · [Validation evidence and limitations](docs/validation.md) · [Engineering case study](docs/engineering-case-study.md)

The demo is an edited compilation of actual recordings showing signal response, pickup, ramp traversal, course navigation and customer-zone approach. Timing and success rates are not inferred from accelerated excerpts.

## Original project materials

- [MAE 162E capstone presentation — 25 slides](https://docs.google.com/presentation/d/1jdB4T4XE4xaxopDtcBzYr28kgXWBGsbE/edit) (Drive access required)
- [Complete team source repository](https://github.com/jkep-chun/Project-NUEVO)
- [Mechanical CAD and drawing index](cad/)
- [Wiring diagram and electronics](hardware/)
- [Engineering case study](docs/engineering-case-study.md)
- [Validation and test evidence](docs/validation.md)
- [Demo edit log](docs/demo-edit-log.md)

**Team:** Aren Adamian, Inderpreet Singh, Jacob Chun, Alexander Kano, Devin VonTickner and Nima Elyasi. Built on the course-provided Project NUEVO platform. This personal portfolio preserves the original team's attribution; the complete team source code is linked rather than copied.
