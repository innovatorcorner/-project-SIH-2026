# Automated High-Current Short-Circuit Test System for MCBs

**Smart India Hackathon 2026 · Team Wried Wonders · Team ID 161530 · Problem Statement 26029**

**Project title:** Automated High-Current Short-Circuit Test System for IEC 60898-1:2015 MCB Compliance  
**Platform:** Automated MCB Short-Circuit Test Automation Platform  
**Reference standard:** IEC 60898-1:2015

A student engineering project for an automated, instrumented MCB short-circuit testing workflow. This repository is the revision-controlled home for project requirements, architecture, hardware, embedded firmware, host software, engineering data, verification evidence and SIH deliverables.

## Confirmed hardware baseline

| Subsystem | Selected hardware | Responsibility |
|---|---|---|
| Host / HMI | **Raspberry Pi 3B+** | Operator interface, SQLite records, session workflow and reports |
| Embedded controller | **STM32 NUCLEO-F446RE** | Embedded control and time-critical measurement/interface tasks |

These selections are authoritative. Stale references to Raspberry Pi 4B or STM32G474RE in older dashboard-export material must not override them.

## Engineering claims and safety boundary

**The current Phase-A student prototype is not claimed to generate 10 kA, to be IEC 60898-1 certified, or to be a certified/accredited test instrument.** A 10 kA condition is a project target/reference, not a verified capability. Conformity claims require applicable-standard assessment and documented validation by competent/authorized personnel.

High-energy electrical testing can cause fatal shock, arc flash, fire and equipment rupture. Do not construct, energize, modify or operate a high-current circuit from this repository alone. Hazardous testing requires competent engineering review, an appropriate facility, engineered containment, rated protection, isolation, interlocks and an approved test procedure.

## Project identity and targets

| Field | Value |
|---|---|
| Competition | Smart India Hackathon 2026 |
| Team | Wried Wonders |
| Team ID | 161530 |
| Problem Statement ID | 26029 |
| Reference standard | IEC 60898-1:2015 |
| Target MCB current range | 0.5–63 A — target; coverage unverified |
| Pole configurations considered | SP, SPN, DP, TP, FP — target; coverage unverified |

## Operator Console

- [Google AI Studio app](https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859)
- [Dashboard walkthrough review](media/demo/DASHBOARD-WALKTHROUGH-REVIEW.md)
- [Source code and security review](docs/OPERATOR-CONSOLE-SOURCE-REVIEW.md)
- [Software area and import status](software/README.md)

The exported dashboard is a low-energy simulation/demo HMI. Its recording identifies an 18 V AC simulation mode and says it is not for an IEC compliance verdict. Authentication/session, cryptographic/audit and hardware-integration gaps are documented in the source review.

## Hardware design

- [Hardware area](hardware/README.md)
- [PCB register and intake review](hardware/pcb/README.md)
- [PCB-01 v8 intake review](hardware/pcb/PCB-01/INTAKE-REVIEW.md)
- [Engineering BOM area](engineering-data/bom/README.md)

A PCB-01 native board file was previously inspected, but its actual binary design file and matching schematic/project package are **not currently committed**. The supplied filename contains “CERTIFIED”; this is not evidence of certification, DRC/ERC pass or safety validation.

## Project asset register

See [PROJECT-ASSET-REGISTER.md](docs/PROJECT-ASSET-REGISTER.md) for the current inventory of discoverable source material, what is actually committed, and the remaining intake checklist. Files in the ChatGPT Library are not automatically GitHub repository files.

## Repository map

| Path | Responsibility |
|---|---|
| `docs/` | Charter, architecture, safety, verification, source reviews and asset register |
| `hardware/` | Schematics, PCB, wiring, mechanical design and as-built records |
| `firmware/` | STM32 application, drivers, protocol and tests |
| `software/` | Raspberry Pi application, HMI, database and reports |
| `engineering-data/` | BOM, datasheets, calculations and calibration |
| `verification/` | Traceability, plans, test results and deviations |
| `project-management/` | Milestones, ownership, risks and decisions |
| `media/` | Approved photographs, diagrams and SIH presentation assets |
| `.github/` | Contribution templates |

## Current repository status

The documentation/folder baseline and project asset register are committed. The dashboard source ZIP, PCB-01 native board file, matching KiCad schematic/project, firmware source, complete revision-paired BOM, media recordings and physical verification evidence are **not yet present in the repository tree**. The two PCB-01 BOM workbooks have been identified in the Library, but remain pre-schematic/provisional source documents and are not yet committed.

A folder or template is not proof that a subsystem has been implemented, verified, safe or compliant.


## Imported project source materials

See the [Imported Source Material Index](docs/IMPORTED-SOURCE-MATERIAL-INDEX.md) for engineering records, PCB analysis, BOM text extracts, HMI specifications, SIH slide text extracts and video-production documents imported from the materials available to this workspace. Original binary assets (ZIP, KiCad, XLSX, PPTX, PDF, PNG and video files) are listed separately where they still require binary upload; text extracts are not represented as original binaries.
