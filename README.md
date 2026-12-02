
**AeroHex-550** is a hardware development project focused on designing and building an S550-based Hexacopter (Six-Rotor Unmanned Aerial Vehicle).

The project involves the integration of six brushless DC motors, Electronic Speed Controllers (ESCs), a Pixhawk flight controller, GPS module, power distribution system, radio receiver, and supporting electronic components.

The main objective is to develop a functional hexacopter platform and understand the hardware architecture, component integration, power distribution, and flight-control system of a multirotor UAV.

This repository documents the physical prototype, hardware components, connection reference, and project development.

##  Project Objectives

- Design and develop an S550 hexacopter platform.
- Understand the architecture of a six-motor UAV.
- Integrate brushless motors and Electronic Speed Controllers.
- Implement a Pixhawk-based flight-control hardware system.
- Understand power distribution and battery management.
- Integrate GPS and radio receiver hardware.
- Document the complete hardware development process.

##  Hardware Components

| No. | Component                | Reference Specification         |
| --- | ------------------------ | ------------------------------- |
| 1   | Frame                    | S550 Hexacopter Frame           |
| 2   | Flight Controller        | Pixhawk                         |
| 3   | Brushless Motors         | 6 × A2212/6xx type              |
| 4   | ESC                      | 6 × 30A class                   |
| 5   | Battery                  | 22.2V (6S) LiPo                 |
| 6   | Power Distribution Board | S550 PDB                        |
| 7   | Power Module             | Pixhawk-compatible power module |
| 8   | GPS Module               | GPS module                      |
| 9   | Radio Transmitter        | FlySky FS-i6                    |
| 10  | Radio Receiver           | FlySky FS-iA6B                  |
| 11  | Safety Switch            | Pixhawk safety switch           |
| 12  | Buzzer                   | Pixhawk buzzer                  |
| 13  | Propellers               | 10×4.5 / 10×5                   |

## 🔌 System Architecture

The project hardware can be understood through the following major subsystems:

**1. Power Distribution System**

- LiPo battery
- Power module
- Power distribution board
- ESC power connections

**2. Flight Control System**

- Pixhawk flight controller
- GPS module
- Safety switch
- Buzzer

**3. Propulsion System**

- Six brushless DC motors
- Six Electronic Speed Controllers
- Six propeller positions

**4. Radio Communication System**

- FlySky FS-i6 transmitter
- FS-iA6B receiver

##  Working Principle

The hexacopter is designed around six independently controlled motor positions.

The flight-control system processes sensor and control inputs and manages the propulsion system through the ESC interfaces.

The GPS and radio receiver provide navigation related and pilot control inputs, respectively.

The six-motor arrangement provides the propulsion platform for the UAV.

## 💻 Firmware and Configuration Context

The supplied connection reference mentions:

- **Flight Controller:** Pixhawk
- **Firmware Ecosystem:** ArduPilot
- **Configuration Software:** Mission Planner

##  Potential Applications

Hexacopter platforms can be used in various fields, including:

- Aerial photography and imaging
- Agricultural monitoring
- Environmental observation
- Surveying and mapping
- Research and educational projects
- UAV technology development

