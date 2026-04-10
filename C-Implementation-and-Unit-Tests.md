> Embedded C implementation — AEB system · SRS v2.0 · MISRA C:2012

---

## Table of Contents

1. [Software Modules](#1-software-modules)
2. [MISRA C:2012 Compliance](#2-misra-c2012-compliance)
3. [Test Framework and Coverage Targets](#3-test-framework-and-coverage-targets)
4. [Unit Tests — Perception](#4-unit-tests--perception)
5. [Unit Tests — CAN Interface](#5-unit-tests--can-interface)
6. [Unit Tests — TTC and FSM](#6-unit-tests--ttc-and-fsm)
7. [Unit Tests — UDS Diagnostics](#7-unit-tests--uds-diagnostics)
8. [Unit Tests — Alert and PID](#8-unit-tests--alert-and-pid)

---

## 1. Software Modules

The embedded C implementation is structured in a modular AUTOSAR-like architecture. Each module corresponds to a Stateflow chart in the Simulink model (FR-COD-001), enabling bidirectional traceability between model blocks and C functions (FR-COD-003).

| Module | Files | Layer | Responsibility |
|---|---|---|---|
| Perception | `aeb_perception.c/.h` | Perception | Sensor fault detection, Kalman fusion, CAN timeout |
| TTC Calculator | `aeb_ttc.c/.h` | Decision | TTC and braking distance computation |
| State Machine | `aeb_fsm.c/.h` | Decision | 7-state FSM transitions and distance floors |
| Alert | `aeb_alert.c/.h` | Execution | Driver alert signal generation |
| PID Controller | `aeb_pid.c/.h` | Execution | PI brake actuator with anti-windup and jerk limiting |
| CAN Interface | `aeb_can.c/.h` | Interface | CAN frame encoding/decoding and timeout detection |
| UDS Diagnostics | `aeb_uds.c/.h` | Interface | UDS services: ReadDataByIdentifier, DTC, RoutineControl |
| Core | `aeb_core.c/.h` | Integration | Main execution cycle orchestration (10 ms) |
| Configuration | `aeb_config.h` | — | All calibration parameters, separated from logic (NFR-POR-002) |
| Types | `aeb_types.h` | — | Shared fixed-width type definitions |

All calibration parameters (TTC thresholds, deceleration targets, speed bounds, timing constants) are defined exclusively in `aeb_config.h` and never hardcoded in source files, satisfying NFR-POR-002.

---

## 2. MISRA C:2012 Compliance

The implementation targets full compliance with MISRA C:2012 mandatory rules and justified deviations for required rules (NFR-COD-001).

| Rule | Constraint | NFR |
|---|---|---|
| No dynamic memory allocation | `malloc`/`free` prohibited | NFR-COD-002 |
| No recursion | All call graphs are acyclic | NFR-COD-002 |
| No dynamic function pointers | All function calls are static | NFR-COD-002 |
| Variables initialised before use | Enforced by static analysis | NFR-COD-003 |
| No dead code or unused variables | Enforced by compiler warnings + review | NFR-COD-004 |
| Fixed-width types only | `int8_t`, `uint16_t`, `float32_t`, etc. — no `int`, `float` | NFR-COD-005 |

---

## 3. Test Framework and Coverage Targets

Unit tests are implemented using the **Unity** framework. Each test file corresponds to one module. Tests are compiled and executed on the host PC (NFR-POR-001), enabling fast SIL-level regression without target hardware.

| Coverage metric | Target | Standard basis |
|---|---|---|
| Statement coverage | ≥ 80% | NFR-COD-006 · ISO 26262 ASIL B |
| Branch / decision coverage | ≥ 60% | NFR-COD-007 · ISO 26262 ASIL B |

---

## 4. Unit Tests — Perception

**Module:** `aeb_perception.c` · **Requirements:** FR-PER-001..008, NFR-SAF-005

| Test | Function | Requirement(s) | Verification objective | CHECKs |
|---|---|---|---|---|
| 1 | `test_lidar_no_fault_before_latch` | FR-PER-006, FR-PER-007 | LiDAR: no latch before 3 consecutive bad cycles | 1 |
| 2 | `test_lidar_fault_latches_at_cycle3` | FR-PER-006, FR-PER-007 | LiDAR: fault latches exactly at cycle 3 | 1 |
| 3 | `test_lidar_counter_resets_on_good_frame` | FR-PER-006, FR-PER-007 | LiDAR: counter resets on good frame before latch | 1 |
| 4 | `test_radar_fault_latches_at_cycle3` | FR-PER-006, FR-PER-007 | Radar: fault latches exactly at cycle 3 (out-of-range) | 1 |
| 5 | `test_radar_no_fault_single_bad_vr` | FR-PER-006, FR-PER-007 | Radar: single cycle with \|vr\| > 50 does not latch | 1 |
| 6 | `test_can_timeout_sets_fault_flags` | FR-PER-007 | CAN timeout sets CAN_TO + LIDAR + RADAR bits, conf = 0 | 4 |
| 7 | `test_kalman_convergence` | FR-PER-001, FR-PER-003 | Kalman converges to 30 m within 50 cycles | 1 |
| 8 | `test_output_clamp_min_distance` | FR-PER-001 | Output distance ≥ DIST_MIN_OUTPUT (0.5 m) | 1 |
| 9 | `test_output_clamp_max_distance` | FR-PER-001 | Output distance ≤ DIST_MAX_OUTPUT (300 m) | 1 |
| 10 | `test_fault_injection_disables_sensors` | FR-PER-007, NFR-SAF-005 | `fi = 1` sets fault_flag (LiDAR + Radar) and confidence = 0.0 | 3 |
| 11 | `test_confidence_both_sensors_gt_one_sensor` | Derived | Confidence with both sensors ≥ confidence with one sensor | 1 |
| 12 | `test_no_fault_on_good_data` | FR-PER-006 | 20 cycles of good data produce no fault_flag | 1 |
| 13 | `test_output_clamp_rel_velocity` | FR-PER-003 | Relative velocity within [−MAX_REL_VEL, MAX_REL_VEL] | 1 |
| 14 | `test_ego_velocity_passthrough` | FR-PER-002 | `v_ego` passed through directly from input to output | 1 |
| 15 | `test_lidar_roc_triggers_counter` | FR-PER-006 | LiDAR: ROC > 10 m for 3 consecutive cycles latches fault | 1 |
| 16 | `test_radar_roc_triggers_counter` | FR-PER-006 | Radar: ROC > 10 m for 3 consecutive cycles latches fault | 1 |
| 17 | `test_init_resets_state` | FR-PER-007 | `perception_init()` clears state; fault latch clears with good data | 2 |
| 18 | `test_can_timeout_preserves_counters` | FR-PER-007 | CAN timeout does not corrupt fault detector counters | 2 |

**Total CHECKs: 25**

---

## 5. Unit Tests — CAN Interface

**Module:** `aeb_can.c` · **Requirements:** FR-CAN-001..004

| Test | Function | Requirement(s) | Verification objective | CHECKs |
|---|---|---|---|---|
| 1 | `test_signal_roundtrip` | FR-CAN-003 | Pack/unpack returns original value for 1, 16, and 4-bit signals | 3 |
| 2 | `test_init_success` | FR-CAN-004 | `can_init()` succeeds at 500 kbit/s; state zeroed, initialised = 1 | 2 |
| 3 | `test_init_failure` | FR-CAN-004 | HAL failure propagates as `CAN_ERR_INIT`, initialised = 0 | 2 |
| 4 | `test_rx_ego_vehicle` | FR-CAN-002, FR-CAN-003 | Decode VehicleSpeed, LongAccel, SteeringAngle from 0x100 per DBC | 3 |
| 5 | `test_rx_yaw_rate` | FR-CAN-002, FR-CAN-003 | Decode YawRate from 0x100 (bits 32..47, factor 0.01, offset −327.68) | 1 |
| 6 | `test_rx_radar_target` | FR-CAN-002, FR-CAN-003 | Decode TargetDistance, RelativeSpeed, TTC, Confidence from 0x120 per DBC | 4 |
| 7 | `test_rx_driver_input` | FR-CAN-002, FR-CAN-003 | Decode BrakePedal, AccelPedal, AEB_Enable, DriverOverride from 0x101 | 4 |
| 8 | `test_tx_alert` | FR-CAN-001, FR-CAN-003 | Alert frame (0x300) transmitted with AlertType, AlertActive, BuzzerCmd | 2 |
| 9 | `test_rx_timeout` | FR-CAN-002 | `rx_timeout_flag` set after 6 ticks (60 ms) without radar RX | 1 |
| 10 | `test_rx_timeout_reset_on_valid_frame` | FR-CAN-002 | Valid radar frame resets miss counter; timeout flag stays 0 after recovery | 1 |
| 11 | `test_tx_brake_cmd` | FR-CAN-001, FR-CAN-003 | BrakeCmd (0x080) sent with correct encoding; alive counter increments | 2 |
| 12 | `test_tx_fsm_period` | FR-CAN-001 | FSMState (0x200) transmitted only on 5th tick (50 ms period), not before | 5 |
| 13 | `test_tx_send_failure` | FR-CAN-003 | HAL send failure returns `CAN_ERR_TX` | 1 |

**Total CHECKs: 31**

---

## 6. Unit Tests — TTC and FSM

**Modules:** `aeb_ttc.c`, `aeb_fsm.c` · **Requirements:** FR-DEC-001..011, FR-FSM-001..006, FR-BRK-001

| Test | Function | Requirement(s) | Verification objective | CHECKs |
|---|---|---|---|---|
| 1 | `test_ttc_normal` | FR-DEC-001, FR-DEC-003 | TTC calculates correctly for normal closing scenario (5.0 s) | 1 |
| 2 | `test_ttc_critical` | FR-DEC-001, FR-DEC-003 | TTC calculates correctly for critical scenario (0.5 s) | 1 |
| 3 | `test_ttc_not_closing` | FR-DEC-001, FR-DEC-003 | TTC returns TTC_MAX (10 s) when `v_rel ≤ V_REL_MIN` | 1 |
| 4 | `test_dbrake_normal` | FR-DEC-002 | Braking distance calculated correctly at 50 km/h | 1 |
| 5 | `test_dbrake_zero` | FR-DEC-002 | Braking distance is zero when speed is zero | 1 |
| 6 | `test_fsm_initial` | FR-FSM-001 | Initial state after `fsm_init()` is STANDBY | 1 |
| 7 | `test_fsm_fault` | FR-FSM-004, FR-FSM-005 | Perception fault or AEB disabled leads to OFF state | 1 |
| 8 | `test_fsm_override` | FR-FSM-006 | Driver brake pedal override leads to STANDBY state | 1 |
| 9 | `test_fsm_steering_override` | FR-FSM-006 | Steering angle > 5° leads to STANDBY state | 1 |
| 10 | `test_fsm_speed_out_of_range` | FR-FSM-003 | Speed outside [V_EGO_MIN, V_EGO_MAX] leads to STANDBY or POST_BRAKE | 2 |
| 11 | `test_fsm_standby_to_warning` | FR-DEC-011 | STANDBY must go to WARNING before any BRAKE state | 1 |
| 12 | `test_fsm_escalation_immediate` | FR-DEC-008 | Brake level escalation is immediate (no debounce) | 1 |
| 13 | `test_fsm_deescalation_debounce` | FR-DEC-010 | Brake level de-escalation requires 200 ms debounce | 1 |
| 14 | `test_fsm_warning_to_brake_after_timer` | FR-DEC-007 | WARNING only transitions to BRAKE after 0.8 s in WARNING | 1 |
| 15 | `test_fsm_post_brake_hold` | FR-FSM-002 | POST_BRAKE holds for 2.0 s or until driver acceleration | 2 |
| 16 | `test_fsm_brake_to_post_brake_at_stop` | FR-FSM-002 | When `v_ego < 0.01 m/s` in brake, transition to POST_BRAKE | 1 |
| 17 | `test_deceleration_values` | SRS Table 10, FR-BRK-001 | Deceleration values correct (2.0, 4.0, 6.0 m/s²) | 3 |
| 18 | `test_fsm_distance_based_thresholds` | SRS Table 10 | Distance thresholds (5 m, 10 m, 20 m) trigger correct brake levels | 3 |
| 19 | `test_fsm_ttc_based_thresholds` | SRS Table 10 | TTC thresholds trigger correct WARNING/brake levels | 4 |
| 20 | `test_fsm_dbrake_floor_condition` | FR-DEC-003 | `d_brake ≥ distance` triggers BRAKE_L3 (highest priority) | 1 |
| 21 | `test_fsm_warning_debounce_on_exit` | FR-DEC-010 | WARNING requires 200 ms debounce before returning to STANDBY | 1 |
| 22 | `test_fsm_state_timer_updates` | FR-FSM-002 | `state_timer` increments while in same state, resets on transition | 2 |
| 23 | `test_fsm_warn_timer_output` | FR-DEC-007 | `warn_timer` output correctly tracks time spent in WARNING state | 1 |
| 24 | `test_fsm_alert_level_mapping` | FR-BRK-001 | Alert level 0/1/2 mapped correctly per state | 3 |

**Total CHECKs: 36**

---

## 7. Unit Tests — UDS Diagnostics

**Module:** `aeb_uds.c` · **Requirements:** FR-UDS-001..005, NFR-SAF-004

| Test | Function | Requirement(s) | Verification objective | CHECKs |
|---|---|---|---|---|
| 1 | `test_init_defaults` | NFR-SAF-004 | AEB enabled, 0 DTCs, fault lamp OFF at power-on | 3 |
| 2 | `test_read_did_ttc` | FR-UDS-001 | TTC read via DID 0xF100: scaled ×100, little-endian encoding | 4 |
| 3 | `test_read_did_fsm_state` | FR-UDS-001 | FSM state read via DID 0xF101: raw integer in data1 | 2 |
| 4 | `test_read_did_brake_pressure` | FR-UDS-001 | Brake pressure via DID 0xF102: scaled ×10, little-endian encoding | 2 |
| 5 | `test_read_did_unsupported` | FR-UDS-001, FR-UDS-005 | Unsupported DID returns negative response (SID 0x7F, NRC 0x31) | 3 |
| 6 | `test_clear_dtc` | FR-UDS-003 | SID 0x14 clears all 3 DTCs; readback confirms `dtc_count = 0`, lamp OFF | 4 |
| 7 | `test_routine_disable_aeb` | FR-UDS-004 | SID 0x31 routine 0x0301 with `value = 0` disables AEB within one cycle | 3 |
| 8 | `test_routine_enable_aeb` | FR-UDS-004 | SID 0x31 routine 0x0301 with `value = 1` re-enables AEB within one cycle | 3 |
| 9 | `test_routine_invalid_value` | FR-UDS-004, FR-UDS-005 | Invalid value for routine 0x0301 returns negative response (0x7F) | 1 |
| 10 | `test_routine_unsupported_rid` | FR-UDS-005 | Unsupported routine ID returns negative response (0x7F) | 1 |
| 11 | `test_dtc_sensor_fault` | FR-UDS-002 | Sensor fault (C1001) latches DTC immediately (DD-UDS-01) | 2 |
| 12 | `test_dtc_crc_error` | FR-UDS-002 | CRC error (C1004) latches DTC immediately (DD-UDS-01) | 1 |
| 13 | `test_dtc_actuator_fault` | FR-UDS-002 | Actuator fault (C1006) latches DTC immediately (DD-UDS-01) | 1 |
| 14 | `test_dtc_latch_persists` | FR-UDS-002 | DTC persists after fault signal clears; only SID 0x14 resets it | 2 |
| 15 | `test_dtc_multiple_faults` | FR-UDS-002 | All 3 faults simultaneously: `dtc_count = 3`, `fault_lamp = 1` | 1 |
| 16 | `test_unsupported_sid` | FR-UDS-005 | Unsupported SID returns negative response (SID 0x7F, NRC 0x11) | 3 |
| 17 | `test_empty_request` | FR-UDS-005 | Empty request (`sid = 0`) generates no response (all fields zero) | 1 |
| 18 | `test_ttc_zero` | FR-UDS-001 | Boundary: TTC = 0.0 returns scaled value 0 | 1 |
| 19 | `test_ttc_max` | FR-UDS-001 | Boundary: TTC = 10.0 returns scaled value 1000 | 1 |
| 20 | `test_brake_pressure_max` | FR-UDS-001, FR-BRK-007 | Boundary: `brake_pct = 100%` returns scaled value 1000 | 1 |
| 21 | `test_fsm_state_post_brake` | FR-UDS-001, FR-FSM-001 | FSM state POST_BRAKE (6) is readable via DID 0xF101 | 1 |
| 22 | `test_enable_disable_cycle` | FR-UDS-004 | Disable/enable cycle: `aeb_enabled` persists across cycles (DD-UDS-02) | 3 |
| 23 | `test_dtc_clear_then_refault` | FR-UDS-002, FR-UDS-003 | Clear DTCs then new fault: DTC re-latches correctly, lamp ON | 3 |

**Total CHECKs: 43**

---

## 8. Unit Tests — Alert and PID

**Modules:** `aeb_alert.c`, `aeb_pid.c` · **Requirements:** FR-ALR-001..004, FR-BRK-001..007, FR-DEC-006..007

| Test | Function | Requirement(s) | Verification objective | CHECKs |
|---|---|---|---|---|
| 1 | `test_pid_no_braking_in_standby` | FR-BRK-007 | Output `brake_pct` and `brake_bar` are zero in STANDBY state | 2 |
| 2 | `test_pid_no_braking_in_off` | FR-BRK-007 | Output `brake_pct` is zero in OFF state even with `decel_target > 0` | 1 |
| 3 | `test_pid_no_braking_in_warning` | FR-BRK-007 | Output `brake_pct` is zero in WARNING state (alert only, no braking) | 1 |
| 4 | `test_pid_brake_l1_produces_output` | FR-BRK-002 | PI controller produces positive `brake_pct` and `brake_bar` after 50 cycles in BRAKE_L1 | 2 |
| 5 | `test_pid_output_clamping` | FR-BRK-007 | Output saturates within [0, 100] % for `brake_pct` and [0, 10] bar for `brake_bar` | 3 |
| 6 | `test_pid_jerk_limiting` | FR-BRK-004 | Output change per cycle does not exceed 1.667 %/cycle across 100 cycles | 1 |
| 7 | `test_pid_steady_state_convergence` | FR-BRK-002 | PI output > 30 % (actively braking) and drift < 2 % over 50 cycles with first-order plant (τ = 100 ms) | 2 |
| 8 | `test_pid_max_braking_capability` | FR-BRK-003 | Achieved deceleration ≥ 5.0 m/s² after integral accumulation (10 000 cycles open-loop) | 1 |
| 9 | `test_pid_post_brake_hold` | FR-BRK-005 | Braking continues in POST_BRAKE; output stable across BRAKE_L3 → POST_BRAKE transition (drop < 5 %) | 2 |
| 10 | `test_pid_reset_on_standby` | FR-BRK-001 | Integrator clears on STANDBY return; first cycle after reset has no carry-over | 2 |
| 11 | `test_pid_no_abrupt_jumps` | FR-BRK-001 | No deceleration jumps > 2 m/s² (33.3 %) between consecutive cycles | 1 |
| 12 | `test_pid_bar_conversion` | FR-BRK-007 | `brake_bar == brake_pct / 10` always holds | 1 |
| 13 | `test_alert_off` | FR-ALR-004 | `alert_type = NONE`, `alert_active = 0`, `buzzer = SILENT` in OFF state | 3 |
| 14 | `test_alert_standby` | FR-ALR-004 | `alert_type = NONE`, `alert_active = 0` in STANDBY state | 2 |
| 15 | `test_alert_warning` | FR-ALR-001, FR-ALR-002 | `alert_type = BOTH`, `alert_active = 1`, `buzzer = SINGLE` in WARNING state | 3 |
| 16 | `test_alert_brake_l1` | FR-ALR-001, FR-ALR-002 | `alert_type = BOTH`, `alert_active = 1`, `buzzer = DOUBLE` in BRAKE_L1 state | 3 |
| 17 | `test_alert_brake_l2` | FR-ALR-001, FR-ALR-002 | `alert_type = BOTH`, `buzzer = FAST_PULSE` in BRAKE_L2 state | 2 |
| 18 | `test_alert_brake_l3` | FR-ALR-001, FR-ALR-002 | `alert_type = BOTH`, `buzzer = CONTINUOUS` in BRAKE_L3 state | 2 |
| 19 | `test_alert_post_brake` | FR-ALR-004 | `alert_type = NONE`, `alert_active = 0`, `buzzer = SILENT` in POST_BRAKE state | 3 |
| 20 | `test_alert_invalid_state` | MISRA C:2012 | `alert_type = NONE`, `alert_active = 0` for unknown FSM state (safe default) | 2 |
| 21 | `test_override_none` | FR-DEC-006, FR-DEC-007 | No override returned when `brake_pedal = 0` and `steering_angle = 0` | 1 |
| 22 | `test_override_brake_pedal` | FR-DEC-006 | Override active when `brake_pedal = 1` | 1 |
| 23 | `test_override_steering_positive` | FR-DEC-007 | Override active at `steering_angle = +6°` (exceeds 5° threshold) | 1 |
| 24 | `test_override_steering_negative` | FR-DEC-007 | Override active at `steering_angle = −7°` (exceeds 5° threshold) | 1 |
| 25 | `test_override_steering_boundary` | FR-DEC-007 | No override at exactly 5.0° (threshold is strictly greater than) | 1 |
| 26 | `test_override_steering_below` | FR-DEC-007 | No override at 4.9° (below threshold) | 1 |
| 27 | `test_override_both` | FR-DEC-006, FR-DEC-007 | Override active when both brake pedal and steering exceed thresholds | 1 |

**Total CHECKs: 46**

> **Note — corrected requirement references vs. original table:**
> - Test 10 (`test_pid_reset_on_standby`): cited as `FR-BRK-006` in the source table, corrected to `FR-BRK-001`. FR-BRK-006 covers accelerator release after stop; integrator reset on STANDBY return is a smooth-transition concern covered by FR-BRK-001.
>
> **Previously corrected in the TTC/FSM table (section 6):**
> - Test 13 (`test_fsm_deescalation_debounce`): `FR-DEC-009` removed (absorbed by FR-DEC-001 in SRS v2); corrected to `FR-DEC-010` only.
> - Test 20 (`test_fsm_dbrake_floor_condition`): `FR-DEC-005` removed (not adopted in SRS v2); corrected to `FR-DEC-003` (the braking floor requirement).

---

*← [System Modeling and Design Decisions](System-Modeling-and-Design-Decisions) · [Verification and Validation](Verification-and-Validation) →*
