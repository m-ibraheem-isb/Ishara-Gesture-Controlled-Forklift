<div align="center">

# Ishara — Gesture-Controlled Forklift

**Bridging human gestures and physical robotic systems.**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![ESP-NOW](https://img.shields.io/badge/ESP--NOW-Wireless-blue?style=for-the-badge)
![Robotics](https://img.shields.io/badge/Robotics-Embedded_Systems-orange?style=for-the-badge)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Project_Showcase-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://lnkd.in/p/dGN_e9fn)

</div>

---

## Overview

**Ishara** (اشارہ), meaning "gesture" in Urdu, is a wearable gesture-controlled robotic forklift that translates natural hand movements into physical robotic actions.

The system replaces conventional remote controllers with a sensor-equipped glove, allowing an operator to control the forklift's movement and lifting mechanism through hand orientation and finger pressure.

Built using two ESP32 microcontrollers, inertial sensors, and ESP-NOW wireless communication, Ishara integrates embedded systems, sensor fusion, robotics, and human-machine interaction into a functional physical prototype.

Developed as part of the Programming for AI course at FAST-NUCES Islamabad.

---

## Project Showcase

<div align="center">

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/forklift.jpeg" width="100%" alt="Ishara Forklift Prototype">
      <br>
      <b>Physical Forklift Prototype</b>
    </td>
    <td align="center" width="50%">
      <img src="assets/glove.jpeg" width="100%" alt="Wearable Gesture Controller">
      <br>
      <b>Wearable Gesture Controller</b>
    </td>
  </tr>
</table>

<a href="https://lnkd.in/p/dGN_e9fn">
  <img src="https://img.shields.io/badge/View_Project_on_LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white">
</a>

</div>

---

## Motivation

Industrial material-handling operations often require workers to operate machinery in potentially hazardous environments.

Ishara explores an alternative approach through remote, gesture-based control, allowing operators to interact with machinery without being physically seated inside it.

The project represents an initial exploration of human-robot interaction and physical AI, with a longer-term vision of developing intelligent and autonomous material-handling systems.

---

## Key Features

- Wearable gesture-based robotic control.
- Real-time hand orientation estimation.
- Finger pressure-based lifting control.
- Accelerometer and gyroscope sensor fusion.
- Wireless peer-to-peer communication using ESP-NOW.
- Bidirectional command and feedback transmission.
- Combined gestures for directional movement.
- Differential motor control.
- Communication failure detection.
- Hardware and software protective mechanisms.
- Upper and lower lifting limit detection.

---

## System Architecture

The system consists of two ESP32-based units: a wearable glove transmitter and a forklift receiver.

```mermaid
flowchart TD
    A[Hand Gestures] --> B[MPU6050]
    A --> C[Force Sensitive Resistors]
    B --> D[Glove ESP32]
    C --> D
    D --> E[Sensor Fusion and Filtering]
    E --> F[Gesture Recognition]
    F -->|ESP-NOW| G[Forklift ESP32]
    G -->|Wireless Feedback| D
    G --> H[L298N Motor Driver]
    G --> I[BTS7960 Motor Driver]
    H --> J[Wheel Motors]
    I --> K[Lifting Motor]
    L[Limit Switches] --> G
    G --> M[LED and Buzzer]
```

### Glove Transmitter

The wearable controller captures hand orientation and finger pressure, processes the sensor readings, identifies gestures, and transmits control commands to the forklift.

### Forklift Receiver

The receiver interprets incoming commands, controls the driving and lifting motors, monitors protective conditions, and transmits operational feedback to the glove.

---

## Gesture Controls

| Gesture | Action |
|---|---|
| Hand tilted downward | Move forward |
| Hand tilted upward | Move backward |
| Hand tilted left | Turn left |
| Hand tilted right | Turn right |
| Downward and right tilt | Move forward-right |
| Downward and left tilt | Move forward-left |
| Upward and right tilt | Move backward-right |
| Upward and left tilt | Move backward-left |
| Index finger pressed | Raise forks |
| Middle finger pressed | Lower forks |
| Both finger sensors pressed | Stop |
| Neutral hand position | Stop |

---

## Technical Implementation

### 1. Sensor Fusion

The MPU6050 provides accelerometer and gyroscope measurements for estimating hand orientation.

A complementary filter combines these measurements to reduce gyroscope drift and accelerometer noise.

The general complementary filter equation is:

$$
\theta_t =
\alpha(\theta_{t-1}+\omega_t\Delta t)
+(1-\alpha)\theta_{acc}
$$

Where:

- $\theta_t$ is the estimated orientation.
- $\omega_t$ is the angular velocity.
- $\Delta t$ is the sampling interval.
- $\theta_{acc}$ is the accelerometer-based orientation.
- $\alpha$ is the filter coefficient.

Additional filtering and gesture confirmation mechanisms improve the stability of the generated commands.

### 2. Gesture Recognition

The processed sensor readings are mapped to predefined movement commands through threshold-based gesture recognition.

The processing pipeline consists of:

1. Sensor data acquisition.
2. Neutral position calibration.
3. Pitch and roll estimation.
4. Noise filtering.
5. Gesture classification.
6. Wireless command transmission.
7. Receiver feedback processing.

The current implementation uses deterministic sensor-based gesture recognition without requiring a trained machine learning model.

### 3. Wireless Communication

ESP-NOW enables direct wireless communication between the glove and forklift without requiring an external Wi-Fi router or internet connection.

| Parameter | Configuration |
|---|---|
| Protocol | ESP-NOW |
| Communication | Bidirectional |
| Wi-Fi channel | 1 |
| Command packet size | 27 bytes |
| Feedback packet size | 21 bytes |
| Command interval | 50 ms |
| Feedback interval | 200 ms |

Structured packets are used to exchange control commands, sensor information, and operational feedback.

### 4. Motor Control

The forklift uses separate motor drivers for driving and lifting operations.

- **L298N:** Controls the wheel motors.
- **BTS7960:** Controls the lifting motor.
- **PWM:** Regulates motor output.
- **Limit switches:** Detect lifting boundaries.

---

## Protective Mechanisms

| Mechanism | Purpose |
|---|---|
| Communication watchdog | Stops motors after 250 ms without valid communication |
| Movement transition delay | Introduces a pause between different movements |
| Restart interlock | Prevents unintended restart after connection loss |
| Upper limit switch | Restricts excessive upward movement |
| Lower limit switch | Restricts excessive downward movement |
| Motor interlock | Prevents simultaneous driving and lifting |
| LED and buzzer | Provide operational indications |

These mechanisms provide prototype-level protection and are not certified industrial safety systems.

---

## Hardware Components

| Component | Quantity | Purpose |
|---|---:|---|
| ESP32 | 2 | Processing and wireless communication |
| MPU6050 | 1 | Motion and orientation sensing |
| Force-sensitive resistors | 2 | Finger pressure detection |
| L298N | 1 | Wheel motor control |
| BTS7960 | 1 | Lifting motor control |
| DC motors | As required | Driving and lifting |
| Limit switches | 2 | Lift boundary detection |
| LED and buzzer | As required | Status indication |
| Wearable glove | 1 | Human-machine interface |
| Forklift chassis | 1 | Physical robotic structure |
| Power supply | As required | System operation |

---

## Technologies Used

| Technology | Application |
|---|---|
| C++ | Embedded firmware development |
| Arduino IDE | Programming and firmware deployment |
| ESP32 | Embedded processing |
| ESP-NOW | Wireless communication |
| I2C | Sensor interfacing |
| PWM | Motor control |
| Complementary filtering | Sensor fusion |
| Embedded systems | Hardware-software integration |

---

## Project Structure

```text
Ishara-Gesture-Controlled-Forklift/
│
├── Glove_Transmitter.ino
├── Forklift_Receiver.ino
│
├── assets/
│   ├── forklift.jpeg
│   └── glove.jpeg
│
└── README.md
```

| File | Description |
|---|---|
| `Glove_Transmitter.ino` | Sensor processing, gesture recognition, and wireless transmission |
| `Forklift_Receiver.ino` | Motor control, protective logic, and receiver feedback |
| `assets/` | Physical prototype photographs |
| `README.md` | Project documentation |

---

## Getting Started

### Prerequisites

- Arduino IDE
- ESP32 board package by Espressif Systems
- Required hardware components
- USB connection for firmware deployment

### Installation

Clone the repository:

```bash
git clone https://github.com/m-ibraheem-isb/Ishara-Gesture-Controlled-Forklift.git
```

1. Open both Arduino sketches in separate sketch folders.
2. Configure the ESP32 MAC addresses.
3. Connect the hardware according to the GPIO assignments in the source code.
4. Upload `Glove_Transmitter.ino` to the glove ESP32.
5. Upload `Forklift_Receiver.ino` to the forklift ESP32 with motor power disconnected.

### Operation

1. Open the glove Serial Monitor at 115200 baud.
2. Keep the glove stationary during calibration.
3. Maintain a neutral hand position.
4. Send `START` through the Serial Monitor.
5. Control the forklift using hand gestures.
6. Send `STOP` to disable control.

Initially test the system with the wheels clear of the ground and the lifting mechanism unloaded.

---

## Engineering Challenges

Developing Ishara involved several practical engineering challenges:

- Stabilizing noisy motion sensor readings.
- Preventing unintended gesture activation.
- Maintaining reliable wireless communication.
- Integrating multiple motor drivers.
- Coordinating driving and lifting operations.
- Troubleshooting hardware and power-related failures.
- Integrating individual electronic components into a functional robotic system.

The project provided practical experience in bridging the gap between software implementation and physical hardware.

---

## Potential Applications

- Remote material-handling systems.
- Gesture-controlled industrial robotics.
- Wearable human-machine interfaces.
- Assistive robotic systems.
- Human-robot interaction research.
- Wireless embedded control systems.

---

## Future Scope

- Machine learning-based gesture recognition.
- Adaptive gesture calibration.
- Obstacle detection and avoidance.
- Autonomous navigation.
- Real-time telemetry and monitoring.
- Improved wearable controller design.
- Intelligent material-handling systems.

The long-term vision is to explore how intelligent robotic systems can reduce human exposure to hazardous working environments.

---

## Academic Context

| | |
|---|---|
| University | FAST-NUCES Islamabad |
| Degree | BS Artificial Intelligence |
| Course | Programming for AI |
| Semester | Fall 2026 |
| Domain | Robotics, Embedded Systems and Human-Robot Interaction |

---

## Acknowledgements

Developed as a collaborative academic project at FAST-NUCES Islamabad.

Special thanks to our course instructors, Ali Hamza and Afaq Ahsan, for their guidance and support throughout the development process.

---

## Project Links

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Project_Showcase-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://lnkd.in/p/dGN_e9fn)

[![GitHub](https://img.shields.io/badge/GitHub-m--ibraheem--isb-181717?style=for-the-badge&logo=github)](https://github.com/m-ibraheem-isb)

---

<div align="center">

**Ishara — From Human Gestures to Physical Actions.**

</div>
