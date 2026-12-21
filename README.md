# Project NUEVO — Autonomous Manipulation Robot

**UCLA Mechanical & Aerospace Engineering · MAE 162E capstone · Winter–Spring 2026**  
**Nima Elyasi | Hardware Systems Integration & Validation | Six-person team**

![Actual prototype at the starting area, ingredient station and ramp](assets/project-overview.jpg)

[Watch the demonstration (MP4)](assets/robot-demo.mp4) · [Capstone presentation](https://docs.google.com/presentation/d/1jdB4T4XE4xaxopDtcBzYr28kgXWBGsbE/edit?slide=id.p1#slide=id.p1) · [Engineering case study](docs/engineering-case-study.md) · [Validation and evidence](docs/validation.md) · [Team source code](https://github.com/jkep-chun/Project-NUEVO)

## Original engineering artifacts

| Artifact | Source |
|---|---|
| Capstone presentation | [Google Slides](https://docs.google.com/presentation/d/1jdB4T4XE4xaxopDtcBzYr28kgXWBGsbE/edit?slide=id.p1#slide=id.p1) (sharing permissions may apply) |
| Mechanical & board CAD | [Original STEP board assembly, 65.7 MB](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/mechanical/NUEVO%20baord/NEUVO_Board_Assembly.step) · [CAD directory](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/mechanical) |
| Electronics | [Team board design files](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/nuevo_board) |
| Embedded firmware | [Arduino firmware](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/firmware) |
| Autonomy & controls | [ROS 2 workspace](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/ros2_ws) |

Original team artifacts remain credited to the collaborative Project NUEVO repository.

## The engineering challenge

Design and integrate a mobile robot that recognizes course signals, collects and stacks mock burger ingredients, traverses a constrained obstacle course, identifies a target customer and delivers the assembled stack. The challenge combines mechanical design, embedded control, sensor integration, perception and autonomous task sequencing.

Our prototype used a Raspberry Pi 5 and ROS 2 for mission-level decisions and an Arduino Mega 2560 for low-level hardware control. A lead-screw lift and compliant servo-actuated gripper handled ingredients while a differential-drive platform negotiated the course.

## My focus

My contribution centered on hardware systems integration and verification in the six-person team. I worked at the interface between the mechanical, electrical and software subsystems:

- **Embedded interfaces:** Raspberry Pi–Arduino communication over UART and serial command integration.
- **Actuation and feedback:** stepper and servo integration, limit-switch operation and debouncing, and homing sequences.
- **System bring-up and validation:** electrical wiring, hardware debugging, subsystem integration and troubleshooting during integrated testing.

The full robot design, controls and autonomy implementation were collaborative team work.

## How the system works

![Logical system architecture: sensors and ROS 2 on Raspberry Pi, UART bridge, Arduino and actuators](assets/architecture.png)

| Subsystem | Implementation |
|---|---|
| High-level compute | Raspberry Pi 5, ROS 2, task-based finite state machine |
| Perception & localization | Camera Module 3, RPLIDAR C1, filtered scans, AMCL |
| Embedded control | Arduino Mega 2560; UART with type-length-value (TLV) messages |
| Mobility | Differential drive, PWM deadband compensation, velocity control, pure pursuit and rounded waypoint paths |
| Manipulation | NEMA 17 lead-screw vertical stage; MG996R servo; compliant two-arm gripper |
| Hardware feedback | Contact and homing/end-of-travel switches; drivetrain feedback |
| Power | 12 V, 3 Ah NiMH battery; nominal 36 Wh capacity |

The figure is a functional reconstruction, not a wiring schematic; power conversion and actuator drivers are omitted for readability.

## Engineering decisions and iteration

- **Mechanical tolerance:** The initial spatula concept was sensitive to pickup height and alignment. The team replaced it with elastic-band claws that conformed to different disk sizes, improving retention and reducing pickup sensitivity in qualitative tests.
- **Actuation reliability:** A larger servo supplied additional closing torque; contact-switch feedback stopped further closure, reducing unnecessary loading.
- **Motion control:** The team measured a pronounced drivetrain deadband (roughly 100/255 PWM from rest and 90/255 once moving). Firmware compensation and retuned PI control addressed low-speed response and turn overshoot.
- **Localization:** When waypoint navigation proved inconsistent, filtered LiDAR scans and AMCL with a course map corrected position and heading estimates.
- **Integration:** Station waypoints trigger manipulation; contact feedback establishes a repeatable physical reference for the lift and grasp sequence.

## Demonstration and validation

The edited video shows signal response, station docking, component handling, ramp traversal, obstacle-course maneuvering and approach to the customer area. It combines excerpts from multiple runs, with accelerated sections marked. It is visual evidence of subsystem and course behavior, not a continuous timed benchmark.

The final report documents subsystem tests, integrated mission testing, and design iterations. Some requirements were design targets rather than logged measurements (20-minute course limit, approximately 50 mm waypoint tolerance, 2° heading tolerance and no more than one non-emergency intervention). No repeat-run success rate, measured runtime or competition ranking is asserted here.

See [validation](docs/validation.md) for the evidence matrix and limitations.

## Project provenance

This is a personal portfolio documentation repository, not a replacement for the original team code. Project NUEVO was a collaborative UCLA capstone by Aren Adamian, Inderpreet Singh, Jacob Chun, Alexander Kano, Devin VonTickner and Nima Elyasi. The team built on the course-provided Project NUEVO platform.

- [Original team implementation](https://github.com/jkep-chun/Project-NUEVO) — firmware, ROS 2 workspace, mechanical and board files.
- [Technical case study](docs/engineering-case-study.md) — requirements, architecture, tradeoffs and iteration.
- [Validation and evidence](docs/validation.md) — observed behavior, reported tests and open metrics.
- [Demo edit log](docs/demo-edit-log.md) — excerpt timestamps and playback speeds.

Original team source code and the full team final report are intentionally not duplicated here.
