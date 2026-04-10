# Autonomous Emergency Braking (AEB)

> Post Graduate Program in Automotive Software Development — SWT3 Final Project

> Stellantis · Centro de Informática UFPE · FACEPE · April 2026

---

## Overview

This wiki documents the full development lifecycle of an **Autonomous Emergency Braking (AEB)** system, designed and implemented as part of the Technological Residency in Software Development for the Automotive Sector.

The system detects rear-end collision risk between an ego vehicle and a target vehicle and autonomously applies progressive braking to avoid or mitigate impact. It operates in the **10–60 km/h** speed range, targeting three Euro NCAP scenarios (CCRs, CCRm, and CCRb — with a 7-state Finite State Machine and a dual-criterion decision logic based on TTC and minimum braking distance.

The implementation follows a three-layer ADAS architecture (Perception · Decision · Execution) and complies with **UNECE R152**, **ISO 26262 (ASIL B)**, **ISO 14229 (UDS)**, and **MISRA C:2012**.

---

## System at a Glance

| Parameter | Value |
|---|---|
| Operational speed range | 10 – 60 km/h |
| Execution cycle | 10 ms (100 Hz) |
| Max deceleration (L3) | 6.0 m/s² |
| Max longitudinal jerk | 10 m/s³ |
| ASIL classification | ASIL B (S3 · E4 · C2) |
| FSM states | OFF · STANDBY · WARNING · BRAKE\_L1 · BRAKE\_L2 · BRAKE\_L3 · POST\_BRAKE |
| TTC thresholds | 4.0 s · 3.0 s · 2.2 s · 1.8 s |
| Distance floors | 20 m · 10 m · 5 m |
| Warning lead time | ≥ 800 ms before first braking |
| Functional requirements | 46 (FR) |
| Non-functional requirements | 27 (NFR) |

---

## Scope

The system operates exclusively in the **longitudinal domain** (braking only, no lateral control), targeting three Euro NCAP rear-end collision scenarios:

| Scenario | Description |
|---|---|
| CCRs | Car-to-Car Rear Stationary — ego vehicle vs. stationary target |
| CCRm | Car-to-Car Rear Moving — ego vehicle vs. slower-moving target |
| CCRb | Car-to-Car Rear Braking — ego vehicle vs. hard-braking target |

**Out of scope:** VRU detection, lateral/steering control, low-level ECU hardware integration, adverse weather or complex road geometries.

---

## ASIL Classification (simplified HARA)

| HARA Parameter | Value |
|---|---|
| Hazard | AEB fails to brake when needed |
| Severity | S3 — life-threatening |
| Exposure | E4 — high probability, common urban scenario |
| Controllability | C2 — difficult for driver to react in time |
| **Result** | **ASIL B** |

ASIL B drives the V&V strategy: unit tests with ≥ 80% statement coverage and ≥ 60% branch coverage, MISRA C:2012 compliance, requirements verification, and code review. See [Requirements and Architecture](Requirements-and-Architecture) for the full NFR-SAF requirements derived from this classification.

---

## Wiki Pages

### [Requirements and Architecture](Requirements-and-Architecture)
Software Requirements Specification v2.0 — functional and non-functional requirements organised across eight domains (FR-PER, FR-DEC, FR-ALR, FR-BRK, FR-FSM, FR-COD, FR-CAN, FR-UDS), traceability matrices, and the three-layer software architecture including CAN and UDS interfaces.

### [System Modeling and Design Decisions](System-Modeling-and-Design-Decisions)
Simulink/Stateflow model description — Kalman sensor fusion, FSM design rationale, TTC calculation, PID brake controller, Override\_Det logic, and UDS server. Covers key engineering decisions such as the braking floor condition, hysteresis policy, and POST\_BRAKE override rules.

### [C Implementation and Unit Tests](C-Implementation-and-Unit-Tests)
Embedded C implementation details — software module structure and file responsibilities (`aeb_perception`, `aeb_ttc`, `aeb_fsm`, `aeb_alert`, `aeb_pid`, `aeb_can`, `aeb_uds`), MISRA C:2012 compliance, Unity-based unit test suite.

### [Verification and Validation](Verification-and-Validation)
V&V results across MIL, SIL, and Gazebo simulation — CCRs, CCRm, and CCRb scenario outcomes, stopping distance measurements, residual speed, speed reduction percentages, and acceptance criteria assessment per NFR-VAL-001..007.

### [Contributing and Configuration Management](Contributing-and-Configuration-Management)
Git Flow branch strategy, Conventional Commits convention, PR workflow and description template, document versioning (SRS, Simulink model, DBC), C and test naming conventions, and the PR → requirement traceability log.


---

## Team

Eryca Francyele de Moura e Silva · Jéssica Roberta de Souza Santos · Lourenço Jamba Mphili · Renato Silva Fagundes · Rian Ithalo da Costa Linhares

---

## Standards Reference

| Standard | Application |
|---|---|
| UNECE R152 | Minimum AEBS performance and type-approval requirements |
| ISO 26262 | Functional safety — ASIL classification, V-model process |
| ISO 14229 (UDS) | Unified Diagnostic Services implementation |
| ISO 22839 | Front vehicle collision mitigation functional requirements |
| ISO 15622 | Longitudinal control reference (ACC) |
| Euro NCAP AEB | Validation test scenarios (CCRs · CCRm · CCRb) |
| MISRA C:2012 | Embedded C coding guidelines for safety-critical systems |
| GB/T 33577-2017 | TTC threshold reference |