# Gesture Controlled Car
### Wireless Hand Gesture Controlled Robotic Vehicle Using Arduino Nano

## Project Overview

The Gesture Controlled Car is an academic robotics project that allows a user to control a robotic vehicle using simple hand movements instead of a traditional remote controller.

The system uses an MPU6050 motion sensor to detect hand movements and an Arduino Nano to process the sensor data. The processed commands are transmitted wirelessly using NRF24L01+ modules to another Arduino Nano installed in the car.

The receiver processes the commands and controls the DC motors through an L298N motor driver, allowing the car to move forward, backward, left, right or stop.

## Project Objectives

- Develop a robotic car controlled by hand gestures.
- Implement wireless communication between the hand unit and car.
- Detect hand movements using an MPU6050 sensor.
- Process sensor data using Arduino Nano.
- Control motor movement through a motor driver.
- Develop a real-time and responsive control system.

## Components and Technologies Used

| Component | Purpose |
|---|---|
| Arduino Nano (2) | Transmitter and receiver control |
| MPU6050 | Hand movement and tilt detection |
| NRF24L01+ | Wireless data transmission |
| NRF Adapter | Wireless module interface |
| L298N Motor Driver | DC motor control |
| 18650 Battery | Power supply |
| DC Motors (4) | Vehicle movement |
| Arduino IDE | Programming and development |

## Working Principle

The project works through two main sections:

### 1. Transmitter (Hand Unit)

- The MPU6050 sensor detects hand tilt and movement.
- Arduino Nano reads and processes the sensor data.
- The processed commands are transmitted wirelessly using NRF24L01+.

### 2. Receiver (Car Unit)

- The receiver NRF24L01+ module receives wireless data.
- The receiver Arduino Nano processes the commands.
- The L298N motor driver controls the DC motors.
- The car moves according to the detected hand gestures.

## Main Features

- Hand gesture-based vehicle control.
- Wireless communication using NRF24L01+.
- Real-time motion detection.
- Forward and backward movement.
- Left and right directional control.
- Stop function.
- Four-wheel motor control.

## Project Methodology

1. Research and study of gesture-controlled robotic systems.
2. Selection of electronic components and sensors.
3. Design of transmitter and receiver sections.
4. Hardware assembly and circuit connections.
5. Programming of transmitter and receiver using Arduino IDE.
6. Sensor calibration and testing.
7. Wireless communication testing.
8. Field testing and project validation.

## Applications

- Educational robotics projects.
- Gaming and entertainment.
- Medical assistance robotics research.
- Remote-controlled robotic systems.
- Research on robots for hazardous or difficult-to-access environments.

## Future Scope

- **Obstacle Detection:** Add sensors to detect obstacles and help prevent collisions.
- **Mobile Application Control:** Integrate Bluetooth or Wi-Fi for smartphone-based control.
- **Live Video Monitoring:** Add a camera module to view the surroundings.
- **Improved Wireless Range:** Enhance communication distance and reliability.
- **Speed Improvement:** Improve motor control for better vehicle performance.
- **Advanced Robotics:** Explore applications in automation and remote assistance.

## Skills and Learning Outcomes

- Embedded Systems
- Arduino Programming
- Arduino Nano
- MPU6050 Sensor Integration
- NRF24L01+ Wireless Communication
- Motor Driver Interfacing
- Electronics and Hardware Assembly
- Sensor Calibration and Testing
- Robotics
- Hardware Troubleshooting

## Project Information

**Project Type:** University Final-Year Academic Project

**Domain:** Electronics and Communication Engineering (ECE)

**Project Category:** Embedded Systems and Robotics

**Development Platform:** Arduino IDE

**Project Documentation:** Academic Project Presentation

---

*This repository documents the project architecture, electronic components, working principle, implementation approach and future development possibilities.*
