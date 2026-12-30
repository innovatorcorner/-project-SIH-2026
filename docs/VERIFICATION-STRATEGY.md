# Verification and Validation Strategy

**Document ID:** SIH-MCB-VV-001 · **Revision:** B · **Status:** Evidence consolidation in progress

## Purpose

Demonstrate that each approved requirement is implemented correctly and that the assembled student prototype behaves as intended within its explicitly approved operating envelope. Every result must be traceable to the hardware/software revision and test conditions that produced it.

## Evidence hierarchy

1. **Inspection:** identity, configuration, presence and workmanship.
2. **Analysis:** calculations, tolerance/timing analysis and design review.
3. **Simulation:** model behavior under documented assumptions.
4. **Bench verification:** controlled measurement with suitable instruments.
5. **Integrated verification:** end-to-end behavior under an approved procedure.
6. **Validation:** evidence that the system meets the intended user need.

A simulation or software unit test is not a physical hardware test. A low-voltage bench test does not establish high-energy short-circuit capability or IEC conformity.

## Current project evidence

| Evidence area | Current status | Evidence location / next action |
|---|---|---|
| Low-voltage bench voltage/current | Team reports completed and verified at 12 V / 5 A | `test-results/LOW-VOLTAGE-BENCH-TEST-STATUS.md`; attach complete raw record before independent review |
| Simulation | Team reports completed; source archive contains models, logs and result files | Preserve original files; resolve the Monte Carlo JSON/narrative mismatch |
| Raspberry Pi edge software | 6/6 groups reported passed in source review | Rerun on exact public source revision and attach log |
| STM32 host-side unit suite | 7/7 groups reported passed | Rerun on exact source revision; clearly label host-side scope |
| Dashboard | Build not independently reproduced in review environment | Clean install/test/build with lockfile and captured output |
| PCB / schematic | Supplied reports exist; fresh DRC/ERC not performed in review environment | Run full checks using revision-paired native source, libraries and tool version |
| Measurement accuracy | Not yet independently established | Range, offset, linearity, repeatability, bandwidth, calibration and uncertainty records |
| Protection functions | Not fully verified | Competent review, physical inspection and approved proof-test evidence |
| 10 kA / IEC conformity | Not demonstrated | Separate high-energy facility and conformity-assessment process |

## Minimum test record

Record:
- Test ID, date/time, operator and reviewer.
- DUT identity, hardware revision and as-built configuration.
- Firmware, host software and procedure revisions.
- Power source model, rating, configured current limit and actual operating conditions.
- Instrument make/model, serial or asset ID, range and calibration status.
- Setup diagram/photo, environment and preconditions.
- Acceptance criteria defined before the test.
- Raw voltage/current/time observations, processed results and units.
- Deviations, interruptions, failure disposition and corrective actions.
- Evidence links and cryptographic hashes where useful.

For the team's reported 12 V / 5 A bench test, the current status is recorded in [LOW-VOLTAGE-BENCH-TEST-STATUS.md](test-results/LOW-VOLTAGE-BENCH-TEST-STATUS.md). That record intentionally does not invent instrument readings or a test procedure that have not been supplied to the repository.

## Simulation result handling

Keep model assumptions, source decks, logs and post-processing together. The current Monte Carlo case has a pass/fail discrepancy between the detailed JSON and its narrative interpretation. Do not silently rewrite either result; reconcile the criterion and calculation path in a separately reviewed correction note.

## Defects and deviations

Keep failed, interrupted and inconclusive runs. Record conditions, logs, affected revision, root cause, corrective action and regression evidence. Never alter raw evidence to make a result appear acceptable.

Use the test-plan and test-result templates in `test-plans/` and `test-results/`. Adapt and approve them through the appropriate engineering review before use.

## Safety boundary

Do not use this document as an operating procedure. Hazardous-energy tests require qualified authorization, a suitable facility, engineered containment, independent protection and an approved, revision-controlled procedure.
