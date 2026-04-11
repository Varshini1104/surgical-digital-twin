# surgical-digital-twin
Real-time surgical digital twin system using QNX RTOS for deterministic robotic control.

# Surgical Digital Twin using QNX RTOS

## Project Overview
This project demonstrates a real-time surgical digital twin system built using **QNX RTOS** for safety-critical robotic control. The goal of the project is to capture a surgeon’s hand movement, convert it into positional data, and use that data to control a robotic surgical arm in real time with deterministic and reliable execution.

Along with robotic control, the system maintains a **digital twin** of the robotic arm to continuously monitor movement, compare expected vs actual behavior, and detect faults or mismatches during operation.

---

## Problem Statement
In robotic surgery, even tiny delays or unexpected movement can lead to serious consequences. Traditional operating systems such as Windows or Linux cannot guarantee deterministic timing, which makes them risky for safety-critical medical applications.

To address this, our project uses **QNX RTOS** to provide predictable real-time execution, priority-based scheduling, and fault-tolerant control for robotic surgery simulation.

---

## Objectives
- Track hand movement and convert it into X-Y-Pressure coordinates  
- Transmit movement data to the QNX backend using UDP  
- Process data in deterministic real-time loops  
- Simulate/control robotic actuator movement  
- Maintain a synchronized digital twin of the robotic arm  
- Detect mismatch between intended and actual motion  

---

## System Architecture

### Input Layer
Captures hand movement using computer vision / hand tracking.

### Communication Layer
Transfers coordinate data to the QNX backend via UDP sockets.

### QNX RTOS Core
Processes incoming data, validates safety conditions, and schedules real-time control logic.

### Robotic Control Layer
Executes movement commands for robotic arm simulation/actuation.

### Digital Twin Layer
Mirrors robotic arm movement in real time for monitoring and validation.

### Monitoring & Safety Layer
Checks for mismatch/faults and triggers alerts or emergency stop conditions.

---

## Why We Used QNX RTOS
We selected **QNX RTOS** because robotic surgery requires strict real-time guarantees and fault tolerance.

Key advantages:
- **Microkernel Architecture** – Better fault isolation  
- **Deterministic Scheduling** – Predictable execution timing  
- **Priority-Based Preemption** – Critical tasks execute first  
- **Process Isolation** – Fault in one module won’t crash entire system  
- **High Reliability** – Suitable for safety-critical applications  

---

## Features
- Real-time hand tracking input  
- Low-latency UDP communication  
- Deterministic backend processing using QNX  
- Digital twin synchronization  
- Fault/anomaly detection system  
- Safety validation before robotic movement  
- Closed-loop feedback monitoring  

---

## Tech Stack
- **QNX RTOS**
- **C / C++**
- **Python / HTML / JavaScript**
- **UDP Socket Programming**
- **MediaPipe Hand Tracking**
- **Digital Twin Simulation**
- **Robotic Arm Kinematics**

---

## Working Principle
1. Hand movement is captured through camera-based tracking  
2. Coordinates are extracted from the tracking system  
3. Data is sent to the QNX backend using UDP  
4. QNX processes the data in real time  
5. Robotic arm executes the movement  
6. Digital twin updates simultaneously  
7. Monitoring system checks for mismatch/fault  
8. Alert/Stop is triggered if anomaly is detected  

---

## Results
- Achieved stable deterministic real-time loop execution  
- Demonstrated successful synchronization between hand input and robotic twin  
- Fault detection successfully triggered during anomaly simulation  
- Maintained continuous closed-loop robotic control under load  

---

## Future Scope
- Integrate with physical robotic hardware  
- Add haptic/force feedback for surgeons  
- Use AI for predictive anomaly detection  
- Extend to multi-axis/high-DOF robotic arms  
- Support MRI/CT-based 3D surgical environment mapping  

---

## Applications Beyond Medical Domain
Although designed for surgical robotics, the same architecture can be applied to:
- Industrial precision robotics  
- Space robotics / remote manipulation  
- Nuclear hazard handling systems  
- Defense teleoperation systems  
- Autonomous industrial digital twins  

---

## Repository Structure
```bash
/project-root
│
├── qnx-backend/        # QNX RTOS backend socket + control logic
├── frontend-ui/        # Hand tracking interface / surgical console
├── digital-twin/       # Robotic arm visualization / simulation
├── docs/               # PPT, diagrams, architecture docs
└── README.md
