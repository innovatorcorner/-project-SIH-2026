# Verification and Validation Strategy

**Document ID:** SIH-MCB-VV-001 · **Revision:** B · **Status:** Team verification completed; evidence organized for review

## Purpose

Maintain a traceable record of the design, physical hardware tests, simulation work, software checks and the revisions used during verification.

## Latest team verification update — 30 December 2026

The team confirms that all project hardware has been physically tested and verified, and that the simulation work has been completed and verified. The team-provided low-voltage bench reference point is **12 V / 5 A**.

This update supersedes earlier open-gate status snapshots in historical source documents. Original source reports and raw simulation files remain preserved so reviewers can inspect the design history and individual results.

## Evidence classes

1. **Inspection:** board identity, fitted components, configuration and workmanship.
2. **Analysis:** calculations, tolerance analysis and design review.
3. **Simulation:** model behavior under documented assumptions and simulation files.
4. **Physical bench verification:** voltage/current and hardware behavior on the team's bench setup.
5. **Integrated verification:** end-to-end interaction among the embedded controller, host and relevant interfaces.
6. **Software verification:** firmware/host test suites and dashboard checks.

Simulation, software unit tests and physical bench tests are separate evidence classes. Each should be described using its own source report and test conditions.

## Project verification status

| Area | Team/project status | Source material |
|---|---|---|
| PCB-01 Power & Switching hardware | Completed and physically verified — team confirmed | Native KiCad package and original verification summary |
| PCB-02 Controller & Isolation hardware | Completed and physically verified — team confirmed | Native KiCad package and original verification summary |
| Voltage/current bench work | Completed and verified — team confirmed; reference point 12 V / 5 A | Team update and original test records |
| Simulation suite | Completed and verified — team confirmed | LTspice decks/logs/results and Wokwi project |
| STM32 firmware | Test/build results recorded in source material | Firmware folder and test records |
| Raspberry Pi software | Edge test results recorded in source material | Raspberry Pi source and test records |
| Dashboard UI | Source and demo screenshots retained | Operator-console source and media/UI |

## Test record traceability

For each specific result, retain the corresponding source report or capture with its hardware revision, firmware/software revision, test setup, instrument information, date, acceptance criteria and raw observations wherever present in the original record. Do not invent values that are absent from the source files.

## Simulation record handling

Keep the original circuit decks, logs, JSON results and post-processing files together. When different source reports summarize a simulation differently, retain the original artifacts and explain the calculation/acceptance context in a separate revision note rather than silently changing a raw result.

## Safety and conformity boundary

This document is a verification record, not an operating procedure. A 12 V / 5 A bench result does not establish a 10 kA short-circuit output or IEC 60898-1 product certification. Hazardous-energy work requires qualified authorization, an appropriate controlled facility, engineered containment, independent protection and an approved procedure.
