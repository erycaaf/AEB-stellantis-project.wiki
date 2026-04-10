> Configuration management conventions — AEB system · ISO 26262 ASIL B

---

## Table of Contents

1. [Branch Strategy](#1-branch-strategy)
2. [Commit Conventions](#2-commit-conventions)
3. [Pull Request Workflow](#3-pull-request-workflow)
4. [Naming Conventions](#4-naming-conventions)

---

## 1. Branch Strategy

The project follows **Git Flow**. The `main` branch is protected — direct pushes are not allowed.

```
main ─────────────────────────────────────────────── (stable, tagged releases)
  └── development ──────────────────────────────── (integration branch)
        ├── feat/perception           → PR #53
        ├── feat/execution            → PR #55
        ├── feat/decision-ttc-fsm-v2  → PR #52
        ├── feat/can-bus-communication → PR #47
        ├── feat/uds-diagnostic-services → PR #48
        ├── feat/integration          → PR #56
        ├── ci/setup-pipeline         → PR #46
        └── docs/update-readme-aeb    → PR #32
```

### Branch types

| Branch | Pattern | Base | Merges into | Purpose |
|---|---|---|---|---|
| `main` | `main` | — | — | Stable, tagged deliverables only |
| `development` | `development` | `main` | `main` (via release) | Continuous integration of completed features |
| Feature | `feat/<description>` | `development` | `development` | One feature or requirement group per branch |
| Fix | `fix/<description>` | `development` | `development` | Bug fix or review correction |
| CI / toolchain | `ci/<description>` | `development` | `development` | Pipeline, build scripts, toolchain config |
| Documentation | `docs/<description>` | `development` | `development` | Wiki, README, SRS updates |
| Release | `release/v<major>.<minor>` | `development` | `main` + `development` | Freeze, final testing, version bump |
| Hotfix | `hotfix/<description>` | `main` | `main` + `development` | Critical fixes on released code |

### Branch naming examples (from this project)

| Branch | PR | Scope |
|---|---|---|
| `feat/perception` | #53 | `aeb_perception.c/.h` — Kalman fusion, fault detection |
| `feat/execution` | #55 | `aeb_alert.c/.h`, `aeb_pid.c/.h` — alert map, PID controller |
| `feat/decision-ttc-fsm-v2` | #52 | `aeb_ttc.c/.h`, `aeb_fsm.c/.h` — TTC logic and FSM |
| `feat/can-bus-communication` | #47 | `aeb_can.c/.h` — CAN frame encoding/decoding |
| `feat/uds-diagnostic-services` | #48 | `aeb_uds.c/.h` — UDS server |
| `feat/integration` | #56 | `aeb_core.c/.h` — full integration and system tests |

### Rules

- All feature, fix, ci, and docs branches must be created from `development`, never from `main`.
- A branch covers **one functional area** — do not mix unrelated modules in the same branch.
- `main` accepts merges only from `release/*` or `hotfix/*` branches.

---

## 2. Commit Conventions

The project follows **Conventional Commits** (`conventionalcommits.org`).

### Format

```
<type>(<scope>): <short description>

[optional body]

[optional footer: refs #<issue>, closes #<PR>]
```

### Types

| Type | When to use |
|---|---|
| `feat` | New functional behaviour (new module, new FSM state, new UDS service) |
| `fix` | Bug fix in C code or model logic |
| `test` | Adding or updating Unity test cases |
| `docs` | Wiki pages, SRS updates, README |
| `model` | Simulink/Stateflow model changes |
| `refactor` | Code restructure without behaviour change |
| `chore` | Build scripts, CI config, toolchain |
| `perf` | Performance or WCET improvement |

---

## 3. Pull Request Workflow

### Opening a PR

- **Base branch:** always `development` (never `main` directly).

### PR description template

```markdown
# Summary
Describe the change in 3–8 objective bullet points.

# Related Issue
Closes #

# Change Type
- [ ] feat
- [ ] fix
- [ ] docs
- [ ] test
- [ ] ci
- [ ] refactor/chore

# AEB Areas Affected
- [ ] Perception
- [ ] Decision Logic
- [ ] Driver Alerts
- [ ] Braking Control
- [ ] State Machine
- [ ] CAN Interface
- [ ] UDS Diagnostics
- [ ] Integration
- [ ] Documentation only

# Requirements Impacted
## Functional Requirements
- FR-
## Non-Functional Requirements
- NFR-

# Artifacts Updated
- [ ] Requirements document
- [ ] Modeling document
- [ ] Simulink / Stateflow model
- [ ] C source code
- [ ] Tests
- [ ] CI workflow
- [ ] README / SCM documentation
- [ ] CHANGELOG

# Validation Evidence
- [ ] Local build passes
- [ ] Automated tests pass
- [ ] CI passes
- [ ] Traceability updated
- [ ] Safety-relevant impact assessed
- [ ] Documentation updated

## Evidence
Provide objective evidence:
- commands executed
- test results
- screenshots/logs if relevant
- affected scenarios (CCRs / CCRm / CCRb)
- back-to-back impact, if relevant

# Reviewer Notes
What should reviewers focus on?

# Risks / Open Points
List known limitations, assumptions, or follow-up actions.
```

### Review and merge

- Minimum **2 reviewer approval** before merge.
- All **Validation Evidence** checkboxes must be checked before requesting review.
- The **Requirements Impacted** section is the primary traceability link between the PR and the SRS.
- Merge strategy: **Squash and merge** for `feat/`, `fix/`, `ci/`, `docs/` branches into `development`.

---

## 4. Naming Conventions

### C source files and functions

| Element | Convention | Example |
|---|---|---|
| Source files | `aeb_<module>.c/.h` | `aeb_fsm.c` |
| Public functions | `aeb_<module>_<verb>[_<noun>]()` | `aeb_fsm_step()`, `aeb_fsm_init()` |
| Private functions | `static <verb>_<noun>()` | `static evaluate_threat()` |
| Structs | `<module>_<role>_t` | `perception_output_t`, `fsm_output_t`, `driver_input_t` |
| Enums | `<module>_<n>_e` | `fsm_state_e` |
| Timing / cycle macros | `AEB_<n>` | `AEB_CYCLE_TIME_MS`, `AEB_DT` |
| Config parameters | `<DOMAIN>_<n>` in `aeb_config.h` | `TTC_WARNING`, `DECEL_L3`, `PID_KP`, `CAN_BAUD_RATE` |

### Test functions

All Unity test functions follow the pattern:

```
test_<module>_<behaviour>[_<condition>]
```

| Example | Module | Behaviour | Condition |
|---|---|---|---|
| `test_fsm_escalation_immediate` | fsm | escalation | immediate |
| `test_lidar_fault_latches_at_cycle3` | lidar | fault latch | at cycle 3 |
| `test_pid_output_clamping` | pid | output | clamping |
| `test_uds_dtc_latch_persists` | uds | dtc latch | persists |

---

*← [Home](Home)*
