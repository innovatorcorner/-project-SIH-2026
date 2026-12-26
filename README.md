# Automated High-Current Short-Circuit Test System for MCBs

**Smart India Hackathon 2026 · Team Wried Wonders · Team ID 161530 · Problem Statement 26029**

**Project title:** Automated High-Current Short-Circuit Test System for IEC 60898-1:2015 MCB Compliance  
**Platform name:** Automated MCB Short-Circuit Test Automation Platform  
**Reference standard:** IEC 60898-1:2015

A student engineering project to develop an automated, instrumented workflow for miniature circuit-breaker (MCB) short-circuit testing. This repository is the revision-controlled home for requirements, architecture, hardware design, embedded firmware, host software, engineering data, verification evidence and SIH deliverables.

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
| Default branch | `main` |

## System architecture baseline

The intended architecture separates embedded control from supervisory HMI, data management and reporting.

| Subsystem | Intended role | Evidence status |
|---|---|---|
| STM32 NUCLEO-F446RE | Embedded control and time-critical acquisition/interface tasks | Platform identified; implementation evidence pending |
| Raspberry Pi 3B+ | HMI, SQLite records and report generation | Platform identified; implementation evidence pending |
| Power and isolation | Supply rails and subsystem isolation | Components identified; final topology/ratings require controlled records |
| Measurement chain | Signal conditioning and acquisition | Circuit, calibration and uncertainty evidence pending |
| Independent protection | Physical protective functions and safe-state behavior | Detailed design and validation evidence pending |
| Reporting | Traceable test session and result records | Requirements defined; implementation evidence pending |

Known prototype inventory references include an 18 V / 5 A isolation transformer, 12 V and 24 V power supplies, and a 32 GB endurance microSD card. These are inventory notes, not a released BOM or proof of system ratings. Exact manufacturer, MPN, ratings and installed function must be recorded.

## Operator Console

- [Google AI Studio app](https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859)
- [Dashboard walkthrough review](media/demo/DASHBOARD-WALKTHROUGH-REVIEW.md)
- [Source and security review](docs/OPERATOR-CONSOLE-SOURCE-REVIEW.md)

The supplied dashboard export is a low-energy simulation/demo HMI. Its recording explicitly identifies an 18 V AC simulation mode and states that it is not for an IEC compliance verdict. The source code has been inspected, and a GitHub-ready handoff archive has been prepared; the app source is not yet committed in this repository. The review documents authentication, session, cryptographic/audit and hardware-integration gaps that must be addressed before network or physical deployment.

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

## Recommended reading order

1. [Project Charter](docs/PROJECT-CHARTER.md)
2. [System Architecture](docs/SYSTEM-ARCHITECTURE.md)
3. [Safety and Compliance Boundary](docs/SAFETY-AND-COMPLIANCE.md)
4. [Verification Strategy](docs/VERIFICATION-STRATEGY.md)
5. [Contributing Guide](CONTRIBUTING.md)

## Current repository status

The documentation and folder baseline is committed. The dashboard source export has been reviewed and a clean handoff package prepared, but the full application source, physical firmware, CAD/schematic files, PCB design, complete BOM and test evidence still need to be imported or supplied. A folder or template must not be interpreted as proof that a subsystem has been implemented or tested.

## Configuration and quality rules

- Separate design targets, measured results and verified capabilities.
- Use SI units, stable identifiers and revision-controlled drawings.
- Record exact component MPNs, manufacturer datasheets and verified ratings.
- Keep raw test evidence; do not overwrite failed or inconclusive runs.
- Never commit credentials, tokens, private keys, Wi-Fi passwords or personal data.
- Link requirements to design artifacts, verification procedures and results.
- Use issues and pull requests for changes affecting requirements, safety, interfaces or claimed performance.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).
