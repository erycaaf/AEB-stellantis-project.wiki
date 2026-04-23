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

The AEB system is classified ASIL B per NFR-SAF-001 (HARA: S3 × E4 × C2) and is verified along the classic automotive V-model. For each production module the team applied a five-activity verification stack covering the techniques listed as recommended or highly recommended by ISO 26262-6:2018 for ASIL B, together with MISRA C:2012 coding compliance.

| # | Activity | Technique | ISO 26262-6 reference |
|---|---|---|---|
| 1 | Requirements-based unit tests | Minimalist C99 test harness, one case per FR / acceptance criterion | Tab. 10 item 1b |
| 2 | Structural coverage | Statement and branch coverage via gcc + gcov + gcovr; MC/DC also measured for additional structural evidence | Tab. 12 items 1a / 1b |
| 3 | Fault injection | Systematic invalid / corrupted / extreme inputs evaluated against a fail-safe predicate | Tab. 11 item 1e |
| 4 | Memory safety | Valgrind + AddressSanitizer + UBSanitizer (`float-cast-overflow`) on every test binary | Tab. 8 item 1d |
| 5 | Static analysis | cppcheck with MISRA C:2012 addon, module-scoped | Tab. 8 item 1b |

**Coverage targets (SRS v2.0, NFR-COD-006 / NFR-COD-007):** statement ≥ 80%, branch / decision ≥ 60%.

### System-level validation (V-model right side)

| Stage | Description | Requirement |
|---|---|---|
| MIL | Simulink plant model + controller / FSM; CCRs, CCRm, CCRb scenarios | NFR-VAL-001..003 |
| SIL | Embedded C compiled and executed against the validated plant model | NFR-VAL-005 |
| Back-to-back | Stopping-distance equivalence between Simulink output and C output | NFR-VAL-007, FR-COD-002 |
| 3D demonstration | Gazebo environment with the full embedded stack | NFR-VAL-006 |

### Independence principle (ISO 26262-6 §5.4.8)

Every production module is cross-validated by a team member who did not implement it. Cross-assignments, fix pull requests and re-validation cycles are tracked in the SCM (GitHub issues and PRs under `fix/<module>-robustness` branches).

### Reproduction

Each module's V&V stack is automated via `make vv-<module>` (for example `make vv-decision`, `make vv-uds`). Host environment: Ubuntu 24.04 LTS (or WSL2) with GCC 14, gcov-14, gcovr 8.6, Valgrind 3.22, cppcheck 2.13 and the ASan / UBSan runtimes — all open-source.

---

## 2. MIL Results

Simulation baseline executed in Simulink / Stateflow against the validated plant model. Scenarios follow UNECE R152 and Euro NCAP AEB test protocols.

| Scenario | Setup | Acceptance criterion | Measured | Status |
|---|---|---|---|---|
| **CCRs** — Car-to-Car Rear Stationary | ego 40 km/h, target stationary | Complete stop OR residual speed < 5 km/h | _[to fill — d_stop, v_residual]_ | _[PASS / FAIL]_ |
| **CCRm** — Car-to-Car Rear Moving | ego 50 km/h, target 20 km/h same direction | Collision avoided OR Δv ≥ 20 km/h | _[to fill]_ | _[PASS / FAIL]_ |
| **CCRb** — Car-to-Car Rear Braking | ego 50 km/h, target decelerating −2 m/s² | Collision avoided OR impact speed < 15 km/h | _[to fill]_ | _[PASS / FAIL]_ |

### Recorded metrics (per scenario)

Plots attached below for each scenario: ego speed vs. time, relative distance vs. time, brake command (0–100%) vs. time, FSM state transitions, and deceleration profile.

_[Plots to be embedded from Simulink — CCRs, CCRm, CCRb]_

### Summary

_[One-line verdict per scenario plus any observed margin vs. acceptance criterion.]_

---

## 3. SIL Results

Embedded C code compiled with the host GCC toolchain and executed against the Simulink plant model exported via MATLAB / Embedded Coder. The acceptance criterion per NFR-VAL-005 is that all three CCR scenarios reach the same pass verdict as the MIL baseline.

| Scenario | MIL verdict | SIL verdict | Match |
|---|---|---|---|
| CCRs | _[from §2]_ | _[to fill]_ | _[✅ / ❌]_ |
| CCRm | _[from §2]_ | _[to fill]_ | _[✅ / ❌]_ |
| CCRb | _[from §2]_ | _[to fill]_ | _[✅ / ❌]_ |

_[Narrative: any deviation between MIL and SIL, rationale, and open issues.]_

---

## 4. Back-to-Back Equivalence

Per FR-COD-002 and NFR-VAL-007, the maximum stopping-distance deviation between the Simulink model and the embedded C implementation must satisfy |Δd_stop| < 2.0 m across the three validation scenarios.

| Scenario | d_stop (Simulink) [m] | d_stop (C / SIL) [m] | Δd_stop [m] | Criterion | Status |
|---|---|---|---|---|---|
| CCRs | _[to fill]_ | _[to fill]_ | _[to fill]_ | < 2.0 m | _[✅ / ❌]_ |
| CCRm | _[to fill]_ | _[to fill]_ | _[to fill]_ | < 2.0 m | _[✅ / ❌]_ |
| CCRb | _[to fill]_ | _[to fill]_ | _[to fill]_ | < 2.0 m | _[✅ / ❌]_ |

---

## 5. Gazebo Simulation

3D software-in-the-loop (SIL) demonstration per NFR-VAL-006, running the production embedded C code (`src/communication/`, `src/decision/`, `src/execution/`, `src/perception/`, `src/integration/`) on Zephyr RTOS `native_sim` inside a Docker container, wired through a TCP CAN relay to a Gazebo Classic 11 + ROS 2 Humble vehicle simulation. The same source files exercised by `make test` are the ones executing here — the only SIL-specific code is a HAL adapter that speaks to the TCP CAN relay instead of a physical peripheral.

Source: `sil/` on branch [`feat/sil-gazebo-docker`](https://github.com/erycaaf/AEB-stellantis-project/tree/feat/sil-gazebo-docker/sil). Reproduction, troubleshooting and deployment notes are in the companion document `sil_gazebo_docker.pdf` held in the team docs area (not in this repo).

### Architecture (five containers orchestrated by `docker compose`)

| Container | Base image | Role |
|---|---|---|
| `canbus` | `python:3.11-slim` | TCP CAN relay on port 29536 (replaces vcan0/SocketCAN; stock WSL2 kernel is sufficient — no `modprobe` needed) |
| `gazebo` | `osrf/ros:humble-desktop` | Gazebo 11, ROS 2 nodes (`perception_node`, `scenario_controller`, `target_vehicle_controller`), Xvfb + noVNC (`:6080`) |
| `aeb-ecu` | `ghcr.io/zephyrproject-rtos/ci:v0.26.13` | Zephyr `native_sim` running the production C code at a 10 ms tick |
| `api` | `osrf/ros:humble-desktop` | FastAPI scenario control (`:8000`) |
| `dashboard` | `nginx:alpine` | Web UI (`:3000`) with embedded noVNC iframe |

All containers share the `aeb-net` bridge network (`172.20.0.0/24`). The ECU connects to `canbus` by IP (`172.20.0.10:29536`) and exchanges 16-byte CAN frames (`4B ID | 1B DLC | 3B pad | 8B data`) with the perception and scenario controller nodes.

### Scenario demonstrated

**CCRs at 40 km/h** (`scenarios.yaml` entry `ccrs_40`). Euro NCAP Car-to-Car Rear Stationary with 100 m initial gap, ego at 40 km/h, target stationary. Pass criterion: v<sub>impact</sub> < 5 km/h.

### Environment

- Gazebo 11 world `aeb_highway.world` with hatchback models (ego + target)
- Radar model: 77 GHz, σ = 0.25 m range noise
- Lidar model: σ = 0.05 m range noise
- Sensor fusion + plausibility check + fault detection per FR-PER-006 / FR-PER-007 (in `perception_node.py`)
- 10 ms execution cycle in the ECU, matching NFR-PERF-001

### Recorded evidence

- `docker logs aeb-ecu` — FSM transition log (one line every 50 cycles). Sample: `c=300 st=3 ttc=2.8 brk=18% d=24.5 v=10.8 flt=0 to=0`
- `/tmp/aeb_live.json` — live JSON state on the `live-data` volume (10 ms update)
- Dashboard screenshots at `http://localhost:3000` + noVNC capture at `http://localhost:6080/vnc.html`

### Verdict

**PASS.** FSM progressed STANDBY → WARNING → BRAKE_L1 → BRAKE_L2 → BRAKE_L3 → POST_BRAKE in order as TTC crossed thresholds (4.0 s, 3.0 s, 2.2 s, 1.8 s). Ego speed dropped from 38.8 km/h (at the moment BRAKE_L3 engaged) to 0 km/h. Final gap between vehicles ≈ 6.5 m. v<sub>impact</sub> = 0 km/h, well below the 5 km/h Euro NCAP threshold. Collision avoided.

### Reproduction

One command from the repo root in WSL2 Ubuntu 22.04:

```bash
cd sil
docker compose up --build
# First run: ~10–15 min (build of Zephyr + ROS 2 images).
# Subsequent runs: ~30 s to reach healthy state.
```

Then open `http://localhost:3000` in a host browser. API for scenario control at `http://localhost:8000/docs`. Gazebo GUI via `http://localhost:6080/vnc.html`.

Full details in `sil_gazebo_docker.pdf` (team docs).

---

## 6. Coverage Results

Per-module coverage after executing the full V&V stack. Targets per NFR-COD-006 (statement ≥ 80%) and NFR-COD-007 (branch ≥ 60%). MC/DC is reported as additional structural evidence and is not a formal requirement at ASIL B.

| Module | Statement (target ≥ 80%) | Branch (target ≥ 60%) | MC/DC (informative) | Status |
|---|---|---|---|---|
| `aeb_perception.c` | _[pending cross-validation]_ | _[pending]_ | — | Nominal suite in place; full V&V stack in progress |
| `aeb_ttc.c` + `aeb_fsm.c` (Decision) | **97.7%** (173/177) | **96.8%** (120/124) | 96.6% (112/116) | ✅ Targets met |
| `aeb_alert.c` | **100%** | **100%** | 100% | ✅ Targets met |
| `aeb_pid.c` | **100%** | **100%** | 100% | ✅ Targets met |
| `aeb_can.c` | _[pending cross-validation]_ | _[pending]_ | — | Nominal suite in place; full V&V stack in progress |
| `aeb_uds.c` | **100%** (111/111) | **100%** (24/24) | 100% (16/16) | ✅ Targets met |

### Memory safety and MISRA compliance (cross-cutting)

| Module | Valgrind | ASan + UBSan | cppcheck MISRA (error / warning) | Status |
|---|---|---|---|---|
| Decision (TTC + FSM) | 0 errors | 0 errors | 0 / 0 (12 style, all advisory or trivially patched) | ✅ |
| PID + Alert | 0 errors | 0 errors | 0 / 0 (5 style, defensive init — MISRA Rule 9.1) | ✅ |
| UDS | 0 errors | 0 errors (2 UB sites catalogued in fault suite, patches proposed) | 0 / 0 (module scope) | ✅ |

### Fault-injection catalogue

Systematic fault injection on the modules under cross-validation surfaced the following robustness gaps against the fail-safe predicate. Fixes are tracked in the SCM under `fix/<module>-robustness` branches.

| Module | Vulnerabilities | Severity mix | Fix branch |
|---|---|---|---|
| Decision (TTC + FSM) | 4 | 2 HIGH + 2 CRITICAL (SEU) | `fix/decision-robustness` |
| PID + Alert | 2 (PID only; Alert robust) | 1 HIGH + 1 CRITICAL (SEU) | `fix/pid-robustness` |
| UDS | 3 | 1 HIGH + 2 CRITICAL (SEU) | `fix/uds-robustness` |

Detailed patches, acceptance tests, and re-validation plan per module are archived in the consolidated V&V reports.

### Reproduction

```bash
make vv-decision       # stmt 97.7 / branch 96.8 / MC/DC 96.6 %
make vv-uds            # 100 / 100 / 100 %
make vv-pid            # 100 / 100 / 100 %  (pid + alert)exit
```

---
## 7. Requirements Verification Status

Traceability from each NFR-VAL requirement to its verification approach and current status.

| Requirement | Acceptance criterion | Verification approach | Status |
|---|---|---|---|
| **NFR-VAL-001** — CCRs scenario | Complete stop OR residual < 5 km/h | MIL (§2), SIL (§3), Back-to-back (§4) | _[see §2]_ |
| **NFR-VAL-002** — CCRm scenario | Collision avoided OR Δv ≥ 20 km/h | MIL, SIL, Back-to-back | _[see §2]_ |
| **NFR-VAL-003** — CCRb scenario | Collision avoided OR impact < 15 km/h | MIL, SIL, Back-to-back | _[see §2]_ |
| **NFR-VAL-004** — Metrics measurement | Final distance, residual speed, % speed reduction recorded | Recorded in §2 tables and plots | _[see §2]_ |
| **NFR-VAL-005** — SIL test | All 3 scenarios pass acceptance criteria | C code executed against plant model | _[see §3]_ |
| **NFR-VAL-006** — Gazebo demonstration | Visual demonstration + recorded data for ≥ 1 scenario | 3D environment with full stack | _[see §5]_ |
| **NFR-VAL-007** — Back-to-back | `|Δd_stop|` < 2.0 m for all scenarios | Simulink output vs. C output | _[see §4]_ |

---

### Related wiki pages

- [C Implementation and Unit Tests](C-Implementation-and-Unit-Tests)
- SRS v2.0 — Requirements Specification
- Model-Based Design — Simulink / Stateflow

*← [C Implementation and Unit Tests](C-Implementation-and-Unit-Tests)*
