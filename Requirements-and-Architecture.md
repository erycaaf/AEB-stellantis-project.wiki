# Requirements and Architecture

> Based on **Software Requirements Specification v2.0** — Autonomous Emergency Braking (AEB)

---

## Table of Contents

1. [System Architecture](#1-system-architecture)
2. [Functional Requirements](#2-functional-requirements)
   - [FR-PER — Perception and Data Acquisition](#fr-per--perception-and-data-acquisition)
   - [FR-DEC — Decision Logic and Risk Calculation](#fr-dec--decision-logic-and-risk-calculation)
   - [FR-ALR — Driver Alerts](#fr-alr--driver-alerts)
   - [FR-BRK — Braking Control](#fr-brk--braking-control)
   - [FR-FSM — State Machine](#fr-fsm--state-machine)
   - [FR-COD — Software Implementation and Traceability](#fr-cod--software-implementation-and-traceability)
   - [FR-CAN — CAN Bus Interface](#fr-can--can-bus-interface)
   - [FR-UDS — UDS Diagnostics Interface](#fr-uds--uds-diagnostics-interface)
3. [Non-Functional Requirements](#3-non-functional-requirements)
   - [NFR-PERF — Performance and Real-Time](#nfr-perf--performance-and-real-time)
   - [NFR-SAF — Functional Safety](#nfr-saf--functional-safety)
   - [NFR-COD — Code Quality](#nfr-cod--code-quality)
   - [NFR-VAL — Verification and Validation](#nfr-val--verification-and-validation)
   - [NFR-POR — Portability and Maintainability](#nfr-por--portability-and-maintainability)
4. [Intervention Levels](#4-intervention-levels)
5. [Traceability](#5-traceability)

---

## 1. System Architecture

The AEB system follows a **three-layer ADAS architecture**:

<img width="1815" height="250" alt="image" src="https://github.com/user-attachments/assets/87e60e92-d5b3-4998-9124-7ecf880c8946" />

---

## 2. Functional Requirements

Requirements follow the pattern `[TYPE]-[SUBSYSTEM]-[NNN]`. Each entry includes its acceptance criterion and standard traceability.

---

### FR-PER — Perception and Data Acquisition

| ID | Requirement | Acceptance Criterion | Standard |
|---|---|---|---|
| FR-PER-001 | Acquire relative distance `d` between ego and target every cycle | Updated every 10 ms in range [0, 300] m | ISO 22839 |
| FR-PER-002 | Acquire ego vehicle speed `v_ego` every cycle | Updated every 10 ms within sensor input range | UNECE R152 |
| FR-PER-003 | Acquire relative velocity `v_rel = v_ego − v_target` every cycle | Calculated with resolution ≤ 0.1 m/s | ISO 22839 |
| FR-PER-004 | Detect brake pedal press (driver override) | Binary signal (pressed/released) updated every cycle | UNECE R152 |
| FR-PER-005 | Detect steering wheel angle for evasive manoeuvre detection | Angle value with resolution ≤ 1° | Euro NCAP |
| FR-PER-006 | Validate sensor data consistency before use in decision logic (plausibility check) | Out-of-range values rejected; rate of change validated | ISO 26262 |
| FR-PER-007 | Detect signal loss or out-of-range data; activate internal fault flag | Fault detected within 3 cycles (30 ms) of consecutive invalid data | ISO 26262 |
| FR-PER-008 | Detect accelerator pedal press (override in POST_BRAKE state) | Binary signal (pressed/released) updated every cycle | UNECE R152 |

---

### FR-DEC — Decision Logic and Risk Calculation

| ID | Requirement | Acceptance Criterion | Standard |
|---|---|---|---|
| FR-DEC-001 | Calculate TTC = `d / (v_ego − v_target)`, valid only when ego is approaching target (`v_ego > v_target`); otherwise TTC is not used for intervention | TTC accuracy within 0.05 s of ground truth in SIL | ISO 22839 |
| FR-DEC-002 | Calculate minimum braking distance `d_brake = v_ego² / (2 · a_max)` with `a_max = 6 m/s²` (equal to DECEL_L3) | `d_brake` matches analytical value within 0.5 m | Engineering decision |
| FR-DEC-003 | Use both TTC and `d_brake` as decision criteria; `d_brake ≥ d` triggers BRAKE_L3 emergency floor (when closing) | BRAKE_L3 requested when `d_brake ≥ d` and ego is approaching | Robustness |
| FR-DEC-004 | Classify intervention state into progressive levels based on TTC thresholds | State transitions match TTC thresholds in all test scenarios | GB/T 33577 |
| FR-DEC-005 | *(Removed — adaptive TTC threshold not adopted. Placeholder retained for numbering.)* | N/A | — |
| FR-DEC-006 | Deactivate intervention when driver applies brake pedal override | Autonomous braking ceases within 1 cycle after brake pedal detected | UNECE R152 |
| FR-DEC-007 | Deactivate intervention when evasive steering manoeuvre detected (angle > 5°) | Intervention ceases within 1 cycle after override detection | Engineering decision |
| FR-DEC-008 | System active only when `v_ego ∈ [2.78, 16.67] m/s` (10–60 km/h) | System remains in STANDBY outside this range | Euro NCAP CCR |
| FR-DEC-009 | *(Removed — absorbed by FR-DEC-001. Placeholder retained for numbering.)* | N/A | — |
| FR-DEC-010 | Implement hysteresis in state transitions to prevent chattering | No state oscillation in any test scenario; hysteresis ≥ 200 ms | Good control practice |
| FR-DEC-011 | Every threat detected from STANDBY shall pass through WARNING before any braking level | STANDBY → BRAKE transition never occurs directly; WARNING is mandatory | UNECE R152 |

---

### FR-ALR — Driver Alerts

| ID | Requirement | Acceptance Criterion | Standard |
|---|---|---|---|
| FR-ALR-001 | Emit visual alert (dashboard indicator) upon entering WARNING state | Visual flag activated within 1 cycle after WARNING entry | UNECE R152 |
| FR-ALR-002 | Emit audible alert (buzzer/beep) upon entering WARNING state | Audio flag activated within 1 cycle after WARNING entry | UNECE R152 |
| FR-ALR-003 | Alert shall precede any autonomous braking by at least 800 ms | Time between WARNING entry and BRAKE_L1 entry ≥ 800 ms in all scenarios | UNECE R152 |
| FR-ALR-004 | Alert ceases when system returns to STANDBY or driver takes control | Alert flags cleared within 1 cycle after state change | Usability |

---

### FR-BRK — Braking Control

| ID | Requirement | Acceptance Criterion | Standard |
|---|---|---|---|
| FR-BRK-001 | Apply progressive deceleration according to risk level (smooth transitions) | No abrupt deceleration jumps > 2 m/s² between cycles | Comfort/safety |
| FR-BRK-002 | Use a PI controller with anti-windup to achieve target deceleration | Steady-state deceleration error < 0.5 m/s² within 500 ms | Engineering decision |
| FR-BRK-003 | AEBS shall generate braking demand of at least 5.0 m/s² | Measured deceleration ≥ 5.0 m/s² during emergency phase | UNECE R152 |
| FR-BRK-004 | Longitudinal jerk limited to \|jerk\| ≤ 10 m/s³ | Measured jerk within limit in all scenarios | AEB capability |
| FR-BRK-005 | After complete stop (`v_ego < 0.01 m/s`), maintain braking for at least 2 s | Brake command > 50% for 2 s after stop | Post-stop safety |
| FR-BRK-006 | Release braking immediately when driver presses accelerator after stop | Brake released within 1 cycle after accelerator input | UNECE R152 |
| FR-BRK-007 | Brake command output is a percentage [0–100%] mapped to brake system pressure | Output clamped to [0, 100] under all conditions | Actuator interface |

---

### FR-FSM — State Machine

The AEB control logic is implemented as a **7-state Finite State Machine**. Escalation to higher intervention levels is immediate (after the mandatory 800 ms in WARNING); de-escalation requires a 200 ms debounce and is always single-step.

```mermaid
flowchart LR
    OFF(["OFF"])
    STANDBY(["STANDBY"])
    WARNING(["WARNING<br/>visual + audible alert"])
    L1(["BRAKE_L1<br/>−2 m/s²"])
    L2(["BRAKE_L2<br/>−4 m/s²"])
    L3(["BRAKE_L3<br/>−6 m/s²"])
    PB(["POST_BRAKE<br/>−6 m/s² · 2 s"])
    OFF -->|"clean system status"| STANDBY
    STANDBY -->|"sensor fault"| OFF
    STANDBY -->|"TTC ≤ 4.0 s"| WARNING
    WARNING -->|"TTC > 4.0 s for 200 ms"| STANDBY
    WARNING -->|"TTC ≤ 3.0 s + 0.8 s warning"| L1
    WARNING -->|"TTC ≤ 2.2 s + 0.8 s warning"| L2
    WARNING -->|"TTC ≤ 1.8 s + 0.8 s warning"| L3
    L1 -->|"TTC ≤ 2.2 s"| L2
    L1 -->|"TTC ≤ 1.8 s"| L3
    L1 -->|"TTC > 3.0 s for 200 ms"| WARNING
    L1 -->|"vehicle speed = 0"| PB
    L2 -->|"TTC ≤ 1.8 s"| L3
    L2 -->|"TTC > 2.2 s for 200 ms"| L1
    L2 -->|"vehicle speed = 0"| PB
    L3 -->|"TTC > 1.8 s for 200 ms"| L2
    L3 -->|"vehicle speed = 0"| PB
    PB -->|"2.0 s elapsed"| STANDBY
```

| ID | Requirement | Acceptance Criterion | Standard |
|---|---|---|---|
| FR-FSM-001 | FSM with states: OFF, STANDBY, WARNING, BRAKE_L1, BRAKE_L2, BRAKE_L3, POST_BRAKE | All 7 states reachable in test scenarios | Stateflow |
| FR-FSM-002 | OFF state: system disabled (AEB switch off or fault detected); zero brake command | Zero brake command in OFF state | Safety |
| FR-FSM-003 | POST_BRAKE activated after full stop, maintaining residual braking | POST_BRAKE entered only when `v_ego` reaches 0 | Safety |
| FR-FSM-004 | Escalation immediate; de-escalation with minimum 200 ms debounce | Escalation < 10 ms; de-escalation ≥ 200 ms in SIL | Anti-chattering |
| FR-FSM-005 | Any state transitions to OFF on critical fault detection (fail-safe) | OFF reached within 1 cycle after fault, from any state | ISO 26262 |
| FR-FSM-006 | In POST_BRAKE, only accelerator pedal constitutes driver override; brake pedal and steering do NOT trigger override; system returns to STANDBY on accelerator press or after 2.0 s hold timeout | System remains in POST_BRAKE when brake or steering applied; returns to STANDBY only with accelerator or after 2.0 s | Engineering decision |

---

### FR-COD — Software Implementation and Traceability

| ID | Requirement | Acceptance Criterion | Standard |
|---|---|---|---|
| FR-COD-001 | Embedded C code manually implemented based on validated Simulink/Stateflow model; structural correspondence maintained between model blocks and C functions | Code compiles with GCC without errors or warnings | Modelling course |
| FR-COD-002 | C code reproduces Simulink model behaviour with max stopping distance tolerance of 2.0 m | Back-to-back test: \|Δd_stop\| < 2.0 m for all scenarios | Engineering decision |
| FR-COD-003 | Bidirectional traceability between requirements, model blocks, and C functions | Traceability matrix maintained and reviewed | ISO 26262 |

---

### FR-CAN — CAN Bus Interface

| ID | Requirement | Acceptance Criterion | Standard |
|---|---|---|---|
| FR-CAN-001 | Transmit ego vehicle dynamics (at minimum: ego speed) via dedicated CAN message at fixed cycle time | Frame transmitted every 50 ms with valid signal values | System integration |
| FR-CAN-002 | Receive radar target data (at minimum: relative distance and relative speed) via dedicated CAN messages | Frame received and decoded every 20 ms with valid signal values | FR-PER-001, FR-PER-003 |
| FR-CAN-003 | CAN signals encoded per DBC file (message ID, bit position, scaling, offset, signal length) | All signals encoded/decoded according to DBC definition | Engineering decision |
| FR-CAN-004 | CAN network operates at 500 kbit/s | All ECUs configured for 500 kbit/s; no frame errors under nominal conditions | System integration |

---

### FR-UDS — UDS Diagnostics Interface

| ID | Requirement | Acceptance Criterion | Standard |
|---|---|---|---|
| FR-UDS-001 | Support ReadDataByIdentifier (SID 0x22): TTC (DID 0xF100), FSM state (DID 0xF101), brake pressure (DID 0xF102) | Requested DID values returned in valid positive response within one cycle | ISO 14229 |
| FR-UDS-002 | Detect and store DTCs: sensor fault (C1001), CRC error (C1004), actuator fault (C1006) | DTC set on fault detection; retained until cleared | ISO 26262 |
| FR-UDS-003 | Support ClearDiagnosticInformation (SID 0x14) to reset all stored DTCs | All DTCs cleared; confirmed by subsequent diagnostic readback within one cycle | ISO 14229 |
| FR-UDS-004 | Support RoutineControl (SID 0x31, routine 0x0301) to enable/disable AEB | AEB enable state updated within one cycle; reflected in FSM behaviour | UC-06 |
| FR-UDS-005 | Process UDS diagnostic requests and provide responses via CAN per defined message structure | Valid requests generate correct diagnostic responses within one cycle | ISO 14229 |

---

## 3. Non-Functional Requirements

### NFR-PERF — Performance and Real-Time

| ID | Requirement | Value | Justification |
|---|---|---|---|
| NFR-PERF-001 | AEB algorithm execution cycle | 10 ms (100 Hz) | Safety-critical ADAS requirement |
| NFR-PERF-002 | Worst Case Execution Time (WCET) | < 5 ms | Must complete within half the cycle |
| NFR-PERF-003 | Maximum sensor-to-actuator latency | < 150 ms | 150 ms ≈ 1.7 m at 40 km/h |
| NFR-PERF-004 | Alert response time | < 200 ms | Alert perceptibility |
| NFR-PERF-005 | Time between WARNING and first braking | ≥ 800 ms | UNECE R152 — driver reaction time |

---

### NFR-SAF — Functional Safety

| ID | Requirement | Justification |
|---|---|---|
| NFR-SAF-001 | ASIL B classification (S3 × E4 × C2) | ISO 26262 HARA |
| NFR-SAF-002 | Fail-safe mode: disable AEB and alert driver on fault | ISO 26262 — safe state = system off + notification |
| NFR-SAF-003 | Sensor fault shall not result in spurious braking | Prevent secondary rear-end collision risk |
| NFR-SAF-004 | Power-on self-test at initialisation | ISO 26262 diagnostics |
| NFR-SAF-005 | Sensor fault detection within 3 execution cycles (30 ms) | Rapid response to sensor degradation |

---

### NFR-COD — Code Quality

| ID | Requirement | Justification |
|---|---|---|
| NFR-COD-001 | MISRA C:2012 compliance — mandatory rules 100%; required rules with justified deviations | Safety-critical coding standard |
| NFR-COD-002 | Prohibited: `malloc`/`free`, recursion, dynamic function pointers | Critical MISRA C rules |
| NFR-COD-003 | All variables initialised before use | MISRA C Rule 9.1 |
| NFR-COD-004 | No dead code or unused variables | MISRA C Rule 2.2 |
| NFR-COD-005 | Exclusive use of fixed-width types (`int8_t`, `uint16_t`, `float32_t`, etc.) | Cross-platform portability |
| NFR-COD-006 | Statement coverage in unit tests ≥ 80% | ISO 26262 ASIL B target |
| NFR-COD-007 | Branch/decision coverage in unit tests ≥ 60% | ISO 26262 ASIL B target |

---

### NFR-VAL — Verification and Validation

| ID | Requirement | Acceptance Criterion |
|---|---|---|
| NFR-VAL-001 | CCRs: ego at 40 km/h, stationary target | Complete stop OR residual speed < 5 km/h |
| NFR-VAL-002 | CCRm: ego at 50 km/h, target at 20 km/h | Collision avoided OR impact speed reduced ≥ 20 km/h |
| NFR-VAL-003 | CCRb: ego at 50 km/h, target decelerating at −2 m/s² | Collision avoided OR impact speed < 15 km/h |
| NFR-VAL-004 | Measure per scenario: final distance, residual speed, % speed reduction | All metrics recorded and reported |
| NFR-VAL-005 | SIL test: C code running against plant model | All 3 scenarios pass acceptance criteria |
| NFR-VAL-006 | 3D Gazebo simulation demonstration for at least 1 scenario | Visual demonstration + recorded data |
| NFR-VAL-007 | Back-to-back test: Simulink vs C code equivalence | Stopping distance Δ < 2.0 m for all scenarios |

---

### NFR-POR — Portability and Maintainability

| ID | Requirement | Category |
|---|---|---|
| NFR-POR-001 | C code shall be platform-independent; compilable with GCC and testable on PC | Portability |
| NFR-POR-002 | Calibration parameters separated from logic in `aeb_config.h` | Maintainability |
| NFR-POR-003 | Modular architecture with well-defined interfaces between layers (Perception · Decision · Execution) | AUTOSAR-like |

---

## 4. Intervention Levels

| Level | TTC Criterion | Action | Deceleration | Distance Floor |
|---|---|---|---|---|
| STANDBY | TTC > 4.0 s | No action | 0 m/s² | — |
| WARNING | TTC ≤ 4.0 s | Visual + audible alert | 0 m/s² | — |
| BRAKE_L1 | TTC ≤ 3.0 s | Light pre-braking | −2 m/s² | ≤ 20 m |
| BRAKE_L2 | TTC ≤ 2.2 s | Partial braking | −4 m/s² | ≤ 10 m |
| BRAKE_L3 | TTC ≤ 1.8 s or `d_brake ≥ d` | Full emergency braking | −6 m/s² | ≤ 5 m |
| POST_BRAKE | `v_ego < 0.01 m/s` | Brake hold (2 s) | −6 m/s² | — |

The **distance floor** condition ensures the braking level is not reduced when the target is physically close and the ego vehicle is still approaching (`is_closing = true`), regardless of TTC improvement.

---

## 5. Traceability

### Use Cases → System Requirements

| Use Case | Description | System Requirements |
|---|---|---|
| UC-01 | Detect collision risk | FR-PER-001, 002, 003, 007 · FR-DEC-001, 002, 003, 011 · FR-CAN-002 |
| UC-02 | Alert the driver | FR-ALR-001, 002, 003, 004 |
| UC-03 | Apply autonomous braking | FR-DEC-003, 004, 011 · FR-BRK-001, 002, 003, 007 |
| UC-04 | Driver override | FR-PER-004, 005, 008 · FR-DEC-006, 007 · FR-FSM-006 |
| UC-05 | Manage system faults | FR-PER-007 · FR-FSM-005 · FR-CAN-004 · FR-UDS-002, 005 |
| UC-06 | Enable/Disable AEB | FR-FSM-001, 002 · FR-UDS-004 |
| UC-07 | Maintain brake after stop | FR-BRK-005, 006 · FR-FSM-003, 006 |

### System Requirements → Software Modules

| Requirement Group | SW Module | SW Requirement |
|---|---|---|
| FR-PER-001..008 | `aeb_perception.c` | FR-COD-001 |
| FR-DEC-001..003 | `aeb_ttc.c` | FR-COD-001, FR-COD-002 |
| FR-DEC-004..011 | `aeb_fsm.c` | FR-COD-001, FR-COD-002 |
| FR-ALR-001..004 | `aeb_alert.c` | FR-COD-001 |
| FR-BRK-001..007 | `aeb_pid.c` | FR-COD-001, FR-COD-002 |
| FR-FSM-001..006 | `aeb_fsm.c` | FR-COD-001, FR-COD-003 |
| FR-CAN-001..004 | `aeb_can.c` | FR-COD-001, FR-COD-003 |
| FR-UDS-001..005 | `aeb_uds.c` | FR-COD-001, FR-COD-003 |

### Functional Requirement Interdependencies

| Group | Provides | Consumes from | Required by |
|---|---|---|---|
| FR-PER | Validated sensor data (`d`, `v_ego`, `v_target`, pedals, angle) | External sensors via CAN | FR-DEC, FR-FSM |
| FR-CAN | CAN frames (ego TX, target RX), timeout flag | FR-PER (data source) | FR-PER, FR-UDS |
| FR-DEC | TTC, `d_brake`, risk level, override flags, `is_closing` | FR-PER, FR-CAN | FR-FSM, FR-ALR |
| FR-FSM | Current state, target deceleration, distance floors | FR-DEC, FR-PER | FR-BRK, FR-ALR |
| FR-ALR | Visual/audible alert signals | FR-FSM | External HMI |
| FR-BRK | Brake command [0–100%] | FR-FSM | External actuator |
| FR-COD | Generated C code, traceability matrix | FR-PER, FR-DEC, FR-FSM, FR-BRK | NFR-VAL (tests) |
| FR-UDS | DTC storage, live DIDs, `aeb_enabled`, fault lamp | FR-CAN (timeout), FR-FSM | External tester |

---

*← [Home](Home) · [System Modeling and Design Decisions](System-Modeling-and-Design-Decisions) →*
