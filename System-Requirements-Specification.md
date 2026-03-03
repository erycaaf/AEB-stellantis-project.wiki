# System Requirements Specification (SyRS)

This document lists the functional and non-functional requirements for the AEB System. 
To ensure **ISO 26262 traceability**, each requirement is linked to a unique GitHub Issue, where the actual implementation and peer-review discussions take place.

## 1. Perception & Data Acquisition

| ID | Requirement | Priority | Traceability (Issue) |
|----|-------------|----------|----------------------|
| **RF-PER-001** | The system shall acquire the relative distance (d) between the ego vehicle and the target vehicle at each execution cycle. | Essential |[Issue #4](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/issues/4) |
| **RF-PER-002** | The system shall acquire the ego vehicle speed (`v_ego`) at each execution cycle. | Essential | [Issue #5](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/issues/5) |
| **RF-PER-003** | The system shall acquire the target vehicle speed (`v_target`) or calculate the relative speed (`v_rel = v_ego - v_target`). | Essential | [Issue #6](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/issues/6) |
| **RF-PER-004** | The system shall detect if the brake pedal is being pressed by the driver (driver override). | Essential | [Issue #7](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/issues/7) |

## 2. Decision Logic & Risk Calculation

| ID | Requirement | Priority | Traceability (Issue) |
|----|-------------|----------|----------------------|
| **RF-DEC-001** | The system shall calculate the Time-To-Collision (TTC) as: `TTC = d / (v_ego - v_target)`, valid when `v_ego > v_target`. | Essential | [Issue #8](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/issues/8) |
| **RF-DEC-004** | The system shall classify the intervention state into progressive levels based on TTC (STANDBY, WARNING, BRAKE_L1, BRAKE_L2, BRAKE_L3). | Essential | [Issue #9](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/issues/9) |
| **RF-DEC-006** | The system shall deactivate the intervention if the driver initiates their own braking (driver override via brake pedal). | Essential | [Issue #10](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/issues/10) |
| **RF-DEC-008** | TTC shall only be calculated when the relative speed is positive (ego approaching target). Otherwise, the system remains in STANDBY. | Essential | [Issue #11](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/issues/11) |

## 3. Execution & Brake Control

| ID | Requirement | Priority | Traceability (Issue) |
|----|-------------|----------|----------------------|
| **RF-BRK-001** | The system shall apply progressive deceleration according to the risk level to ensure transition smoothness. | Essential | [Issue #12](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/issues/12) |
| **RF-BRK-003** | The maximum deceleration applied by the system shall be limited to -6 m/s² (~0.6g) to comply with UNECE R152. | Essential | [Issue #13](https://github.com/jessica-leoa/NOME_DO_SEU_REPO/issues/13) |

---
*Note: The GitHub Issue numbers above are placeholders. They must be updated as the team creates the actual tracking issues in the repository.*