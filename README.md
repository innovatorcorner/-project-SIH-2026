# Automated High-Current Short-Circuit Test System for MCBs — SIH 2026

**Team:** Wried Wonders  
**Problem Statement ID:** 26029  
**Project:** Automated High-Current Short-Circuit Test System for IEC 60898-1:2015 MCB Compliance  
**Blueprint name:** Automated MCB Short-Circuit Test Automation Platform

## Project Overview
This project aims to automate the short-circuit testing workflow for miniature circuit breakers (MCBs), including controlled test setup, measurement, waveform capture, safety monitoring, and report generation.

The system architecture separates the user interface and logging from the embedded control and safety functions. Raspberry Pi 3B+ is intended for HMI, SQLite logging, and report generation; STM32 NUCLEO-F446RE handles real-time embedded control and measurement interfacing.

## Prototype Scope and Important Disclaimer
The current student prototype is a bounded demonstrator. **It is not claimed to generate 10 kA, to be IEC 60898-1 certified, or to be a certified laboratory test instrument.** Any high-current or mains-related testing must use properly engineered isolation, enclosure, interlocks, protection, and supervised test procedures. Do not operate hazardous power circuits based only on this repository's documentation.

## Target MCB Coverage
- Rated current range planned for the project: 0.5–63 A
- Pole configurations considered: SP, SPN, DP, TP, FP
- Reference standard: IEC 60898-1:2015
- High-current test conditions are a design target, not a verified prototype capability.

## System Components
- Raspberry Pi 3B+: HMI, data logging, SQLite database, and report generation
- STM32 NUCLEO-F446RE: embedded control and real-time acquisition/control tasks
- Measurement, power, and protection subsystems: document their exact design and verified ratings in the relevant hardware folders

## Repository Structure
| Folder | Contents |
|---|---|
| `docs/` | Project overview, requirements, architecture, design decisions, standard references |
| `hardware/` | Circuit diagrams, wiring, power stage, protection, enclosure, PCB and CAD files |
| `firmware/` | STM32 firmware, drivers, control logic, acquisition and communication |
| `software/` | Raspberry Pi HMI, database, report generation, host-side utilities |
| `testing/` | Test plans, calibration notes, verification results, test logs |
| `bom/` | Bill of materials, component specifications, sourcing and cost |
| `media/` | Photos, prototype videos, diagrams and presentation assets |
| `reports/` | Project reports, SIH submission documents and generated sample reports |

## Getting Started
1. Review the project scope and safety notes in `docs/`.
2. Check hardware and firmware prerequisites before building or running anything.
3. Keep credentials, API keys, passwords, private certificates, and local environment files out of Git.
4. Document test conditions and results; clearly distinguish measured results from intended specifications.

## Project Status
Student engineering prototype / SIH 2026 project. Add verified implementation details, build instructions, test evidence, and team contributions as files are committed.

## Team
Wried Wonders
