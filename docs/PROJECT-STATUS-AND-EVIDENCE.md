# Project Status and Evidence Ledger

**SIH 2026 · Team Wried Wonders · PS 26029**  
**Status:** Student-built low-voltage prototype and simulation work; evidence package being consolidated  
**Last reviewed:** 2026-12-30

## Current public-facing description

The team is developing an automated MCB short-circuit test workflow using an STM32 embedded controller, Raspberry Pi supervisory HMI, measurement interfaces, data handling and report generation. The team confirms that voltage/current hardware testing and simulation work have been completed. The reported bench test point is **12 V / 5 A**.

The public record must distinguish team-confirmed work from evidence independently auditable by a judge. Detailed raw bench readings, instrument details, exact setup, date and test report have not yet been attached to this repository update. The Google AI Studio console is a UI/demo environment and must not be presented as proof of live 10 kA hardware operation.

## Evidence status

| Claim / item | Current status | What the evidence supports |
|---|---|---|
| Raspberry Pi 3B+ host baseline | Selected platform in project context and source package | Host/HMI platform selection; final as-built deployment record still required |
| STM32 NUCLEO-F446RE controller | Selected platform in project context and source package | Embedded controller selection; board-level integration evidence should be attached |
| Low-voltage voltage/current hardware test | **Team-reported completed at 12 V / 5 A** | Team confirms the hardware test was performed and verified by the team. The repository still needs the raw readings, test date, hardware revision, supply/current-limit details, measuring-instrument identity/calibration status, setup photos and signed result sheet for external audit. |
| Simulation work | Completed according to the team; source archive contains decks, logs and JSON results | Simulation artifacts exist. One Monte Carlo pass/fail interpretation discrepancy remains open; see below. |
| Operator console | AI Studio app link supplied | UI/demo flow; simulated waveforms/status are not proof of live hardware control |
| Raspberry Pi edge test suite | 6/6 groups reported passed in source review | Software test result only; rerun against the exact published source revision |
| STM32 host-side unit suite | 7/7 groups reported passed in source review | Host-side/unit result only; not an on-board hardware validation |
| Python syntax check | Passed in recorded review | Syntax check for reviewed Python source only |
| Gerber ZIP integrity | Passed in recorded review | Archive integrity only; not fabrication or electrical verification |
| Dashboard npm build | Not independently verified in review environment | A clean dependency install/build and reproducible log are still required |
| KiCad PCB DRC / schematic ERC | Not freshly re-run in review environment | Supplied error-severity JSON files are not a fresh full DRC/ERC sign-off |
| Measurement accuracy / calibration | Not established by the current public record | Requires instrument identity/calibration, range, linearity, repeatability and uncertainty evidence |
| Independent hardware safety functions | Not fully verified | Requires schematic-level review, physical inspection and approved proof tests |
| 10 kA output / IEC 60898-1 conformity | **Not demonstrated** | Separate high-energy source, facility, protection, test procedure and competent conformity assessment required |
| Accredited lab / certified instrument | Not claimed | No supporting accreditation/certification evidence in repository |

## Simulation discrepancy that must remain visible

The detailed `ltspice_6angle_results.json` records `angle3_monte_carlo_50.PASS = false` and a raw maximum absolute error of 3.003%. The narrative report describes the case as passing after firmware auto-tare, with error at or below 1.48%. These are not the same assertion. Preserve both source records and close the discrepancy only after the metric, threshold, processing sequence and acceptance criterion are reconciled.

## Keep the evidence credible

- Label evidence as **team-reported**, **source-reported**, **independently reproduced**, or **reviewed**.
- Keep raw captures and failed/inconclusive runs unchanged.
- Record the exact hardware, firmware, software and document revisions used.
- A software unit test is not a hardware test.
- A simulation is not a physical bench measurement.
- A 12 V / 5 A low-voltage test does not establish a 10 kA fault capability.
- A populated BOM or PCB file is not proof that every listed component was fitted or verified.
- A board filename containing “CERTIFIED” is not certification.

## Before SIH judging / public release

1. Verify that the AI Studio demo opens in viewer mode without exposing creator chat, edit access or credentials.
2. Match the public demo/video to the actual prototype and label simulated behavior.
3. Publish the low-voltage bench-test report with date, board revisions, supply details, instrument model/ID, calibration status, raw voltage/current readings, load/conditions, acceptance criteria, deviations and photos.
4. Re-run the Pi and STM32 software suites from a clean checkout and attach logs tied to the commit SHA.
5. Run KiCad DRC/ERC with the matching native files, libraries, rule settings and tool version; retain complete reports.
6. Reconcile PCB identity, BOM revision, firmware pin mapping, actual host/controller models and dashboard legacy labels.
7. Attach dated photos/video of the actual assembled prototype. Label each image as actual hardware, simulation, CAD or concept.
8. Keep the high-energy target and IEC conformity scope separate from low-voltage bench testing.

## Safety

High-current short-circuit work can cause fatal shock, arc flash, fire, stored-energy release and mechanical rupture. This repository is not an operating procedure or authorization to energize equipment. Hazardous testing requires qualified review, suitable facilities, engineered containment, independent protection and approved procedures.
