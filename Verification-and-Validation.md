# Verification and Validation

> V&V strategy and results — AEB system · SRS v2.0 · NFR-VAL-001..007

---

## Table of Contents

1. [V&V Strategy](#1-vv-strategy)
2. [MIL Results](#2-mil-results)
3. [SIL Results](#3-sil-results)
4. [Back-to-Back Equivalence](#4-back-to-back-equivalence)
5. [Gazebo Simulation](#5-gazebo-simulation)
6. [Coverage Results](#6-coverage-results)
7. [Requirements Verification Status](#7-requirements-verification-status)

---

## 1. V&V Strategy

> *To be filled.*

---

## 2. MIL Results

> *To be filled — scenario outcomes (CCRs, CCRm, CCRb) from Simulink plant model: stopping distance, residual speed, % speed reduction per NFR-VAL-001..003.*

---

## 3. SIL Results

> *To be filled — C code running against plant model; acceptance criteria assessment per NFR-VAL-005.*

---

## 4. Back-to-Back Equivalence

> *To be filled — stopping distance comparison between Simulink model output and embedded C code running in SIL, for each of the three validation scenarios. Acceptance criterion: |Δd_stop| < 2.0 m per FR-COD-002 and NFR-VAL-007. Results to be reported as a table with Simulink d_stop, C d_stop, Δd_stop, and pass/fail per scenario (CCRs, CCRm, CCRb).*

---

## 5. Gazebo Simulation

> *To be filled — 3D simulation demonstration: scenario selected, recorded data, visual evidence per NFR-VAL-006.*

---

## 6. Coverage Results

> *To be filled — statement and branch coverage per module after Unity test suite execution. Target: ≥ 80% statement coverage (NFR-COD-006) and ≥ 60% branch/decision coverage (NFR-COD-007), as required by ISO 26262 ASIL B. Results to be reported per module (`aeb_perception`, `aeb_ttc`, `aeb_fsm`, `aeb_alert`, `aeb_pid`, `aeb_can`, `aeb_uds`).*

---

## 7. Requirements Verification Status

> *To be filled — traceability from each NFR-VAL requirement to its verification result and pass/fail status.*

---

*← [C Implementation and Unit Tests](C-Implementation-and-Unit-Tests)*
