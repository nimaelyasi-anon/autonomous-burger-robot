# Engineering case study: Project NUEVO

**Autonomous mobile manipulation | UCLA MAE 162E, Winter–Spring 2026**  
Team of six · Personal portfolio documentation by Nima Elyasi

[Original capstone technical report (Sections 1–7)](MAE-162E-Technical-Report.pdf)

## 1. Requirements and design constraints

The mission required a mobile robot capable of waiting for a green course signal, collecting mock burger components sequentially, maintaining a stack during travel, negotiating obstacles and ramp geometry, recognizing a target customer, and depositing the stack. The team had a two-quarter design/build schedule, a course-provided platform and kit, a $300 additional purchasing budget and a 20-minute maximum course window.

The requirements were interdependent: even excellent vision or path tracking could not compensate for a failed mechanical pickup. The robot needed a repeatable physical reference at stations and mechanisms tolerant of residual chassis-pose error.

| Selected requirements | Original target (not necessarily achieved) |
|---|---|
| Signal response | Wait on red, transition to movement on green; confidence threshold 0.50 |
| Pose before manipulation | Approx. 50 mm positional and 2° heading tolerance |
| Obstacle behavior | Local LiDAR repulsion range around 350 mm |
| Mission time | Within 20 minutes |
| Intervention | No more than one non-emergency intervention per full mission |
| Safe actuation | Homing, contact and travel feedback stop relevant motion |

## 2. System architecture

![Functional architecture](../assets/architecture.png)

The control architecture separates computation and actuation. The Raspberry Pi 5 handles the ROS 2 graph, camera and LiDAR processing, high-level decision-making, localization and navigation. The Arduino Mega 2560 handles low-level motor control, sensor reads and actuator commands. The ROS 2 bridge converts wrapper commands into TLV (type-length-value) frames transmitted over UART.

This separation allows high-level behaviors to issue commands while the microcontroller manages physical hardware. Sensors and switch feedback inform task progression. Foxglove supports visualization and teleoperation.

**Representative software elements described in the team report:**

- `/robot`: mission logic, initialized from `main.py`, with task sequencing in `task_planner.py`
- `/bridge`: serial command translation and extensions for drivetrain deadband parameters
- `/rplidar_c1` and `/scan`: 2D range measurements at 10 Hz
- `/laser_filter`: valid forward field-of-view scans for localization
- `/vision`: course object detection and raw camera-image capture for additional processing
- AMCL and Nav2-related localization infrastructure; Foxglove visualization

Consult the [original team repository](https://github.com/jkep-chun/Project-NUEVO) for actual implementation and dependencies. This portfolio is not a build guide or independent rewrite.

## 3. Mechanical and electromechanical design

![Prototype at ingredient station](../assets/ingredient-station.jpg)

A stepper-driven lead screw provides vertical motion. Two guide rods restrict platform rotation, allowing the carriage to translate. The modular printed assembly holds a servo-actuated, gear-linked pair of claws and a cylindrical stack container. Elastic bands supply passive compliance and friction to grip different disk shapes and tolerate small alignment errors.

At an ingredient station, the documented sequence is:

1. Reach the assigned waypoint and align the chassis with the station.
2. Advance until the front contact switch signals the physical reference.
3. Lower the lift to the appropriate height and open the claws to place existing components on the next disk.
4. Move to the lower reference and close the compliant gripper.
5. Lift the stack and proceed to the next task.

Switch feedback supports repeatability and reduces reliance on open-loop motion alone. This sequence is the documented team design; individual videos show portions of it rather than proving every state transition.

### Design iteration: spatula to compliant gripper

The original rotating spatulas could push a disk out of position if tool height or approach angle was wrong. The redesign used two elastic-band claws, reducing alignment sensitivity and providing friction around the disk. A larger MG996R servo and contact switch improved closure consistency and reduced risk of sustained loading. Qualitative pickup, retention and drop testing informed the redesign; the source report does not give a dimensioned drop-height result or trial counts.

## 4. Motion control and localization

The team observed large static and kinetic friction effects: approximately 100/255 PWM was needed to initiate motion and 90/255 to sustain motion. Deadband compensation added a feedforward bias appropriate to motion state. The legacy feedback gains were then retuned (reported approximate Kp 0.38 to 0.15, Ki 0.86 to 0.06), alongside anti-windup and integrator-reset logic. The report describes turn-overshoot improvement qualitatively; no measured percentage is claimed.

Rounded waypoint generation and pure pursuit enable curved path following, while trapezoidal motion profiles limit abrupt changes in speed. A manually constructed map, filtered LiDAR scans and Adaptive Monte Carlo Localization (AMCL) supported position and heading corrections after earlier navigation inconsistency.

The mission state machine separates INIT, TELEOP, EXECUTE, DONE and ERROR behaviors. EXECUTE polls non-blocking tasks such as WAIT, NAV, MANIP and IDENT; completion triggers the next task. Onboard buttons provide skip and emergency-stop behavior per the report. Customer identification was changed from an unreliable gender classifier concept to matching captured images against reference photos.

## 5. Power analysis

| Parameter | Engineering estimate |
|---|---:|
| Battery nominal specification | 12 V, 3 Ah NiMH |
| Nominal stored energy | 36 Wh |
| Reported component power sum | 96.5 W |
| Estimated energy at exactly 20 minutes | 32.17 Wh |
| Nominal energy ratio (available / estimated) | 1.12 |

The report's slightly different value (31.8 Wh, ratio 1.13) uses 0.33 h for 20 minutes. This is a sizing estimate based on component values, not a measured duty-cycle or runtime result. The calculation does not certify available capacity under load, voltage sag, conversion losses, peak currents or transient simultaneous loads. Further instrumented testing would be needed to confirm operating margin.

## 6. Validation and remaining limitations

Original [open-loop motor logs and response plot](../validation/open-loop-motor-test/) are included. The two logs contain 397 and 393 samples, respectively, under a documented PWM 150 step command at 1 second. The source velocity units are unspecified. See the linked data for reproducible descriptive statistics, not a claimed controller performance improvement.

The team reported repeated pickup/retention/drop tests, velocity and waypoint trials, scan-to-map checks, vision tests and integrated mission tests. Available demonstration clips provide direct visual evidence of physical robot operation, including course signals, docking, component handling, ramp crossing, and navigation near the customer zone.

Important limitations are consistent lighting, initial-pose sensitivity and insufficient repeat-run data to quantify mission robustness. See [validation matrix](validation.md) for the evidence boundary and recommended testing.

## 7. Individual contribution and attribution

My work focused on motor tuning, stepper and servo integration, limit-switch integration, electrical wiring and subsystem software testing. I wrote software for the Raspberry Pi–Arduino communication and contributed to the LiDAR and YOLO perception software. The broader mechanical design, control algorithms, perception and software implementation were collaborative. See [My work and related team code](../README.md#my-contribution).

**Team:** Aren Adamian, Inderpreet Singh, Jacob Chun, Alexander Kano, Devin VonTickner, Nima Elyasi. The course-provided Project NUEVO platform is credited in the original repository, which is linked rather than copied. 
