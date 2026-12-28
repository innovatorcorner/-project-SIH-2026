The operator uses this screen to:

1. Register the MCB sample and identify the operator.
2. Select and inspect an approved test profile.
3. Validate required form fields and profile compatibility.
4. Check the availability and validity of controller, sensor, and safety feedback.
5. Save the setup and proceed to Pre-Test Safety only when software validation passes.
6. Keep test initiation disabled until the independent safety system confirms all required permissives.

## 2. Visual design and layout

### Overall style

- Dark industrial theme: charcoal/navy background, high-contrast text, restrained blue accent.
- Green: verified/ready only.
- Amber: warning or unverified.
- Red: fault or unsafe state.
- Grey: unavailable, disconnected, or not applicable.
- Always pair colours with text and/or icons; never rely on colour alone.
- Use large, clearly separated controls suitable for laptop and touch displays.
- Display a persistent demo/simulation banner when applicable.
- Do not display fabricated live measurements or pretend that unverified hardware is connected.

### Header / global status bar

Show:

- Product name: `MCB TEST SYSTEM`
- Reference: `IEC 60898-1:2015 | Prototype HMI`
- System state: `IDLE`, `VALIDATING`, `READY`, `RUNNING`, `COMPLETE`, `ABORTED`, `FAULT`, `OFFLINE`
- Raspberry Pi application status
- STM32 communication state: `Connected`, `Disconnected`, `Unverified`
- Safety interlocks: `Verified`, `Not verified`, `Fault`
- E-stop circuit feedback: `Healthy`, `Active`, `Fault`, `Unverified`
- Active test ID (if any)
- Authenticated operator and local date/time

The HMI must not claim an E-stop is healthy unless actual feedback from the appropriate safety circuit is available and valid.

### Left navigation

1. Dashboard
2. Test Setup
3. Test Profiles
4. Pre-Test Safety
5. Live Test
6. Results & Analysis
7. History & Reports
8. Diagnostics
9. Settings / User Management
10. Alarm & Fault Center

Mark the current page clearly. Disable or guard navigation actions that could disrupt an active test; never let navigation bypass the controller's safety state.

---

## 3. Main content: three-column layout

### Panel A — MCB Information

Required fields:

- Sample ID — prefilled `MCB-DEMO-001`
- Manufacturer
- Model / Type
- Rated current, `In`, with unit
- Rated voltage, `Un`, with unit
- Pole count
- Trip curve, where applicable
- Declared rated short-circuit capacity, `Icn`, with unit
- Operator identity, taken from the authenticated session where possible

Optional fields:

- Batch / lot number
- Barcode / QR code
- Serial number
- Notes / remarks

Buttons:

- `Scan Barcode` — optional future capability; show only if a scanner is supported.
- `Save Sample` — save validated metadata.
- `Reset Form` — clear unsaved form values only, with confirmation if data could be lost.

Validation behaviour:

- Required fields must not be blank.
- Numeric values must be finite and positive.
- Units must be explicit and stored in normalized form.
- Sample ID must match the configured allowed-character policy and be unique within the record store.
- Do not silently replace or overwrite an existing sample/test record.
- Manufacturer/model and MCB ratings are metadata; they do not by themselves prove the sample is suitable for a selected procedure.
- Any allowed numeric ranges must be defined by the approved application/profile specification, not invented from the mockup.

### Panel B — Selected Test Profile

Default profile:

- Name: `Low-energy demonstration`
- Profile ID: `DEMO-001` (example identifier; configure to match the actual profile registry)
- Revision: `v1.0` (example only)
- Mode: `DEMONSTRATION`
- Purpose: demonstrate UI flow, controller communication, data logging, and bounded low-energy measurement
- Explicit limitation: `Not a substitute for IEC 60898-1 certified high-current testing`

Show:

- Profile name and unique ID
- Profile revision and approval status
- Profile mode: `SIMULATION`, `LOW-ENERGY DEMO`, or `VALIDATED TEST`
- Test objective and supported sequence
- Required sensor channels and their validity requirements
- Required interlocks
- Profile parameter limits and units
- Compatibility result with the registered sample
- Profile revision history / author / approval record, if available

Buttons:

- `Load Profile`
- `View Full Profile Details`
- `Change Profile` — requires re-validation after a change.
- `Duplicate Profile` — engineer/admin permission only; new profile must be unapproved until reviewed.
- `Edit Profile` — restricted to authorized roles, with revisioning and audit logging.

Safety rule: Do not show an actual short-circuit current, duration, or source setting as a real command unless it is specified by an approved procedure and supported by validated hardware. In simulation mode, every generated value must be labelled `SIMULATED`.

### Panel C — Validation & Safety Check

Show each item with a status, explanation, and timestamp/age where relevant:

- Required form fields
- Sample ID format and uniqueness
- Profile loaded and approved for the selected mode
- Sample/profile compatibility
- Raspberry Pi application health
- STM32 link and heartbeat
- Measurement-channel health and data freshness
- Sensor calibration status, if applicable
- Guard/enclosure feedback, if fitted
- E-stop circuit feedback
- Source/contactor feedback, if fitted
- Interlock feedback
- Data storage availability
- Active faults

Status labels:

- `PASS` — check completed and verified
- `FAIL` — check failed
- `NOT VERIFIED` — evidence unavailable or not trustworthy
- `NOT CONNECTED` — hardware absent/disconnected
- `SIMULATED` — software-generated state only
- `NOT APPLICABLE` — only when explicitly permitted by the selected profile

Buttons:

- `Validate Setup`
- `Run Diagnostics`
- `View Fault Details`
- `Acknowledge Alarm` — acknowledges display state only; does not clear the underlying fault.
- `Next: Pre-Test Safety` — available only when all setup validation checks pass.
- `Start Test` must not be offered as an enabled action on this setup screen unless the system architecture explicitly places it here and every required safety permissive is verified. Prefer arming/starting from a separate reviewed screen.

---

## 4. Bottom action bar

Left:

- `Reset Form`

Middle status notice:

- In demo mode: `Demonstration mode. Values may be simulated. Do not use for real high-current testing.`
- If hardware state is unknown: `Hardware/safety state unverified. Test initiation inhibited.`

Right:

- `Save Sample`
- `Validate Setup`
- `Next →` (Pre-Test Safety)

Button states:

- Save Sample: enabled only when required sample fields pass local validation.
- Validate Setup: enabled when a profile and sample form are available.
- Next: disabled until setup validation passes.
- Any unsafe/unverified interlock: show a prominent warning and inhibit test initiation.
- Never allow a browser action to bypass a controller-side interlock or hardware safety function.

---

## 5. Validation rules

| ID   | Rule                                                  | Failure response                                                                              |
| ---- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| V-01 | Required fields present                               | Highlight missing fields; block saving a complete setup                                       |
| V-02 | Sample ID format valid                                | Show allowed format; do not silently rewrite ID                                               |
| V-03 | Sample ID uniqueness checked                          | Require deliberate review if duplicate; never silently overwrite                              |
| V-04 | Numeric values finite and positive                    | Reject NaN, infinity, zero, negative, and malformed values                                    |
| V-05 | Units are explicit and supported                      | Block validation if units are missing or ambiguous                                            |
| V-06 | Values are within approved profile/application bounds | Reject out-of-range values; do not invent limits                                              |
| V-07 | Profile ID and revision exist                         | Block progression if profile is missing                                                       |
| V-08 | Profile status permits selected mode                  | Block use of unapproved/retired profile for controlled operation                              |
| V-09 | Sample/profile compatibility verified                 | Show reason and block progression if incompatible                                             |
| V-10 | Controller heartbeat valid                            | Inhibit test; show disconnected/stale state                                                   |
| V-11 | Measurement channels valid and fresh                  | Inhibit test; mark data invalid                                                               |
| V-12 | Safety feedback independently verified                | Inhibit arming/start; UI indication alone is insufficient                                     |
| V-13 | E-stop circuit healthy and reset procedure satisfied  | Keep source inhibited until the prescribed reset sequence completes                           |
| V-14 | No unresolved blocking fault                          | Keep progression/start inhibited                                                              |
| V-15 | Data storage available                                | Do not start a traceability-required test if records cannot be reliably persisted             |
| V-16 | Configuration/profile change after validation         | Invalidate prior validation and require re-validation                                         |
| V-17 | Power loss or communications recovery                 | Never auto-resume; return to a defined safe state and require operator review                 |
| V-18 | Simulation data displayed                             | Permanently label generated values as `SIMULATED`; never report them as physical measurements |

---

## 6. Safe-state and test-state model

Recommended application states:

- `IDLE` — no active run; test source inhibited.
- `VALIDATING` — form/profile checks are running; no test initiation.
- `READY` — setup checks passed; this alone does not prove the physical safety system is ready.
- `ARMED` — only if the hardware architecture explicitly supports a separately verified arming stage.
- `RUNNING` — controller reports active sequence and valid monitoring.
- `COMPLETE` — sequence ended; results still require validity/acceptance evaluation.
- `ABORTED` — run stopped by operator or controlled abort request.
- `FAULT` — blocking fault; source must be driven to the defined safe state by independent protection.
- `OFFLINE` — controller/application communication unavailable; no new test can start.

### Fault response

1. Controller-side safety logic and independent protection take precedence over UI behaviour.
2. Communication loss, invalid/stale measurements, unsafe interlock feedback, or an E-stop event must trigger the response defined by the validated hardware safety design.
3. Inhibit new starts and do not auto-restart after recovery.
4. Record the event, time, last valid state, fault reason, and available measurements.
5. Require fault cause clearance and the prescribed reset procedure before re-arming.
6. Resetting or acknowledging a UI alarm must never itself energize the source.

---

## 7. Results and report fields

Each test record should preserve:

- Unique test/run ID
- Sample ID and sample metadata
- Operator identity
- Profile ID and immutable revision
- Application version and STM32 firmware version
- Mode: simulation, low-energy demo, or validated test
- Start/end timestamps
- Raw measurement data and units, if actually acquired
- Measurement validity and calibration metadata, if applicable
- State transitions, alarms, interlock events, abort reason
- Evaluation criteria/revision and evaluation result
- Report creation time and export history

Permitted result labels:

- `PASS` — all applicable criteria evaluated successfully using valid data.
- `FAIL` — one or more applicable criteria failed.
- `ABORTED` — test sequence did not complete normally.
- `INVALID DATA` — measurements/configuration are insufficient or invalid.
- `DEMO COMPLETE` — demonstration sequence completed; not an IEC compliance result.
- `NOT EVALUATED` — no valid acceptance decision has been made.

Never turn `DEMO COMPLETE` into `PASS` for IEC compliance.

---

## 8. Future roadmap

### Phase A — current low-energy prototype

- Dashboard and Test Setup form
- Sample registration and local SQLite records
- Fixed, bounded demonstration profiles
- Explicit simulation/demo labels
- Pi–STM32 communication status
- Sensor validity and freshness indicators
- Pre-Test Safety checklist
- Fault/event log and safe-state UI
- Basic CSV/PDF reporting
- Offline operation

### Phase A.2 — robustness

- Role-based permissions
- Profile revisioning and approval workflow
- Audit log for all critical configuration changes
- Database backup/restore
- Automated UI/controller fault-injection tests
- Data integrity checks and storage monitoring
- Clear diagnostics for missing hardware

### Phase B — future industrial integration (not currently implemented)

- Integration with a qualified high-current source and appropriate engineered protection
- Validated measurement chain and acquisition bandwidth
- Calibration and measurement uncertainty records
- Interlocked test fixture/enclosure with independently validated safety functions
- Approved test procedures and profile governance
- Controlled result review and report sign-off
- Repeatability/reproducibility evidence
- Formal standards and conformity assessment by competent personnel/laboratory

Do not present Phase B capabilities as implemented until they are physically integrated, validated, and supported by evidence.

---

## 9. Suggested software architecture

- **Frontend:** local web HMI, responsive, accessible, clear state labels.
- **Backend:** local service on Raspberry Pi; validates form and profile data; persists records.
- **Controller link:** documented message protocol to STM32 with heartbeat, sequence/run IDs, freshness, checksums or integrity checks as appropriate, and explicit fault states.
- **Safety layer:** independent hardware safety and protection; not delegated to browser/Python/SQLite.
- **Database:** SQLite for samples, profiles/revisions, test runs, events, and audit records.
- **Reporting:** exports generated from stored records with mode and limitations clearly stated.

All test commands must be validated by the backend and controller. A hidden or disabled frontend button is not an access-control or safety boundary.

---

## 10. Acceptance checklist for this screen

- Sample ID is prefilled as `MCB-DEMO-001`.
- Low-energy demonstration profile is clearly selected.
- Demo/IEC limitation banner remains visible.
- Required fields and units are validated.
- Duplicate IDs cannot silently overwrite records.
- Profile revision and mode are visible.
- Hardware status is sourced from actual feedback or marked unverified.
- Missing or stale controller/sensor data inhibits progression.
- Interlock/E-stop unverified states are prominent.
- Profile or form changes invalidate previous validation.
- Next is disabled until validation passes.
- Fault acknowledgement is distinct from fault reset.
- Simulation data can never be mistaken for physical measurements.
- No browser-only action can bypass independent safety protection.
- Test records preserve the configuration and events used for evaluation.