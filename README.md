# Automated High-Current Short-Circuit Test System for MCBs

**Smart India Hackathon 2026 · Team Wried Wonders · Team ID 161530 · Problem Statement 26029**

**Project title:** Automated High-Current Short-Circuit Test System for IEC 60898-1:2015 MCB Compliance  
**Platform name:** Automated MCB Short-Circuit Test Automation Platform  
**Reference standard:** IEC 60898-1:2015

A student engineering project to develop an automated, instrumented workflow for miniature circuit-breaker (MCB) short-circuit testing. This repository is the revision-controlled home for requirements, architecture, hardware design, embedded firmware, host software, engineering data, verification evidence and SIH deliverables.

## Confirmed system hardware baseline

| Subsystem | Selected hardware | Responsibility |
|---|---|---|
| Host / HMI | **Raspberry Pi 3B+** | Operator interface, SQLite records, session workflow and reports |
| Embedded controller | **STM32 NUCLEO-F446RE** | Embedded control and time-critical measurement/interface tasks |
| PCB-01 | Supplied KiCad v8.0-CERTIFIED-2L design | Measurement conditioning, isolation and NUCLEO interface; see intake review |

These are the selected platforms for this project. References to Raspberry Pi 4B or STM32G474RE inside the dashboard export are source-document inconsistencies and must not override this hardware baseline.

## Engineering status and claims boundary

**The current student prototype is not claimed to generate 10 kA, to be IEC 60898-1 certified, or to be a certified/accredited test instrument.** A 10 kA condition is a project target/reference, not a verified capability. Any conformity claim requires the applicable standard assessment and documented validation by competent/authorized personnel.

High-energy electrical testing can cause fatal shock, arc flash, fire and equipment rupture. Do not construct, energize, modify or operate a high-current circuit from this repository alone. Hazardous testing requires competent engineering review, an appropriate facility, engineered containment, rated protection, isolation, interlocks and an approved test procedure.

## Project identity and targets

| Field | Value |
|---|---|
| Competition | Smart India Hackathon 2026 |
| Team | Wried Wonders |
| Team ID | 161530 |
| Problem Statement ID | 26029 |
| Reference standard | IEC 60898-1:2015 |
| Target MCB current range | 0.5–63 A — target, coverage unverified |
| Pole configurations considered | SP, SPN, DP, TP, FP — target, coverage unverified |

## Operator Console

- [Google AI Studio app](https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859)
- [Dashboard walkthrough review](media/demo/DASHBOARD-WALKTHROUGH-REVIEW.md)
- [Source code and security review](docs/OPERATOR-CONSOLE-SOURCE-REVIEW.md)

The supplied dashboard export is a low-energy simulation/demo HMI. Its recording explicitly identifies an 18 V AC simulation mode and states that it is not for an IEC compliance verdict. Authentication, session, cryptographic/audit and hardware-integration gaps are documented in the source review.

## PCB-01

- [PCB-01 v8.0 native board intake review](hardware/pcb/PCB-01/INTAKE-REVIEW.md)

The native KiCad PCB file has been received and its metadata, footprint inventory and board geometry parsed. The actual board file, matching schematic, project rules and fabrication outputs must be committed as a coherent, revision-paired design package. The title string “CERTIFIED” is not a certification or DRC pass.

## Repository map

| Path | Responsibility |
|---|---|
| `docs/` | Charter, architecture, safety, verification and source reviews |
| `hardware/` | Schematics, PCB, wiring, mechanical design and as-built records |
| `firmware/` | STM32 application, drivers, protocol and tests |
| `software/` | Raspberry Pi application, HMI, database and reports |
| `engineering-data/` | BOM, datasheets, calculations and calibration |
| `verification/` | Traceability, plans, test results and deviations |
| `project-management/` | Milestones, ownership, risks and decisions |
| `media/` | Approved photographs, diagrams and SIH presentation assets |
| `.github/` | Contribution templates |

## Current repository status

The documentation and folder baseline is committed. The dashboard source has been reviewed and packaged for import, but the full application source is not yet committed. PCB-01 native board file has been received and inspected, but its source file is not yet committed. The matching native schematic, complete KiCad project/rules files, firmware, full BOM and test evidence remain to be imported or supplied.

A folder or template must not be interpreted as proof that a subsystem has been implemented, verified, safe or compliant.
