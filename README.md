# Project NUEVO — Autonomous Manipulation Robot

UCLA MAE 162E Mechatronics Capstone | Winter–Spring 2026  
**Nima Elyasi — Hardware Systems Integration & Validation**

![Robot during the course](assets/project-overview.jpg)

[Demo video](assets/robot-demo.mp4) · [Final presentation (PDF)](presentation/MAE-162E-Final-Presentation.pdf) · [PowerPoint](presentation/MAE-162E-Final-Presentation.pptx) · [CAD files](cad/) · [Wiring](hardware/) · [Team code](https://github.com/jkep-chun/Project-NUEVO)

Our team of six built an autonomous robot to respond to traffic signals, collect and stack mock burger ingredients, navigate an obstacle course, and deliver the stack to a designated customer.

## My work

My main responsibility was motor integration and tuning. I also worked on the electrical and software interfaces that connected our individual subsystems.

- Integrated and tuned the stepper motor for the lead-screw lift and the servo for the gripper. Worked on drivetrain motor tuning and testing.
- Integrated limit switches for homing and contact feedback.
- Wrote software for communication between the Raspberry Pi and Arduino over UART.
- Contributed to the LiDAR and YOLO perception software.
- Wired hardware, debugged the robot and tested subsystems before full system integration.

| SolidWorks model | Built robot |
|---|---|
| ![Robot CAD model](assets/engineering/robot-cad-assembly.png) | ![Assembled prototype](assets/engineering/robot-prototype.jpg) |

## Electrical and control systems

![Annotated wiring from our final report](assets/engineering/annotated-wiring.png)

We used a Raspberry Pi 5 running ROS 2 for perception, navigation and mission logic. An Arduino Mega handled motor commands and sensor feedback. The two communicated over UART using type-length-value (TLV) messages.

![System architecture](assets/architecture.png)

| Hardware | Purpose |
|---|---|
| Raspberry Pi 5 / Arduino Mega 2560 | High-level autonomy / low-level control |
| RPLIDAR C1 / Pi Camera Module 3 | Localization, obstacle detection and YOLO vision |
| DC motors | Differential drive with PI velocity control |
| NEMA 17 / MG996R | Lead-screw lift and gripper |
| Limit switches | Homing, station contact and grasp feedback |
| 12 V, 3 Ah NiMH battery | Power |

At each pickup station, the front contact switch established a physical reference. The lift switch gave us a repeatable height and the claw switch confirmed contact during closure. This was important because navigation alone could not guarantee consistent alignment with the ingredients.

### Software

The mission was broken into non-blocking tasks: wait for the green light, navigate, manipulate the ingredients, and identify the customer. Each subsystem could be tested separately before being called by the mission state machine.

![Original mission state machine from the capstone presentation](assets/engineering/mission-fsm.png)

Related implementation in our team repository:

| Subsystem | Code |
|---|---|
| Actuator control | [Stepper driver](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/firmware/arduino/src/drivers/StepperMotor.cpp) · [Servo driver](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/firmware/arduino/src/drivers/ServoController.cpp) |
| Pi–Arduino communication | [ROS bridge](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/ros2_ws/src/bridge/bridge/bridge_node.py) · [Serial manager](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/nuevo_ui/backend/nuevo_bridge/serial_manager.py) |
| Perception | [LiDAR processing](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/ros2_ws/src/robot/robot/lidar_scan.py) · [Vision node](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/ros2_ws/src/vision/vision/vision_node.py) |

[Wiring diagram](hardware/) · [Board design](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/nuevo_board) · [ROS 2 workspace](https://github.com/jkep-chun/Project-NUEVO/tree/mae162de_sp26/ros2_ws)

## Motor tuning and testing

![Open-loop motor response](validation/open-loop-motor-test/velocity-response.png)

We logged 790 samples across two open-loop motor tests with a PWM command of 150. The motors gave different velocity responses to the same input. The original CSVs did not specify the velocity units, so the plot uses the recorded values.

Friction was another issue: the team found that the drivetrain needed roughly 100/255 PWM to start moving and 90/255 to stay in motion. We added deadband compensation and retuned the PI controller. We also rounded the waypoint paths for smoother pure pursuit turns. To reduce tire slippage, we added rubber from bicycle inner tubes and moved the battery rearward to increase traction on the driven wheels.

[Motor test data](validation/open-loop-motor-test/) · [Validation notes](docs/validation.md)

## Mechanical design

| End effector | Exploded view |
|---|---|
| ![Gripper CAD](assets/engineering/end-effector-cad.png) | ![Modular gripper parts](assets/engineering/modular-gripper-exploded.png) |

We initially tried a rotating spatula to pick up ingredients. It was sensitive to alignment and could not reliably confirm pickup, so we switched to a compliant claw design using elastic bands and limit-switch feedback. The gripper uses two geared arms driven by one servo, with a lead-screw lift for vertical motion. Separating the printed parts made it easier to iterate.

| Gripper testing | Pure pursuit navigation |
|---|---|
| ![Physical gripper prototype](assets/engineering/compliant-gripper-prototype.jpg) | ![Team trajectory plot](assets/engineering/pure-pursuit-trajectory.jpg) |

[SolidWorks and STEP](cad/solidworks-6.2/) · [Printable STL files](cad/print-stl/) · [DXF files](cad/fabrication-dxf/) · [Drawings](cad/drawings/)

## Project documents

- [Original final presentation](presentation/MAE-162E-Final-Presentation.pdf) ([PowerPoint](presentation/MAE-162E-Final-Presentation.pptx))
- [Engineering case study](docs/engineering-case-study.md) — design requirements, control implementation and power budget
- [CAD and fabrication files](cad/) — original part models and drawings
- [Wiring diagram](hardware/) — our original electronics documentation
- [Validation notes](docs/validation.md) — test evidence and remaining limitations

The [demo](assets/robot-demo.mp4) contains edited excerpts of the robot during testing and competition, not a continuous timed run.

## Team

Aren Adamian, Inderpreet Singh, Jacob Chun, Alexander Kano, Devin VonTickner and Nima Elyasi.

This repository documents our team project and my individual contribution. The original collaborative implementation is maintained in [Project-NUEVO](https://github.com/jkep-chun/Project-NUEVO).
