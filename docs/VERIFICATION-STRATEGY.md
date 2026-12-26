# Verification and Validation Strategy

**Document ID:** SIH-MCB-VV-001 · **Revision:** A · **Status:** Draft

## Purpose
Demonstrate that each approved requirement is implemented correctly and that the assembled prototype behaves as intended within its explicitly approved operating envelope.

## Evidence hierarchy
1. Inspection: identity, configuration, presence and workmanship.
2. Analysis: calculations, tolerance/timing analysis and design review.
3. Simulation: model behavior under documented assumptions.
4. Bench verification: controlled measurement with suitable calibrated equipment.
5. Integrated verification: end-to-end behavior under an approved procedure.
6. Validation: evidence that the system meets the intended user need.

A simulation or software unit test is not a physical high-current test.

## Minimum test record
Record test ID/revision, linked requirements, date/time/location, operator/reviewer, DUT identity, hardware/firmware/software configuration, instrument IDs and calibration status, setup, environment, procedure revision, preconditions, acceptance criteria, raw observations, processed results, deviations, disposition and evidence links.

## Verification planning matrix

| Area | Method | Evidence location |
|---|---|---|
| Requirements | Review and traceability | `verification/requirements-traceability.csv` |
| Power rails | Inspection and controlled measurement | `verification/test-results/` |
| MCU firmware | Unit, static and bench testing | `firmware/` and `verification/` |
| Host application | Automated and functional tests | `software/` and `verification/` |
| Communication | Protocol, timeout and fault-handling tests in safe setup | `verification/test-results/` |
| Measurement chain | Range, linearity, repeatability and calibration assessment | `engineering-data/calibration/` |
| Protection | Competent independent review and approved proof tests | Approved safety evidence |
| Reporting | Database consistency, audit and output cross-check | `verification/test-results/` |

## Defects and deviations
Keep failed, interrupted and inconclusive runs. Record conditions, logs, affected revision, root cause, corrective action and regression evidence. Never alter raw evidence to make a result appear acceptable.

Use the test-plan and test-result templates in `verification/`. Adapt them to an approved procedure before use.
