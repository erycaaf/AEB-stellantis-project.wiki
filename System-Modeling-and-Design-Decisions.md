# System Modeling and Design Decisions

> Simulink/Stateflow model — AEB system · SRS v2.0

---

## Table of Contents

1. [Modeling Approach](#1-modeling-approach)
2. [Perception Layer](#2-perception-layer)
3. [Decision Layer](#3-decision-layer)
   - [TTC and Braking Distance](#ttc-and-braking-distance-dd-ttc)
   - [Driver Override Detection](#driver-override-detection-dd-drv)
   - [FSM Logic](#fsm-logic-dd-fsm)
   - [Alert Map](#alert-map-dd-alt)
4. [CAN Interface](#4-can-interface-dd-can)
5. [UDS Diagnostics Server](#5-uds-diagnostics-server-dd-uds)
6. [Plant Model](#6-plant-model-dd-plant)
7. [Design Decisions Summary](#7-design-decisions-summary)

---

## 1. Modeling Approach

The AEB system is developed using **Model-Based Development (MBD)** in Simulink and Stateflow. Each functional block is implemented as a MATLAB Function block (EML chart) inside a Stateflow machine, with a clear correspondence between model blocks and C source files in the embedded implementation.

| Stateflow chart | Simulink path | Sample time |
|---|---|---|
| `lidar_fault_detect` | `Perception/LidarFault` | 1 ms |
| `radar_fault_detect` | `Perception/RadarFault` | 1 ms |
| `kalman_fusion` | `Perception/KalmanFusion` | 1 ms |
| `TTC_Logic` | `Controller/TTC_Calc/TTC_Logic` | inherited |
| `Override_Det` | `Controller/Driver_Override/Override_Det` | inherited |
| `FSM_Logic` | `Controller/AEB_FSM/FSM_Logic` | 10 ms |
| `Alert_Map` | `Controller/Alert_Logic/Alert_Map` | inherited |
| `PID_Logic` | `Controller/PID_Brake/PID_Logic` | 10 ms |
| `UDS_Server` | `UDS/MATLAB Function` | 10 ms |

The perception charts run at **1 ms** to match the sensor data rate. The FSM and PID run at **10 ms** (100 Hz), the main AEB execution cycle. Combinational blocks (TTC, Alert, Override) inherit the rate from their callers.

---

## 2. Perception Layer

### Sensor Signal Modeling

> **DD-PER-01:** Each sensor signal is modelled with an **independent chain of delay, noise, ZOH, and saturation** before being fed to the fault detector and Kalman filter. This isolates sensor-specific characteristics and allows independent tuning of noise parameters per sensor without coupling the models.

### Sensor Fault Detection

Two independent fault detectors run in parallel — one for the ToF LiDAR and one for the FMCW radar.

> **DD-PER-03:** Fault detection is performed **independently per sensor** with a **3-cycle debounce latch**: the counter increments on each bad cycle and resets on any good cycle. A fault is declared only after 3 consecutive bad cycles (30 ms), satisfying FR-PER-007 and NFR-SAF-005. Per-sensor independence means a radar fault does not immediately invalidate LiDAR data — the Kalman filter continues in degraded mode.

**LiDAR fault detector** (`lidar_fault_detect`) — range-only sensor:

| Check | Condition | Threshold |
|---|---|---|
| Range plausibility | `d_l < 1.0` or `d_l > 100.0` m | Static bounds |
| Rate of change | `\|d_l − d_l_prev\| > 10.0` m/cycle | `DIST_ROC = 10.0` |

**Radar fault detector** (`radar_fault_detect`) — range + Doppler velocity:

| Check | Condition | Threshold |
|---|---|---|
| Range plausibility | `d_r < 0.5` or `d_r > 200.0` m | Static bounds |
| Velocity plausibility | `\|vr_r\| > 50.0` m/s | Static bound |
| Range rate of change | `\|d_r − d_r_prev\| > 10.0` m/cycle | `DIST_ROC = 10.0` |
| Velocity rate of change | `\|vr_r − vr_r_prev\| > 2.0` m/s per cycle | `VEL_ROC = 2.0` |

### Kalman Sensor Fusion

> **DD-PER-02:** A **discrete 1D Kalman Filter with sequential updates** fuses LiDAR range and radar range+velocity into a single validated output. Sequential (rather than joint) updates allow graceful degradation: if one sensor fails its fault check, its update step is simply skipped while the other continues to correct the prediction.

Filter state: `x = [distance; rel_speed]` — constant-relative-velocity process model:

```
F = [1, −DT; 0, 1]       DT = 0.001 s
Q = diag([1e-4, 1e-5])   process noise
P₀ = diag([1.0, 0.25])   initial covariance
```

Sequential measurement updates (when both sensors available):

1. **LiDAR** — range only: `H_l = [1, 0]`, `R_l = 0.0025` (σ = 0.05 m)
2. **Radar** — range + Doppler: `H_r = eye(2)`, `R_r = diag([0.09, 0.01])` (σ_d = 0.3 m, σ_v = 0.1 m/s)

Confidence output by sensor availability:

| Condition | `conf_out` |
|---|---|
| Both radar and LiDAR valid | `1.0 × (1 − trace(P)/2)` |
| Radar only | `0.7 × (1 − trace(P)/2)` |
| LiDAR only | `0.5 × (1 − trace(P)/2)` |
| Both failed | `0.0` — predict-only, no update |

The FSM uses `confidence < 1` as the fail-safe trigger → OFF (FR-FSM-005). Physical output limits: distance ∈ [0.5, 300] m, relative speed ∈ [−50, 50] m/s.

### Driver Inputs

> **DD-PER-04:** Driver input signals (brake pedal, steering angle) are passed through to the decision layer **without noise modelling** — treated as clean digital or low-noise signals from the vehicle network. The accelerator pedal is **excluded from the perception layer entirely**; it is evaluated directly inside the FSM within the POST_BRAKE state only (see DD-DRV-01).

---

## 3. Decision Layer

### TTC and Braking Distance (DD-TTC)

`TTC_Logic` computes three outputs every cycle:

```
v_rel      = v_ego − v_target
is_closing = (v_rel > 0)

if v_rel > 0.5 m/s:
    TTC = distance / v_rel        [clamped to TTC_MAX]
else:
    TTC = TTC_MAX

d_brake = v_ego² / (2 × DECEL_L3)
```

> **DD-TTC-01:** TTC is **clamped to `TTC_MAX = 10.0 s`** to avoid excessively large or infinite values when the closing speed is very small. This keeps downstream threshold comparisons well-behaved and prevents floating-point issues in edge cases.

> **DD-TTC-02:** `d_brake` uses **`DECEL_L3 = 6.0 m/s²`** in the denominator — the maximum achievable deceleration. This gives the most conservative (shortest) stopping distance estimate. The condition `d_brake ≥ distance` means "the ego vehicle cannot stop before the target even under full emergency braking," which is the most unambiguous trigger for forcing BRAKE_L3 regardless of TTC.

### Driver Override Detection (DD-DRV)

`Override_Det` is a pure combinational block with no persistent state:

```
override_active = (brake_pedal ≠ 0) OR (|steering_angle| > 5.0°)
```

> **DD-DRV-01:** The **accelerator pedal is ignored during active intervention** and only evaluated inside the POST_BRAKE block of the FSM. Including it in `Override_Det` would risk aborting an active emergency braking intervention if the driver accidentally touches the accelerator — a safety hazard. The FSM handles it in isolation where it is the only valid override signal (FR-FSM-006).

> **DD-DRV-02:** A detected override **returns the FSM to STANDBY** — it cancels the current intervention but does not disable the AEB system. The system resumes monitoring immediately and can re-escalate if the threat persists. Disabling the system on override would leave the driver unprotected if the override was unintentional.

### FSM Logic (DD-FSM)

`FSM_Logic` is the central decision block. Evaluation priority each cycle:

| Priority | Condition | Action |
|---|---|---|
| 1 | `confidence < 1` — sensor fault | → OFF immediately |
| 2 | `aeb_en = false` — disabled via UDS / InfoCenter | → OFF immediately |
| 3 | `v_ego` outside [2.78, 16.67] m/s | → STANDBY (with floor exceptions) |
| 4 | `override = true` and state ≥ WARNING | → STANDBY immediately |
| 5 | Normal threat evaluation | Compute desired state via TTC + distance floor |

Threat evaluation and distance floors:

```
if not is_closing:              desired = STANDBY
elif TTC ≤ 1.8 s
  OR d_brake ≥ distance:       desired = BRAKE_L3
elif TTC ≤ 2.2 s:              desired = BRAKE_L2
elif TTC ≤ 3.0 s:              desired = BRAKE_L1
elif TTC ≤ 4.0 s:              desired = WARNING
else:                           desired = STANDBY

Distance floor (when is_closing):
  distance ≤  5 m  →  desired = max(desired, BRAKE_L3)
  distance ≤ 10 m  →  desired = max(desired, BRAKE_L2)
  distance ≤ 20 m  →  desired = max(desired, BRAKE_L1)
```

> **DD-FSM-01:** The **WARNING accumulator threshold is 0.8 s** (`WARN_MIN`). The FSM accumulates time spent in WARNING and only allows escalation to a braking level after this minimum has elapsed, satisfying the UNECE R152 driver reaction time requirement (FR-ALR-003). The accumulator resets to zero on return to STANDBY.

> **DD-FSM-02:** **Debounce of 0.2 s applies only to de-escalation; escalation is immediate.** Asymmetric timing prevents two distinct failure modes: delayed escalation in a genuine emergency (unsafe) and chattering between states when TTC hovers near a threshold (nuisance / unsafe).

> **DD-FSM-03:** **POST_BRAKE holds BRAKE_L3 deceleration (−6 m/s²) for 2.0 s** after the vehicle reaches a complete stop (`v_ego < 0.01 m/s`). This ensures the vehicle remains stationary and prevents roll-away on slopes before the driver has time to engage the parking brake or manual hold.

> **DD-FSM-04:** The transition from any braking state to POST_BRAKE is **direct when `v_ego` reaches zero**, without waiting for de-escalation debounce or intermediate states. Since the vehicle has stopped there is no safety reason to delay — the vehicle cannot accelerate back up through the thresholds without explicit driver input.

### Alert Map (DD-ALT)

`Alert_Map` is a stateless mapping from FSM state to alert signals:

| FSM state | `alert_type` | `alert_active` | `buzzer_cmd` |
|---|---|---|---|
| OFF (0), STANDBY (1) | NONE (0) | 0 | Off (0) |
| WARNING (2) | BOTH (3) | 1 | SingleBeep (1) |
| BRAKE_L1 (3) | BOTH (3) | 1 | DoubleBeep (2) |
| BRAKE_L2 (4) | BOTH (3) | 1 | FastPulse (4) |
| BRAKE_L3 (5) | BOTH (3) | 1 | ContinuousBeep (3) |
| POST_BRAKE (6) | NONE (0) | 0 | Off (0) |

> **DD-ALT-01:** `BuzzerCmd` is encoded as an **integer (0–4) aligned with the `AEB_Alert` CAN message**: `0=Off`, `1=SingleBeep`, `2=DoubleBeep`, `3=ContinuousBeep`, `4=FastPulse`. The encoding maps directly to the DBC signal values, eliminating any translation layer between the model output and the CAN frame. POST_BRAKE is silent — FR-ALR-005 was removed in SRS v2.

---

## 4. CAN Interface (DD-CAN)

> **DD-CAN-01:** The CAN network uses **5 separate DBC messages by functional domain** rather than a single consolidated frame. Separation allows independent cycle times per message, independent receiver filtering, and easier extension without breaking existing frame layouts.

| Message | Direction | Cycle time | Key signals |
|---|---|---|---|
| `EgoVehicle_Data` | TX | 50 ms | ego speed, acceleration |
| `Radar_Target` | RX | 20 ms | relative distance, relative speed |
| `AEB_BrakeCmd` | TX | 10 ms | brake %, AliveCounter, CRC |
| `AEB_Alert` | TX | 10 ms | alert type, buzzer cmd |
| `UDS_Request / UDS_Response` | RX / TX | on demand | SID, DID, data bytes |

> **DD-CAN-02:** DBC **scale factors and offsets are used verbatim without modification** in the model. Signal values are encoded and decoded using the exact factor/offset pairs from the DBC file, ensuring bit-level compatibility with any other ECU on the network without manual conversion in model logic.

> **DD-CAN-03:** `AEB_BrakeCmd` includes an **AliveCounter and CRC** field in compliance with ISO 26262 communication safety requirements. The AliveCounter increments each cycle to allow receivers to detect missed frames; the CRC covers the payload to detect transmission errors, satisfying FR-CAN-003 and NFR-SAF network integrity requirements.

---

## 5. UDS Diagnostics Server (DD-UDS)

`UDS_Server` runs at 10 ms and processes ISO 14229 requests received via CAN. Four persistent memory variables maintain state across cycles: `aeb_enabled_mem`, `dtc_sensor_mem`, `dtc_crc_mem`, `dtc_actuator_mem`.

Continuous fault monitoring (every cycle, independent of incoming requests):

```
if sensor_fault ≠ 0    →  dtc_sensor_mem   = 1   (C1001)
if crc_error    ≠ 0    →  dtc_crc_mem      = 1   (C1004)
if actuator_fault ≠ 0  →  dtc_actuator_mem = 1   (C1006)
fault_lamp = (dtc_count > 0)
```

> **DD-UDS-01:** DTC storage is **immediate — no debounce**. Any single cycle in which a fault condition is detected sets the corresponding DTC permanently (until cleared via SID 0x14). This is conservative by design: transient faults that self-clear are still recorded, giving full visibility of intermittent failures to the maintenance technician.

> **DD-UDS-02:** The `aeb_enabled` flag **controls the FSM directly via a persistent variable**, evaluated at FSM priority 2 — immediately after sensor fault, before any other logic. A disable command via RoutineControl (SID 0x31 / routine 0x0301) takes effect within one execution cycle; the FSM transitions to OFF without waiting for any timeout or state debounce.

> **DD-UDS-03:** All unsupported SIDs and DIDs generate a **negative response `0x7F`** per ISO 14229: `0x31` (Request Out of Range) for unknown DIDs within a supported SID, and `0x11` (Service Not Supported) for unknown SIDs. This ensures the diagnostic tester always receives a well-formed response and can distinguish "unknown service" from "unknown parameter."

Supported services:

| SID | Service | DID / Routine | Response |
|---|---|---|---|
| `0x22` | ReadDataByIdentifier | `0xF100` — TTC | TTC × 100 as `uint16`, LSB first |
| `0x22` | ReadDataByIdentifier | `0xF101` — FSM state | State as 1 byte |
| `0x22` | ReadDataByIdentifier | `0xF102` — brake pressure | Pressure × 10 as `uint16`, LSB first |
| `0x14` | ClearDiagnosticInformation | — | Clears all DTCs; responds `0x54` |
| `0x31` | RoutineControl | `0x0301` enable/disable AEB | `value=1` enables, `value=0` disables; responds `0x71` |

---

## 6. Plant Model (DD-PLANT)

The plant model simulates vehicle dynamics and actuator behaviour for closed-loop MIL/SIL validation. It is not part of the embedded controller.

> **DD-PLANT-01:** The brake actuator is modelled as a **first-order lag plus transport delay**, not a full electro-hydraulic model. This captures the dominant actuator dynamics (pressure build-up time constant and hydraulic latency) without the complexity of a full hydraulic circuit, which is out of scope for this project.

> **DD-PLANT-02:** The longitudinal vehicle model is **1-D**, including aerodynamic drag, rolling resistance, and road grade, but without tyre dynamics or load transfer. This is sufficient for the straight-line rear-end collision scenarios (CCRs, CCRm, CCRb) targeted by the project.

> **DD-PLANT-03:** The tyre friction coefficient µ is **not modelled explicitly**. Maximum deceleration capability is bounded implicitly by `BRAKE_MAX_DECEL = 10 m/s²` in the plant saturation. This avoids the need for a full tyre model while preserving a physically meaningful deceleration ceiling.

> **DD-PLANT-04:** The initial gap for each CCRs scenario is **dimensioned to provide approximately 7.2 s of initial TTC**, not a fixed distance. This ensures the scenario starts well outside the WARNING zone regardless of ego speed, giving the system a full activation sequence to exercise from STANDBY through all braking levels.

> **DD-PLANT-05:** The plant uses a **fixed-step 1 ms solver (ode4 / Runge-Kutta 4)**, which is 10× faster than the 10 ms controller cycle. This oversampling ensures accurate integration of actuator lag and vehicle dynamics between controller updates and avoids aliasing artefacts in the closed-loop response.

> **DD-PLANT-06:** Plant outputs are **fed directly back to the controller inputs**, forming a **complete closed loop**. There is no open-loop pre-recorded input — the controller drives the plant and receives actual simulated vehicle states each cycle. This is the correct MIL configuration for validating closed-loop behaviour against the NFR-VAL scenarios.

---

## 7. Design Decisions Summary

| ID | Subsystem | Decision | Requirement |
|---|---|---|---|
| DD-PER-01 | Perception | Independent sensor signal chain: delay → noise → ZOH → saturation | FR-PER-006 |
| DD-PER-02 | Perception | Discrete Kalman filter with sequential LiDAR → Radar updates | FR-PER-001, FR-PER-003 |
| DD-PER-03 | Perception | Independent per-sensor fault detection with 3-cycle debounce latch | FR-PER-007, NFR-SAF-005 |
| DD-PER-04 | Perception | Driver inputs passed without noise; `accel_pedal` excluded from perception layer | FR-PER-004, FR-PER-008 |
| DD-TTC-01 | TTC_Calc | TTC clamped to 10.0 s to avoid excessively large values | FR-DEC-001 |
| DD-TTC-02 | TTC_Calc | `d_brake` uses `DECEL_L3` for most conservative stopping distance estimate | FR-DEC-002, FR-DEC-003 |
| DD-DRV-01 | Driver Override | `accel_pedal` ignored during active intervention; evaluated only in POST_BRAKE | FR-FSM-006, FR-PER-008 |
| DD-DRV-02 | Driver Override | Override returns FSM to STANDBY — cancels intervention, does not disable system | FR-DEC-006, FR-DEC-007 |
| DD-FSM-01 | FSM | WARNING accumulator threshold: 0.8 s before any braking level | FR-ALR-003, FR-DEC-011 |
| DD-FSM-02 | FSM | De-escalation debounce: 0.2 s; escalation is immediate | FR-DEC-010, FR-FSM-004 |
| DD-FSM-03 | FSM | POST_BRAKE holds BRAKE_L3 deceleration for 2.0 s after full stop | FR-FSM-003, FR-BRK-005 |
| DD-FSM-04 | FSM | Direct BRAKE_Lx → POST_BRAKE on `v_ego = 0`, no de-escalation debounce | FR-FSM-003 |
| DD-ALT-01 | Alert Logic | `BuzzerCmd` encoded as integer (0–4) aligned with `AEB_Alert` CAN message | FR-ALR-001, FR-ALR-002 |
| DD-CAN-01 | CAN | 5 separate DBC messages by functional domain instead of one consolidated frame | FR-CAN-001, FR-CAN-002 |
| DD-CAN-02 | CAN | DBC scale factors and offsets used verbatim without modification | FR-CAN-003 |
| DD-CAN-03 | CAN | `AEB_BrakeCmd` includes AliveCounter and CRC per ISO 26262 | FR-CAN-003, NFR-SAF |
| DD-UDS-01 | UDS | DTC storage immediate, no debounce — any fault cycle is recorded | FR-UDS-002 |
| DD-UDS-02 | UDS | `aeb_enabled` controls FSM at priority 2 via persistent variable | FR-UDS-004, FR-FSM-002 |
| DD-UDS-03 | UDS | Negative response `0x7F` for all unsupported SIDs and DIDs per ISO 14229 | FR-UDS-005 |
| DD-PLANT-01 | Plant | Brake actuator: first-order lag + transport delay | NFR-VAL |
| DD-PLANT-02 | Plant | 1-D longitudinal model: drag + rolling resistance + grade; no tyre dynamics | NFR-VAL |
| DD-PLANT-03 | Plant | µ not modelled explicitly; max deceleration bounded by `BRAKE_MAX_DECEL = 10 m/s²` | NFR-VAL |
| DD-PLANT-04 | Plant | Initial CCRs gap dimensioned for ~7.2 s initial TTC, not fixed distance | NFR-VAL-001 |
| DD-PLANT-05 | Plant | Fixed-step 1 ms solver (ode4), 10× faster than controller cycle | NFR-VAL-005 |
| DD-PLANT-06 | Plant | Full closed loop — plant outputs fed directly back to controller inputs | NFR-VAL-005, NFR-VAL-007 |

---

*← [Requirements and Architecture](Requirements-and-Architecture) · [C Implementation and Unit Tests](C-Implementation-and-Unit-Tests) →*
