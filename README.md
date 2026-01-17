# Servo Systems Project: Multi-Axis Servo System Control & Synchronization

[![Simulink](https://img.shields.io/badge/Simulink-MATLAB-orange.svg)](https://www.mathworks.com/products/simulink.html)
[![Control](https://img.shields.io/badge/Control-PID_%26_Cascade-blue.svg)]()
[![Automation](https://img.shields.io/badge/Industry-4.0-green.svg)]()

## 📌 Project Overview
This project involves the design, modeling, and simulation of a complex multi-axis servo system used in industrial manufacturing (specifically for wooden crate assembly). The system utilizes a coordinated control strategy between two different types of electric motors to achieve high-precision motion tasks under varying load conditions.

The core objective is to synchronize a **Permanent Magnet (PM) Synchronous Motor** and an **Induction Motor (IM)** to perform a sequential manufacturing task in the minimum possible cycle time while maintaining stability and disturbance rejection.

---

## ⚙️ System Components & Architecture

The system simulates a coordinated movement between two primary units:
1. **Axis A (PM Motor):** Handles high-dynamic positioning tasks.
2. **Axis B (Induction Motor):** Handles auxiliary motion with high torque requirements.

### Control Strategy
- **Cascade Control:** Implementation of nested control loops (Current -> Speed -> Position).
- **Advanced Tuning:** Optimization of PI/PID controllers to eliminate overshoot and minimize settling time.
- **Load Disturbance Rejection:** Evaluation of system response under abrupt load torque changes (10% to 80% of nominal torque).
- **Motion Profiling:** Strategic design of position reference signals to optimize the total operational cycle.

---

## 📂 Repository Structure

### 🔬 Simulink Models
| File | Description |
| :--- | :--- |
| **`PM_motor_V2024b.slx`** | Detailed model of the Permanent Magnet Synchronous Motor, including the inverter and vector control logic. |
| **`Induction_Motor_V2024b.slx`** | Dynamics and control of the Induction Motor, focusing on speed regulation and torque response. |
| **`Two_motors_V2024b.slx`** | **The Master System.** Integrates both axes into a coordinated environment to simulate the full production cycle and synchronization. |

---

## 🚀 Technical Highlights

### 1. Motor Modeling
The models include non-linear dynamics, back-EMF constants, and realistic friction parameters. The power stage is modeled using 3-phase PWM inverters.

### 2. Synchronization & Optimization
* **Time-Optimal Control:** The reference signals were designed to ensure that Axis B starts its operation at the precise moment Axis A reaches its target, minimizing "idle" industrial time.
* **Robustness Testing:** The controllers were stressed with a **15% increase in load torque for Axis A** and **10% for Axis B** to verify that the synchronization remains intact under non-ideal conditions.

### 3. Performance Metrics
* Positioning accuracy within strict industrial tolerances.
* Minimal recovery time after step load disturbances.
* Optimization of the "Position Reference Signal" to achieve the fastest possible assembly cycle.

---

## 🛠 How to Run
1. Ensure **MATLAB/Simulink (R2024b or later)** is installed.
2. Open `Two_motors_V2024b.slx` for the complete system simulation.
3. Run the simulation and observe the **Scope** outputs for position synchronization and torque response.
