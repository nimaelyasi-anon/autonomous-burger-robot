# Project NUEVO — Autonomous Manipulation Robot

UCLA MAE 162E · Mechatronics Capstone · Winter–Spring 2026

Our six-person team built an autonomous mobile robot to collect and stack burger ingredients, navigate an obstacle course, and identify the customer for delivery.

**My role:** Motor tuning, electromechanical integration and embedded software — Nima Elyasi

[**Watch the robot in action**](assets/robot-demo.mp4) · [Final presentation](presentation/MAE-162E-Final-Presentation.pdf) · [Technical report](docs/MAE-162E-Technical-Report.pdf) · [CAD files](cad/) · [Source code](https://github.com/jkep-chun/Project-NUEVO)

| Built robot | SolidWorks assembly |
| :---: | :---: |
| <img src="assets/engineering/robot-prototype.jpg" alt="Our assembled robot with gripper, lead screw, electronics and chassis" width="400"> | <img src="assets/engineering/robot-cad-assembly.png" alt="SolidWorks assembly of Project NUEVO" width="400"> |

## My contribution

My main responsibility was motor integration and tuning. I worked across the mechanical, electrical and software subsystems:

- Integrated and tuned the stepper-driven lift and servo-driven gripper; worked on drivetrain motor tuning.
- Integrated limit switches for homing, docking and grasp feedback.
- Wrote software for limit switch, stepper-motor homing, and serial communication between the Raspberry Pi and Arduino.
- Developed and tested parts of the LiDAR and YOLO perception software.
- Wired and debugged hardware, including subsystem testing and helping bring the robot together.

The mechanical design, autonomy stack and final robot were collaborative team efforts.

## Motor control and testing

One of the challenges with the drivetrain was that a low PWM command would not move the robot. During testing, the team found that it needed approximately 100/255 PWM to start moving and 90/255 to keep moving. We compensated for the deadband in firmware and retuned the PI controller.

| Parameter | Initial | Retuned |
|---|---:|---:|
| Proportional gain (Kp) | 0.38 | 0.15 |
| Integral gain (Ki) | 0.86 | 0.06 |

The approximate gains are from [Section 4.1 of our final report](docs/MAE-162E-Technical-Report.pdf#page=13). The plot below is a separate open-loop bench test, not a before/after controller comparison.

![Recorded response of two drive motors to a PWM step of 150](validation/open-loop-motor-test/velocity-response.png)

Across 790 recorded samples, the median velocity from 2–9 seconds was 1,143 for motor 1 and 1,270 for motor 2 at the same PWM command of 150. The velocity units were not recorded. The original measurements are included in the repository.

[Raw motor data](validation/open-loop-motor-test/) · [Validation notes](docs/validation.md)

## Manipulator and limit switches

| Built gripper | Gripper assembly |
| :---: | :---: |
| <img src="assets/engineering/compliant-gripper-prototype.jpg" alt="Physical gripper prototype during testing" width="280"> | <img src="assets/engineering/end-effector-cad.png" alt="Gear-linked compliant gripper SolidWorks model" width="400"> |

The NEMA 17 stepper drives a lead screw for vertical motion, and a single MG996R servo actuates two gear-linked claws to hold the stack. Three important sources of physical feedback were the front contact switch for the station reference, lift switch for homing, and claw switch for contact during grasping. Without that feedback, small positioning errors from navigation would affect pickup.

We initially designed a rotating spatula, but it was sensitive to height and alignment and could not reliably confirm pickup. We moved to the compliant gripper and modular printed components for faster iteration.

| Initial spatula concept | Final modular gripper |
| :---: | :---: |
| <img src="assets/engineering/early-spatula-design.png" alt="Early rotating spatula design" width="360"> | <img src="assets/engineering/modular-gripper-exploded.png" alt="Exploded view of the final three-part gripper" width="340"> |

[Native SolidWorks and STEP](cad/solidworks-6.2/) · [STL revisions](cad/print-stl/) · [DXF fabrication files](cad/fabrication-dxf/) · [Mechanical drawings](cad/drawings/)

## Electrical integration

![Original annotated electronics and wiring from our final report](assets/engineering/annotated-wiring.png)

| Component | Function |
|---|---|
| Raspberry Pi 5 | ROS 2, navigation and perception |
| Arduino Mega 2560 | Motor commands and sensor feedback |
| RPLIDAR C1 | 2D scans for localization and obstacle detection |
| Pi Camera Module 3 | Vision / YOLO object detection |
| NEMA 17 stepper + MG996R servo | Lift and gripper actuation |
| 12 V, 3 Ah NiMH battery | Power |

[Original wiring diagram](hardware/) · [Team board design](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/nuevo_board)

## Embedded software and autonomy

The Raspberry Pi handled high-level behaviors while the Arduino handled low-level actuator control. The ROS 2 bridge translated Python-side commands into type-length-value (TLV) serial messages over UART.

![Robot system architecture](assets/architecture.png)

Relevant source files from the original collaborative repository:

| Subsystem | Implementation |
|---|---|
| Stepper and servo control | [StepperMotor.cpp](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/firmware/arduino/src/drivers/StepperMotor.cpp) · [ServoController.cpp](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/firmware/arduino/src/drivers/ServoController.cpp) |
| Pi–Arduino communication | [bridge_node.py](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/ros2_ws/src/bridge/bridge/bridge_node.py) · [serial_manager.py](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/nuevo_ui/backend/nuevo_bridge/serial_manager.py) |
| LiDAR and vision | [lidar_scan.py](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/ros2_ws/src/robot/robot/lidar_scan.py) · [vision_node.py](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/ros2_ws/src/vision/vision/vision_node.py) |

We used LiDAR scans for localization and obstacle detection, pure pursuit for trajectory following, and vision for course signals. A hierarchical state machine called the navigation, manipulation, wait and identification tasks in sequence. Subsystems could be exercised independently before integrated testing.

| Mission state machine | Pure pursuit trajectory |
| :---: | :---: |
| <img src="assets/engineering/mission-fsm.png" alt="State machine from our final presentation" width="470"> | <img src="assets/engineering/pure-pursuit-trajectory.jpg" alt="Original pure pursuit trajectory plot" width="330"> |

## Course testing

| Approach | Ingredient station | Ramp traversal |
| :---: | :---: | :---: |
| <img src="assets/robot-platform.jpg" alt="Robot on the competition course" width="220"> | <img src="assets/ingredient-station.jpg" alt="Robot positioned at an ingredient station" width="220"> | <img src="assets/ramp-traversal.jpg" alt="Robot crossing course ramp" width="220"> |

We iterated on pickup and retention, waypoint tracking, localization and perception before running the full mission. Wheel slippage was an issue on turns and ramps; adding rubber to the tires and relocating the battery toward the drive wheels were two of the team's mechanical changes. The demo contains edited excerpts from actual course recordings, not a continuous timed run.

## Project files

| | |
|---|---|
| Original presentation | [PDF](presentation/MAE-162E-Final-Presentation.pdf) · [PowerPoint](presentation/MAE-162E-Final-Presentation.pptx) |
| Mechanical | [CAD, fabrication and drawings](cad/) |
| Electrical | [Wiring and electronics](hardware/) |
| Testing | [Motor logs](validation/open-loop-motor-test/) · [Validation notes](docs/validation.md) |
| Original report | [Technical report (Sections 1–7)](docs/MAE-162E-Technical-Report.pdf) — 22 pages, internal course assessment omitted |
| Design documentation | [Engineering case study](docs/engineering-case-study.md) |
| Team source | [Original Project-NUEVO implementation](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26) |

## Team

Aren Adamian, Inderpreet Singh, Jacob Chun, Alexander Kano, Devin VonTickner and Nima Elyasi.
