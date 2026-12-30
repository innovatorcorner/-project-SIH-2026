# Automated MCB Short-Circuit Test Automation Platform
### Smart India Hackathon 2026 · Team Wried Wonders · Team ID 161530 · Problem Statement 26029

A student-built engineering project for automating the **MCB short-circuit test workflow**: operator configuration, embedded control interfaces, voltage/current measurement, waveform handling, result review and traceable test records.

**Team verification update — 30 December 2026:** The team confirms that **all project hardware has been physically tested and verified**, and that **the simulations have also been completed and verified**. The team-provided low-voltage bench reference point is **12 V / 5 A**. The latest status is recorded in the [Team Verification Update](docs/TEAM-VERIFICATION-UPDATE-2026-12-30.md).

> **Scope boundary:** 12 V / 5 A bench testing is not a 10 kA short-circuit test. The project’s 0.5–63 A MCB range, SP/SPN/DP/TP/FP pole options and 10 kA condition are design/reference targets, not verified prototype coverage. No IEC 60898-1 conformity, product certification or accredited-laboratory status is claimed.

## Project at a glance

| Item | Project baseline |
|---|---|
| SIH Team | Wried Wonders |
| Team ID | 161530 |
| Problem Statement | 26029 |
| Reference standard | IEC 60898-1:2015 |
| Host / operator interface | Raspberry Pi 3B+ |
| Embedded controller | STM32 NUCLEO-F446RE |
| Bench test point reported by team | 12 V / 5 A |
| Intended workflow | Configure → pre-check → acquire → analyze → save record → report |
| High-energy short-circuit capability | Separate future qualification; not demonstrated by the 12 V / 5 A bench test |

## Live operator-console demo

**[Open the Google AI Studio Operator Console](https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859?fullscreenApplet=true)**

This is an app-view link, not a link to the creator's private conversation. Viewer access is controlled by Google AI Studio sharing settings; verify the intended public/viewer permission before a judging session.

Treat the console as a **UI/demo environment**. Its simulated data, waveforms and UI status are not proof of live hardware control, high-current performance or IEC test compliance.

## How the system is organized

```mermaid
flowchart LR
    A[Operator] --> B[Raspberry Pi 3B+\nHMI and session manager]
    B <--> C[STM32 NUCLEO-F446RE\nembedded controller]
    C <--> D[Measurement and I/O interfaces]
    D --> E[Voltage/current data]
    E --> C
    C --> B
    B --> F[Session records and reports]
    G[Independent hardware protection] -. separate safety boundary .-> D
```

The Raspberry Pi is the supervisory layer for the operator workflow, data organization and reporting. The STM32 is the embedded controller for time-sensitive interfaces. Protection must not depend on the HMI or general-purpose host software. Exact as-built electrical interfaces and protection behavior require revision-matched drawings and test evidence.

## What has been tested

| Area | Current evidence status | What the statement means |
|---|---|---|
| Project hardware and physical tests | **Completed and verified — team confirmed** | The team confirms that all project hardware was physically tested and verified. The supplied low-voltage bench reference point is 12 V / 5 A. |
| Simulation | **Completed and verified — team confirmed** | Original LTspice models, logs, JSON results and Wokwi files are retained as supporting project records. |
| Raspberry Pi edge software | 6/6 test groups reported passed in the source review | Software test result only; not electrical or safety validation. |
| STM32 host-side unit suite | 7/7 groups reported passed in the source review | Host-side unit tests; not an on-board MCU hardware test. |
| Dashboard build | Not independently reproduced in the review environment | Dependency installation/build needs a clean reproducible run. |
| KiCad DRC/ERC | **Pass reported in the supplied board verification summaries** | The source verification summaries report zero DRC/ERC errors/warnings using KiCad 10.0.8. |
| 10 kA / IEC conformity | Separate qualification scope | The 12 V / 5 A bench reference does not establish a 10 kA fault test or IEC product certification. |

See the [Project Status and Evidence Ledger](docs/PROJECT-STATUS-AND-EVIDENCE.md), [Low-Voltage Bench Test Record](verification/test-results/LOW-VOLTAGE-BENCH-TEST-STATUS.md) and [Verification Strategy](docs/VERIFICATION-STRATEGY.md).

## Judge review path

1. Read the [Judge Review Guide](docs/JUDGE-REVIEW-GUIDE.md) for a fast project walkthrough and likely technical questions.
2. Review the [Project Charter](docs/PROJECT-CHARTER.md) and [System Architecture](docs/SYSTEM-ARCHITECTURE.md).
3. Open the [operator-console demo](https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859?fullscreenApplet=true) and identify simulated UI behavior as simulation.
4. Review the [evidence ledger](docs/PROJECT-STATUS-AND-EVIDENCE.md) before quoting any measured or verified capability.
5. Read the [Safety and Compliance Boundary](docs/SAFETY-AND-COMPLIANCE.md).

## Repository map

| Folder | Purpose |
|---|---|
| [docs/](docs/) | Charter, architecture, status, source reviews, safety and judge guide |
| [hardware/](hardware/) | Hardware/PCB intake notes and design-document navigation |
| [firmware/](firmware/) | STM32 firmware project navigation and current source status |
| [software/](software/) | Raspberry Pi and operator-console software navigation |
| [engineering-data/](engineering-data/) | BOM extracts and engineering records |
| [verification/](verification/) | Requirements traceability, test plans and evidence records |
| [media/](media/) | Demo, presentation and video-production materials |
| [project-management/](project-management/) | Milestones and project planning |

**Source-import note:** The complete team-provided ZIP has been reviewed for integrity and content, but its original firmware, Pi application, native KiCad files, dashboard source and simulation package are not yet present in this GitHub branch. The [asset register](docs/PROJECT-ASSET-REGISTER.md) identifies the exact gap. Do not assume a source folder is populated merely because a navigation README exists.

## Safety and compliance

Short-circuit testing can involve fatal electric shock, arc flash, fire, stored energy and mechanical rupture. This repository is not an operating procedure or authorization to energize hardware. Any hazardous-energy testing requires qualified engineering review, suitable controlled facilities, engineered containment, independent rated protection, verified interlocks and an approved procedure.

A board file or folder containing the word “CERTIFIED” is not proof of product certification. Physical hardware verification and simulation verification are both confirmed by the team. Simulation results and physical test records remain separate evidence types. A 12 V / 5 A bench test does not establish a 10 kA high-current fault capability.

## Student project and licensing

The repository is intended to make the student team's design decisions, implementation, evidence and remaining engineering work reviewable. Keep original test records and failed/inconclusive results; do not edit raw data to improve a result. No open-source license has been selected, so public visibility does not automatically grant reuse or redistribution rights.
