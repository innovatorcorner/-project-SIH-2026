# Low-Voltage Bench Test — Team-Reported Status

**Record ID:** SIH-MCB-HW-LV-001  
**Project:** SIH 2026 · Team Wried Wonders · PS 26029  
**Status:** Team reports test completed; independent audit package incomplete  
**Last updated:** 2026-12-30

## 1. Team-confirmed statement

The team has confirmed that voltage/current hardware testing was performed and verified by the team. The reported bench test point supplied for this record is:

| Parameter | Team-reported value |
|---|---:|
| Voltage test point | **12 V** |
| Current test point | **5 A** |
| Test classification | Low-voltage bench hardware test |
| Team status | Completed / team-reported verified |

This record captures the team's statement. It does not invent minimum/maximum readings, a waveform, a load profile, a duration, a supply model or an instrument reading that has not been provided in the current evidence package.

## 2. What this supports

It supports stating that the team reports completion of voltage/current hardware testing at a 12 V / 5 A bench test point.

It does **not**, by itself, establish:
- whether 5 A was the actual measured load current, a supply current limit or a nominal source rating;
- measurement accuracy, calibration traceability, repeatability or uncertainty;
- the behavior of every PCB, firmware or software revision;
- independent hardware safety validation;
- 10 kA short-circuit capability or testing across the 0.5–63 A MCB range;
- IEC 60898-1 conformity, product certification or accredited-laboratory status.

## 3. Evidence still needed for an independently reviewable result

Attach the original, unedited test record when available:

- Test date/time, location, operator and reviewer.
- Exact DUT identity, PCB revisions and as-built configuration.
- Power-supply make/model, rating and configured current limit.
- Clarification whether 5 A is measured current or the supply limit/rating.
- Voltage/current readings with units, range and measurement points.
- Multimeter/scope/current-sensor make/model and asset/serial ID.
- Calibration status/date and measurement uncertainty, where available.
- Load or test condition, duration, preconditions and acceptance criteria.
- Actual hardware photographs/video showing the test setup and instrument displays.
- Raw captures/log files and any deviations or failed runs.

Do not reconstruct missing raw readings from memory or edit original evidence. Add a dated supplemental record if more information is recovered later.

## 4. Simulation is a separate evidence class

The team also reports that simulation work was completed, and the source archive contains simulation models, logs and result files. These files must be labeled **simulation** and must not be presented as physical hardware measurements.

The source review identified a discrepancy in the Monte Carlo case: the detailed JSON records a failed result with 3.003% raw maximum error, while the narrative report describes a pass after auto-tare. Keep the original files and resolve the metric/acceptance criterion in a separate engineering note.

## 5. Safety and capability boundary

This document is an evidence-status record, not an operating procedure. Do not use it to energize equipment or reproduce a test. Hazardous-energy work requires qualified authorization, an appropriate controlled facility, engineered containment, independent protection and an approved procedure.

The 12 V / 5 A bench test point is not a 10 kA short-circuit test. The 10 kA condition and MCB current/pole coverage remain project targets unless separately demonstrated and assessed.
