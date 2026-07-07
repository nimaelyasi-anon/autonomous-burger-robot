# 🍔 Autonomous Restaurant Robot
### UCLA MAE 162A – Mechatronics Final Project

<p align="center">
  <img src="images/robot_banner.jpg" width="800">
</p>

## Overview

This project was developed as the final capstone for UCLA MAE 162A Mechatronics.

Our team designed and built a fully autonomous restaurant robot capable of navigating a restaurant environment, identifying customers, assembling a burger, and delivering the completed order without human intervention.

The project combines robotics, embedded systems, computer vision, autonomous navigation, and mechanical design into a complete end-to-end autonomous system.

---

## 🎥 Demo

> **Competition Demo:** *(Insert YouTube or Google Drive link)*

> **Project Video:** *(Insert video link)*

---

# Robot Capabilities

- Autonomous navigation throughout the restaurant
- Customer detection and identification
- Face recognition
- Burger assembly
- Autonomous delivery
- Obstacle avoidance using LiDAR
- Web dashboard for monitoring
- Fully integrated hardware and software architecture

---

# System Architecture

```
                    Raspberry Pi
                         │
                  ROS2 (Jazzy)
                         │
                  UART Communication
                         │
                  Arduino Mega 2560
                         │
        ┌──────────┬──────────┬──────────┐
        │          │          │
     Motors     Servos    Limit Switches
        │
      Robot Motion
```

---

# Hardware

- Raspberry Pi
- Arduino Mega 2560
- LiDAR
- USB Camera
- Stepper Motors
- Servo Motors
- DC Motors
- Custom PCB
- Battery System
- Mechanical Burger Assembly

---

# Software Stack

- ROS2 Jazzy
- Python
- C++
- OpenCV
- YOLO
- Docker
- HTML
- CSS
- JavaScript
- WebSockets
- Git

---

# My Contributions

As the **Hardware Systems Integration Engineer**, my primary responsibilities included:

- Hardware systems integration
- Raspberry Pi ↔ Arduino Mega communication
- UART serial protocol implementation
- Stepper motor integration
- Servo motor integration
- Limit switch implementation and debouncing
- Homing sequence development
- Hardware debugging and validation
- Electrical wiring and subsystem integration
- System-level troubleshooting
- Git collaboration
- Linux development environment

This role required coordinating multiple hardware and software subsystems into one reliable autonomous robot.

---

# Repository Structure

```
.
├── arduino/
├── ros2_ws/
├── pcb/
├── cad/
├── docs/
├── images/
├── videos/
├── README.md
└── Final_Report.pdf
```

---

# Technologies

| Category | Tools |
|-----------|-------|
| Robotics | ROS2 Jazzy |
| Programming | Python, C++ |
| Embedded | Arduino Mega |
| Vision | OpenCV, YOLO |
| Navigation | LiDAR |
| Communication | UART |
| Development | Docker, Git |
| UI | HTML, CSS, JavaScript |

---

# Results

✅ Successfully navigated autonomously

✅ Identified customer

✅ Assembled burger

✅ Delivered completed order

✅ Demonstrated complete autonomous workflow during final competition

---

# Gallery

## Robot

*(Insert images here)*

## Electronics

*(Insert PCB images)*

## Mechanical Assembly

*(Insert CAD renders)*

## Competition

*(Insert competition photos)*

---

# Documentation

- Final Report
- CAD Files
- PCB Design
- Source Code
- Demo Video

---

# Team

*(List all team members and roles.)*

---

# Lessons Learned

This project provided experience in:

- Robotics systems integration
- Embedded systems
- Hardware/software co-design
- Autonomous navigation
- Computer vision
- Mechanical design
- Team collaboration
- Version control with Git
- Real-world engineering debugging

---

## Acknowledgements

Developed as the final project for **UCLA MAE 162A – Mechatronics**.

Special thanks to Professor Toby and the course staff for their guidance and support throughout the project.
