# MCB Test System Dashboard — Video Review

**Source recording:** `Screen Recording 2026-11-28 193210.mp4`  
**Observed browser address:** `localhost:3000`  
**Recording properties:** 1360 × 688 pixels, 30 fps, approximately 4 min 49 sec  
**Review status:** UI walkthrough inspected; source-code and hardware behavior not yet verified.

## 1. Critical operating-mode boundary

A persistent top banner in the recording states:

> SIMULATION RIG-01 · 18.0 V AC LOW-ENERGY MODE · 40.000 kS/s V/I DMA CAPTURE (NOT FOR IEC COMPLIANCE VERDICT)

The selected test profile is labelled **Low-energy demonstration**, and its IEC 60898-1:2015 reference is described as **demonstration of the method only**. A later report screen also displays an explicit claim boundary stating that the result is not an IEC 60898-1 compliance result and identifies the phase as a low-energy demonstrator.

These are important safeguards in the UI copy and should remain visible anywhere simulated results are shown. Do not present this recording as evidence of 10 kA capability, IEC compliance, accredited testing or physical high-current operation.

## 2. Modules visible in the recording

| Module | Visible UI scope |
|---|---|
| Dashboard / Overview | Rig overview, connected/ready indicators, test fixture chamber monitor, rig-health panel, event timeline and control actions |
| Test Setup | MCB/sample identification, scan input, manufacturer/model/serial/batch/rated current fields, profile selection, target values, load configuration and validation results |
| Test Profiles | Profile library with approved/draft labels, profile version, checksum and recipe/limit information |
| Pre-Test Safety | Safety runway/checklist, enclosure/guard state, E-stop/protection, source/load and measurement checks, controller-ready indication |
| Live Test | Voltage/current/PF/frequency KPIs, simulated ADC/DMA stream, pre-trigger ring buffer and run-control rail |
| Waveform Analysis | CH1 voltage and CH2 current plots, cursor/zoom/pan controls, event markers and derived metrics |
| Results & Analysis | Peak values, voltage sag, Joule integral (I²t), phase/clearing-time indicators and waveform review |
| History & Reports | Test report display, report download action, traceability/seal section and claim-boundary text |
| Diagnostics / Alarm & Fault Center | Health/status indicators, alarm count and diagnostic entry points |
| Settings & Users | User/settings navigation and voice-prompt configuration |
| AI Assistant | AI Assistant navigation entry point; actual backend behavior not established by this recording |
| Voice support | English and Hindi (hi-IN) voice prompt controls and scenario previews |

## 3. Notable workflow shown

1. Open the dashboard and inspect rig status and the conceptual rig visualization.
2. Open Test Setup and enter/scan MCB sample information.
3. Select a low-energy demonstration profile and inspect setup validation.
4. Review the pre-test safety runway and controller readiness indicators.
5. Start a clearly labelled simulated test flow.
6. View voltage/current measurements and the captured waveform.
7. Inspect derived electrical analytics and test events.
8. Open report/history screens and inspect the traceability and claim-boundary section.
9. Review alarm, settings and bilingual voice-prompt screens.

This is a description of the visible UI sequence, not a verified execution of the physical test process.

## 4. Displayed sample values and test data

The recording shows example/demo values such as an 18 V AC low-energy mode, 40 kS/s acquisition label, a 100 ms measurement window, voltage/current/PF/frequency indicators and a simulated event timeline. A sample MCB/profile and example calibration/cryptographic-traceability fields are also visible.

Treat all such values, identities, signatures, calibration references, timestamps, seals and event measurements as **demonstration data until independently matched to source code, actual hardware, valid calibration certificates and immutable raw records**. Do not copy them into a released test report as real observations without that verification.

## 5. Review findings and actions for the source-code review

| Priority | Finding / question | Required follow-up |
|---|---|---|
| Critical | The recording is explicitly in low-energy simulation mode | Keep the mode banner persistent; propagate `SIMULATED` status into every KPI, event, export and report |
| Critical | Pre-Test Safety displays a full-pass state and controller-ready indication | Verify each check is sourced from a real, fresh input or marked simulated; prove fail-safe behavior independently |
| High | One screen shows a 6/6 checklist while another notification refers to all 22 safety checks passing | Reconcile the checklist denominator, grouping and notification count |
| High | UI contains labels such as connected, ready, approved and governance verified | Bind them to authenticated state, source, timestamp, reviewer identity and audit evidence; use demo labels for seeded data |
| High | Report includes calibration and cryptographic/traceability claims | Verify actual instrument identity/certificate, raw-data hashing, canonical report content, key storage, signature verification and audit trail |
| High | Report has an explicit non-compliance claim boundary | Preserve this boundary in every export and prevent simulated records from being presented as an IEC pass/fail verdict |
| Medium | Measurement tiles show uncertainty-like `±` values | Define whether these are resolution, tolerance, standard uncertainty or expanded uncertainty; link to calibration and uncertainty budget |
| Medium | Test profile includes recipe, load and timing parameters | Validate ranges, units, compatibility rules and approval/version checks against controlled requirements |
| Medium | AI Assistant, voice prompts and role/settings are visible | Test permission boundaries, offline behavior, language fallback and safe handling of alarms |

## 6. What this video does not establish

The recording alone cannot establish:
- That the displayed values came from physical sensors rather than a simulator.
- That 40 kS/s is achieved by a real ADC/DMA acquisition path.
- That any contactor, load bank, interlock or E-stop is wired and independently functional.
- That a calibration certificate is current or corresponds to the instrument shown.
- That the report hash, Merkle root, QR verification or digital signature is cryptographically implemented and correctly validated.
- That the device performs a standard-compliant short-circuit test or generates 10 kA.

## 7. Source-code review checklist

When the dashboard source ZIP is available, inspect:
- Application entry point, framework, dependencies and build/start scripts.
- Separation between simulator, mock data, hardware drivers and production modes.
- State machine for setup, safety permit, arm, run, abort, source-off and result sealing.
- Input validation and test-profile schema/version integrity.
- MCU communication layer, timeouts, stale data and disconnected-device behavior.
- Measurement units, scaling, sampling metadata, timestamps and signal validity.
- Role-based access and audit events for approval/settings actions.
- Report generation, hash/signature verification and immutable evidence storage.
- Tests for safety-check failures, missing sensors, communication loss, reset and simulated-mode export labeling.

## 8. Evidence classification

**Evidence type:** UI demonstration recording.  
**Supports:** The presence and visual flow of the screens listed above at the time of recording.  
**Does not support:** Hardware performance, safety validation, calibrated measurement accuracy, cryptographic assurance or standards compliance.
