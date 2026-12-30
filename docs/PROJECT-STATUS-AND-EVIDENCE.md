# Project Status and Evidence Ledger

**SIH 2026 · Team Wried Wonders · PS 26029**  
**Status:** Student prototype / engineering work in progress  
**Last reviewed:** 2026-12-30

## Current public-facing description

This project explores an automated MCB test workflow using an embedded controller, host HMI, measurement interfaces and structured records. The linked Google AI Studio console is a simulation/demo HMI. Do not describe it as a live 10 kA test rig or IEC-certified test instrument.

## Evidence status

| Claim / item | Current status | What the evidence supports |
|---|---|---|
| Raspberry Pi 3B+ host baseline | Selected platform in project context | Platform selection; complete as-built deployment still needs evidence |
| STM32 NUCLEO-F446RE controller | Selected platform in project context | Platform selection; complete board-level integration still needs evidence |
| Operator console | Source and app link supplied | Demo/simulation workflow, not physical high-current operation |
| Raspberry Pi edge test suite | 6/6 groups reported passed in source review | Software test result only; rerun on exact public commit for release |
| STM32 host-side unit suite | 7/7 groups reported passed in source review | Host-side/unit result only; not MCU hardware validation |
| Python syntax check | Passed in recorded review | Syntax check for reviewed files only |
| Gerber ZIP integrity | Passed in recorded review | Archive integrity only; not fabrication or electrical verification |
| Dashboard npm build | Not verified | Dependency install failed in review environment due network/registry issue |
| KiCad PCB DRC / schematic ERC | Not freshly verified | Run with matching native schematic, project rules and KiCad version |
| Measurement accuracy / calibration | Not established here | Requires traceable instruments, calibration and recorded test results |
| Independent hardware safety functions | Not fully verified | Requires schematic-level review, physical inspection and approved proof tests |
| 10 kA output / IEC 60898-1 conformity | Not demonstrated | Separate high-energy source, facility, protection, test procedure and competent conformity assessment required |
| Accredited lab / certified instrument | Not claimed | No supporting accreditation/certification evidence in repository |

## Keep the evidence credible

- Keep source files, design records, test logs, failed runs and unresolved issues.
- Mark each result with the exact source revision, test environment, method, acceptance criterion and result.
- A software unit test is not a hardware test.
- A simulation is not a physical fault test.
- A board filename containing “CERTIFIED” is not certification.
- A populated BOM is not proof of fitted or verified hardware.
- Do not delete failed or inconclusive evidence to make the project appear complete. Explain it and record corrective work.

## Before SIH judging / public release

1. Confirm the demo link opens in viewer mode without exposing creator chat, account credentials or edit access.
2. Verify repository source matches the demo/video and identify simulated data clearly.
3. Re-run tests from a clean checkout and attach logs tied to the commit SHA.
4. Add matching KiCad schematic/project files and run DRC/ERC with saved reports.
5. Reconcile PCB identity, BOM revision, firmware pin mapping and actual host/controller models.
6. Add dated photos/video of the actual assembled prototype and label each image as actual hardware, simulation, CAD or concept.
7. Record the current prototype's measured operating envelope and limits.
8. Remove unsupported words such as “certified”, “compliant”, “tamper-proof”, “10 kA tested” or “independent safety verified” unless evidence specifically supports them.

## Safety

High-current short-circuit work can cause fatal shock, arc flash, fire, stored-energy release and mechanical rupture. This repository is not an operating procedure or authorization to energize equipment. Hazardous testing requires qualified review, suitable facilities, engineered containment, independent protection and approved procedures.
