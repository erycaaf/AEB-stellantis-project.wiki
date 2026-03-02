# Autonomous Emergency Braking (AEB) System

Welcome to the AEB Project Wiki! This repository contains the documentation, models, and C-code for our Final Project in the CIn-UFPE & Stellantis Technological Residence.

## 🎯 Project Objective
Develop a fully functional Autonomous Emergency Braking (AEB) system, covering the entire embedded software development lifecycle: 
1. **Requirements & Architecture** (System Requirements Specification)
2. **Modeling** (Simulink/Stateflow)
3. **Coding** (Manual C-code implementation, MISRA C:2012 compliant)
4. **Validation** (3D Simulation in Gazebo & Unit Testing with MC/DC)

## 🏗️ System Architecture
The system follows the classic three-layer architecture for Advanced Driver Assistance Systems (ADAS):

1. **Perception Layer (Inputs):** Simulates data coming from Gazebo/Simulink (Ego Velocity, Target Distance, Target Velocity).
2. **Decision Layer (Core Logic):** Calculates the Time-To-Collision (TTC) and runs the Finite State Machine (FSM) to decide the intervention level (Warning, Partial Brake, Full Brake).
3. **Execution Layer (Outputs):** Maps the required deceleration to the brake actuators (0-100% command).

## 📚 Table of Contents
Navigate through our engineering artifacts below:

* [System Requirements Specification (SyRS)](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/wiki/System-Requirements)
* [Software Architecture & State Machine](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/wiki/Architecture)
* [Verification & Validation Plan](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/wiki/Validation-Plan)