# Automated MCB Short-Circuit Test Automation Platform
### Smart India Hackathon 2026 · Team Wried Wonders · Team ID 161530 · Problem Statement 26029

A student-built engineering project for automating the **MCB short-circuit test workflow**: operator configuration, embedded control interfaces, voltage/current measurement, waveform handling, result review and traceable test records.

**The prototype has been team-reported as bench-tested at a low-voltage 12 V / 5 A test point, with simulation work also completed.** The exact raw measurement log, instrument details and test-condition sheet have not yet been attached to this public repository. The project therefore distinguishes the team's completed test activity from evidence that an external reviewer can independently audit.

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
| Low-voltage hardware bench test | **Team-reported completed at 12 V / 5 A** | The team confirms voltage/current hardware testing was performed. The public repository still needs the dated raw readings, instrument details, setup record and result sheet for independent audit. |
| Simulation | Source archive includes simulation decks, logs and result files | Simulation is separate from physical measurement. One Monte Carlo summary/raw-JSON discrepancy is documented and remains open. |
| Raspberry Pi edge software | 6/6 test groups reported passed in the source review | Software test result only; not electrical or safety validation. |
| STM32 host-side unit suite | 7/7 groups reported passed in the source review | Host-side unit tests; not an on-board MCU hardware test. |
| Dashboard build | Not independently reproduced in the review environment | Dependency installation/build needs a clean reproducible run. |
| KiCad DRC/ERC | Not freshly re-run in the review environment | Supplied error-severity reports are not a fresh full design-rule sign-off. |
| 10 kA short-circuit test / IEC conformity | **Not demonstrated** | Requires a separately qualified high-energy setup, approved procedure and competent conformity assessment. |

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

A board file or folder containing the word “CERTIFIED” is not proof of product certification. A simulation result is not a physical test. A 12 V / 5 A bench test does not establish high-current fault performance.

## Student project and licensing

The repository is intended to make the student team's design decisions, implementation, evidence and remaining engineering work reviewable. Keep original test records and failed/inconclusive results; do not edit raw data to improve a result. No open-source license has been selected, so public visibility does not automatically grant reuse or redistribution rights.
