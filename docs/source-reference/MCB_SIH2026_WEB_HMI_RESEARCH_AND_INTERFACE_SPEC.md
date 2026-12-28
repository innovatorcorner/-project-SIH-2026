# MCB SIH 2026 — Web HMI Research, UX and Industrial Software Architecture Specification

**Project:** Automated High-Current Short-Circuit Test Automation Platform for MCBs  
**Team:** Wried Wonders · **Problem Statement:** 26029 · **Team ID:** 161530  
**Specification:** HMI/UX and application architecture, v1.0  
**Target platform:** Raspberry Pi 3B+ + STM32 NUCLEO-F446RE + local operator browser  
**Release class:** R&D / bounded Phase-A low-energy prototype; not an IEC conformity or functional-safety certification release.

---

## 1. Executive decision

### Build a local web HMI, not a native desktop application

Build a **single-node, offline-first web application hosted on the Raspberry Pi**. The operator opens it in a browser on a dedicated local workstation or in Chromium kiosk mode on a display attached to the Pi. Use React + TypeScript for the UI and FastAPI + Python for the application/backend. The STM32 is the deterministic acquisition and embedded-state controller. A single backend device actor owns the serial link. Independent hardwired interlocks remain authoritative for electrical safety.

This is the best-fit choice for this specific project and constraint set—not a claim that web technology is universally superior to every commercial industrial system.

Reasons:

1. **No install/update burden on the operator station:** production frontend assets are served locally by the Pi.
2. **Offline operation:** test execution and evidence capture do not depend on internet, cloud, DNS, or third-party services.
3. **UI/control separation:** the browser can display and request actions but cannot directly access serial, GPIO, relays, or the test source.
4. **Works before parts arrive:** simulator and synthetic captures use the same application contracts as future hardware integration.
5. **Traceable release path:** firmware version, board configuration, profile, calibration, analysis version, raw artifact and report are tied together.
6. **Appropriate complexity:** one Pi, one rig and one operator station do not justify microservices, Kubernetes, a remote database, MQTT control, or a distributed architecture.

### Explicit boundary

The browser/Pi software is **not** the independent safety system. Software may request a state change but cannot establish that a source is off without independent physical feedback. E-stop, guard, overcurrent, thermal and source/selector interlocks must operate independently of the browser and ordinary application software. This is an architectural requirement, not a claim of certification.

---

## 2. What the project actually is

This software is a combined:

- local test-station HMI;
- profile and run-sequence manager;
- embedded-device communication layer;
- deterministic raw-data acquisition interface;
- offline measurement-analysis pipeline;
- evidence/artifact management system;
- reproducible engineering report generator;
- diagnostics, fault and audit-history interface.

It is not just a dashboard. It is not an ordinary public website. It is not a substitute for lab-rated short-circuit equipment.

### Phase-A truth boundary

The current Phase-A concept uses a bounded 18 V source and a 30 Ω ballast. Based on the project’s stated model, the nominal current is around 0.59 A. This validates the digital control, low-energy measurement and evidence workflow; it does **not** reproduce a high-current short-circuit test or establish IEC 60898-1 Icn/Ics conformity. IEC’s published scope for IEC 60898-1 includes AC circuit-breakers with short-circuit capacities up to 25 kA, which is far outside the bounded Phase-A demonstrator’s claim. See the [IEC publication page](https://webstore.iec.ch/en/publication/66269).

The UI must make this boundary visible in its language, result types and report templates—not hide it in a footnote.

---

## 3. Research basis and external benchmark patterns

The following are public product/standards pages reviewed for this design. They are used as reference patterns, not as proof that this project is equivalent to those products or standards.

### 3.1 Industrial HMI guidance

- [ISA-101 series — Human-Machine Interface design](https://www.isa.org/standards-and-publications/isa-standards/isa-101-standards): provides a lifecycle framework for HMI design, including usability, screen structure, consistency and operator situational awareness.
- [ISA-18 alarm-management series](https://www.isa.org/standards-and-publications/isa-18-series-of-standards): highlights alarm identification, prioritization, actionable notifications, alarm lifecycle and reduction of nuisance/alarm floods.
- [ISO 13850:2015](https://www.iso.org/standard/59970.html): describes principles for emergency-stop functions on machinery. It does not mean a software button is equivalent to a physical E-stop or makes this project compliant.

**Design inference:** use stable navigation, subdued neutral surfaces, a persistent state/alarm area, alarm priorities, explicit fault wording, and controls that match the actual state machine. Do not make the interface look “safe” merely by showing a green badge.

### 3.2 Test-instrument software

- [NI FlexLogger](https://www.ni.com/en/shop/data-acquisition-and-control/flexlogger.html): a reference for channel-oriented configuration, trends/waveforms and logging workflows.
- [NI TestStand UI development guidance](https://www.ni.com/en/support/documentation/supplemental/08/teststand-user-interface-development-best-practices.html): explicitly describes a modular architecture and a separation between operator UI and the underlying test application.
- [Keysight PathWave BenchVue](https://www.keysight.com/in/en/products/software/pathwave-test-software/benchvue-software.html): a reference for instrument-control applications, logged data and automated measurement flows.
- [PicoScope 7 user guide](https://www.picotech.com/download/manuals/PicoScope_7_User_s_Guide_psw7.en.pdf): documents waveform and persistence visualization techniques useful when examining glitches. The Pi HMI should use only the ideas it can support without compromising responsiveness.
- [Siemens WinCC Unified](https://www.siemens.com/en-us/products/simatic-hmi/wincc-unified-software/): a reference for coherent machine overview, trends, states and alarm navigation.

**Design inference:** borrow good information hierarchy from industrial HMIs and measurement tools, but keep the product-specific workflow tailored to a single MCB Phase-A bench. Do not copy dense vendor screens or attempt a general-purpose SCADA platform.

### 3.3 Platform and security

- [Raspberry Pi 3B+ specifications](https://magazine.raspberrypi.com/articles/raspberry-pi-3bplus-specs-benchmarks): 1 GB RAM and microSD storage are the key constraints for UI and storage design.
- [STM32F446RE product page](https://www.st.com/en/microcontrollers-microprocessors/stm32f446re.html): the part includes a Cortex-M4 at up to 180 MHz, ADCs, DMA and timers, supporting the planned embedded acquisition split.
- [NIST SP 800-82 Rev. 3](https://csrc.nist.gov/pubs/sp/800/82/r3/final): OT security guidance, published September 2023. As of this review, NIST also points to an initial public draft of Revision 4; treat a draft as a draft, not as the current final edition.
- [OWASP ASVS 5.0](https://owasp.org/www-project-application-security-verification-standard/): a current requirements framework for verifying web-application security.
- [SQLite PRAGMA documentation](https://www.sqlite.org/pragma.html): documents the durability differences among `FULL`, `NORMAL` and `OFF` synchronous modes.

**Design inference:** use a lightweight, single-origin, same-host application; minimize software services; restrict access to an isolated local network; pin dependencies; and treat raw evidence durability as more important than benchmark write speed.

---

## 4. Web app vs desktop app vs dashboard-builder

Qualitative fit for this project, not a universal product ranking:

| Option | Fit | Decision | Reason |
|---|---:|---|---|
| **Local React + FastAPI web HMI** | **Best fit** | **Choose** | Small deployment surface, clear front-end/backend boundary, usable from Pi display or dedicated local browser, good simulator path |
| Native Qt/PySide desktop app | Good alternative | Not first choice | Can work well locally but requires desktop packaging, OS integration and UI updates; offers no needed advantage because serial is owned by backend/firmware |
| Electron desktop app | Weak fit on Pi 3B+ | Avoid | Larger runtime and memory footprint than needed |
| Streamlit/Gradio | Good for a quick research demo | Do not use as final control HMI | Fast prototyping, but complex stateful operator flows, versioned artifacts, role policies and precise fault interactions are easier to control in a purpose-built UI |
| Node-RED dashboard | Good for quick lab integration | Optional lab tool only | Rapid event wiring but risks scattering important domain/state logic through visual flows; not the chosen source of truth |
| Grafana | Good for read-only trends | Optional future add-on | Good at observability/telemetry, not a primary run-sequencing and safety-gated test workstation |
| Commercial NI/Keysight/Siemens platform | Strong industrial benchmark | Not realistic for current budget/board stack | Proven tool families, but the scope is a custom, low-cost STM32-based rig; licence, integration and supported-hardware fit need independent evaluation |
| Cloud-first web control | Poor fit | Reject | Creates unnecessary external dependencies and remote-control attack surface for a local physical test bench |

### Deployment choice

- **Primary:** dedicated local workstation browser or Pi-attached monitor in kiosk mode.
- **Operator controls:** available only on the designated station; no mobile ARM/TEST control.
- **Optional mobile/tablet view:** read-only status/report view only, behind local access controls, and not enabled in the initial release.
- **PWA/offline cache:** optional later for static UI shell only. It must never queue commands for replay after reconnecting. A stale or cached page must not be able to start an experiment.
- **Remote/cloud service:** no role in Phase-A control. Any future telemetry export must be one-way/export-only.

---

## 5. Final software architecture

```mermaid
flowchart TB
    OP[Operator at dedicated station] --> UI[React + TypeScript HMI]
    UI --> API[FastAPI single-node application]
    API --> POLICY[Run coordinator + domain state policy]
    POLICY --> ACTOR[Exclusive device actor]
    ACTOR --> PORT[DevicePort interface]
    PORT --> SIM[Simulator adapter]
    PORT --> UART[Serial adapter]
    UART <--> MCU[STM32F446RE]
    MCU --> ADC[Timer-triggered ADC + DMA + raw ring]
    MCU --> FB[Feedback / embedded state]
    HW[Independent hardwired interlock chain] -.-> SOURCE[Bounded Phase-A source]
    FB -. reported only .-> API
    API --> DB[(SQLite metadata and audit)]
    API --> STORE[Raw artifact store]
    STORE --> ANALYZER[Versioned offline analyzer]
    DB --> REPORT[Report renderer]
    ANALYZER --> REPORT
```

### 5.1 Responsibilities by layer

| Layer | Owns | Must never own |
|---|---|---|
| Browser UI | Render data, edit draft profile, operator confirmations, display saved records | Direct UART/GPIO, ADC timing, safety authority, direct raw filesystem writes |
| FastAPI/application services | Request validation, role/capability policy, orchestration, domain events, persistence and report requests | High-rate sample timing, independent electrical protection, unverified source-state inference |
| Run coordinator | Legal command sequence, state transitions, active-run lock, deadlines, reconciliation | Auto-retry of ambiguous START/ARM; overriding hardware faults |
| Device actor | The one serial port owner, session/sequence handling, timeout handling, bounded queues | Analysis, dashboard UI or direct safety bypass |
| Simulation adapter | Deterministic mock state, fault scenarios and synthetic signals | Physical output access or physical-valid statuses |
| STM32 firmware | Deterministic state machine, embedded command validation, timer/ADC/DMA, frozen raw capture, device-side feedback checks | Depending on browser/Linux scheduling for acquisition; claiming independent safety certification |
| Independent hardware | E-stop, guard, thermal/overcurrent/source/selector permit path as designed and verified | Browser, cloud, or Pi being required to interrupt a hazardous output |
| Analyzer | Decode frozen raw artifact, apply calibration and versioned calculations, emit quality codes | Editing raw data, removing faults, guessing missing samples, converting invalid data into a pass |
| SQLite/raw store | Traceability, history and artifact indexing | Holding 40 kS/s samples as individual database rows or treating report PDFs as the only evidence |

### 5.2 Recommended stack

**Pi/backend**

- Raspberry Pi OS Lite using an OS/architecture combination tested on the actual Pi 3B+; don't require 64-bit unless dependencies and memory tests pass.
- Python 3, FastAPI, Pydantic and one pinned dependency lock file.
- One Uvicorn worker/process for the initial single-node deployment. No development reload on the bench.
- `pyserial`, behind the exclusive device actor.
- Standard `sqlite3` with explicit migrations and a single repository boundary.
- NumPy only if the selected ARM wheel/build is verified on the actual Pi. Keep a reference analyzer/test-vector implementation for equation verification.
- `systemd` service under an unprivileged dedicated user; no application process as root.

**Frontend**

- React + TypeScript + Vite build.
- Same-origin static frontend assets served by FastAPI in production.
- REST for commands/resources, Server-Sent Events (SSE) for low-rate state/event updates.
- Lightweight waveform charting only after captures; use downsampled display traces while preserving original raw artifacts unchanged.
- Avoid heavy animations, 3D machine graphics and huge component libraries.

**STM32**

- C11 core logic and protocol, with STM32CubeF4 HAL/LL at the hardware boundary as appropriate.
- Timer-triggered ADC/DMA; never schedule 40 kS/s in Python, Linux or JavaScript.
- Build version, target clock, board revision, linker/toolchain versions and firmware hash recorded for every physical session.

---

## 6. Information architecture: final navigation

Use a fixed left navigation rail on desktop and a compact menu only on smaller screens. Do not make the live run screen hide behind multiple levels.

1. **Overview** — system state, readiness gates, recent runs, active alarms.
2. **New Run** — guided preflight and explicit step review.
3. **Run Monitor** — current phase, event timeline, latest values, abort request and result state.
4. **Profiles** — approved profile list, edit draft, compare revisions, validation.
5. **Captures & Analysis** — frozen raw data, waveform view, metrics and quality flags.
6. **Reports** — engineering reports, exports, provenance and reproducibility.
7. **Calibration** — calibration registry, references, expiry/validity and evidence; no unrestricted live write controls.
8. **Diagnostics** — MCU connection, firmware identity, transport counters, acquisition/data-quality faults, storage health.
9. **Audit & Events** — append-only event history, faults, command request/result pairs, operator and timestamps.
10. **System Settings** — deployment mode, station identity, versions and backup/export tools. Hardware control and critical config writes are not exposed here.

Global persistent areas:

- mode banner (`SIMULATION` or `HARDWARE`);
- connection freshness/heartbeat age;
- source state as *confirmed by feedback*, *not confirmed*, or *unknown*;
- safety/interlock feedback summary with individual inputs;
- calibration and hardware-configuration status;
- active fault banner and first-out fault;
- app/firmware/config version.

---

## 7. Screen-by-screen interface specification

### 7.1 Global shell

**Desktop target:** 1920×1080; design must remain usable at 1366×768.  
**Minimum intended desktop viewport:** 1280×720.  
**Touch:** controls should have generous spacing; minimum touch target about 44×44 CSS px where practical.  
**Mobile:** read-only reports/status only, not an operator control station.

**Top bar (persistent):**

- Left: project icon + `MCB Test Automation` + station ID.
- Center: prominent mode badge `SIMULATION` or `HARDWARE — PHASE A`.
- Right: API health, device connection and data freshness time, user/role, current time.
- A top-level alarm strip below it appears for unacknowledged faults; it must not be the only way a critical condition is presented.

**Left navigation:** selected section highlighted with a solid bar and label. Keep icons secondary to labels; icons alone are ambiguous.

**Visual style:** use a light neutral engineering canvas rather than a futuristic neon or all-black gaming UI. White/light cards, subtle grey dividers, dark legible text. Save red/amber/green/blue for meaningful states. The exact palette is a design recommendation, not a statement of any standard's mandated colours.

Suggested initial tokens:

```css
--canvas: #F3F5F7;
--surface: #FFFFFF;
--text: #17212B;
--muted: #52606D;
--border: #D9E0E6;
--primary: #245B83;
--info: #175CD3;
--warning: #B54708;
--danger: #B42318;
--success: #027A48;
--simulated: #6941C6;
```

Every status combines a label/icon and colour. Never encode meaning by colour alone. A green `READY` indicator means only that named readiness checks passed; it must not imply certification or an unconditional guarantee of safety.

### 7.2 Overview / Dashboard

**Goal:** answer within about five seconds: what mode is this, what state is the rig in, is a run possible, what fault blocks it, and what happened last?

Layout:

- **Row 1 — mode/system header:** `SIMULATION`/`HARDWARE`; device online/offline and heartbeat age; firmware identity; station time.
- **Row 2 — state tiles:** `Controller State`, `Source Feedback`, `Interlock Feedback`, `Calibration`, `Storage`. Each tile displays a value and a freshness/validity label.
- **Main left (8 columns) — process/rig mimic:** source → measurement/network → DUT test fixture in a simplified schematic. Show requested and feedback states separately; no decorative animation suggesting contactor movement.
- **Main right (4 columns) — readiness checklist:** firmware identity match, communication lease/heartbeat, profile validated, calibration valid, feedback known, no latched fault, storage available, safety inputs healthy. Failed/unavailable checks show the exact blocker and navigate to its details.
- **Bottom left — recent runs:** ID, timestamp, mode, profile revision, result-quality class, report link.
- **Bottom right — active faults/events:** priority, first occurred, current/cleared state, operator action. Keep stale notifications from appearing current.

Do not show fictional precision live values in hardware mode. In simulation mode, each simulated measurement area and chart gets a persistent `SIMULATED DATA` label.

### 7.3 New Run — guided preflight wizard

Do not put a single large “START” button directly on the dashboard. A run begins through a visible, validated workflow.

**Step 1 — Identify run**

- run label/reference (optional, bounded length);
- operator identity from active local session;
- DUT metadata as applicable (manufacturer/model/ratings/serial number can be blank if unavailable);
- selected mode displayed prominently;
- do not name the Phase-A experiment as an IEC compliance test.

**Step 2 — Choose approved profile**

- profile name and immutable revision;
- source/config revision;
- R/L selections and the *calibrated* values where available;
- nominal values explicitly labelled nominal/unverified;
- expected operating domain and diagnostic-only limitations;
- profile CRC/config hash.

**Step 3 — Preflight evidence**

Checklist each item with `PASS`, `FAIL` or `UNKNOWN`, a value/source and last update time. Unknown is blocking, not green. For physical operation, show individual hardware feedback values and actual controller-reported state. A browser checklist cannot replace the real hardware safety chain.

**Step 4 — Review summary**

Show mode, profile revision, config revision, calibration ID, target operation and limitations. Require explicit operator confirmation. Use a separate ARM request and TEST request only if those match the approved embedded state machine and the physical risk assessment. Do not automatically fire after ARM.

**Step 5 — Request action**

- send one command with a command ID;
- display `REQUEST SENT` until a real acknowledgement/state response arrives;
- show `REJECTED` + reason on NACK;
- on timeout, show `STATE UNKNOWN — reconciling with controller`; do not blind-retry START/ARM;
- do not claim the action succeeded merely because the web request returned HTTP 200.

### 7.4 Run Monitor

This is the primary run-time screen. It should remain visible throughout a run, with minimal navigation or visual movement.

**Top status line:** active run ID, mode, profile revision, controller state, elapsed time and communication freshness.

**Left panel — state timeline:**

`BOOT_SAFE → SELF_TEST → DISARMED_SAFE → RL_CONFIG_READY → ARMING → SOURCE_READY → ARMED_PRETRIGGER → TEST_ACTIVE → POSTTRIGGER_CAPTURE → SHUTDOWN → SOURCE_OFF_VERIFY → result/fault`

Use only the state actually reported/reconciled from the controller. Do not smooth over intermediate states or display a future state as current.

**Centre — measured values:**

- voltage/current RMS and peak only when derived from a valid, frozen capture or when explicitly marked as provisional;
- calculated R/X/PF/L only with quality/status labels;
- sample rate, captured frame count, calibration ID, ADC clipping/gap flags;
- show `—` or `UNKNOWN` if data is not available—never invent zero.

**Right panel — events and intervention:**

- chronological event list (first-out fault prominent);
- `Request Abort` is a software request, not an Emergency Stop;
- physical E-stop remains labelled as a physical control and must never be mimicked by the screen;
- once a fault is latched, the UI displays why it latched and what physical recovery procedure is required; it does not clear the hardware latch.

**Waveforms:**

The planned 40 kS/s acquisition remains in STM32 ADC/DMA. The browser is not a sample-clock display. Use low-rate status/event updates during a run, then fetch the frozen raw capture and render the V/I traces after the event. Preserve the full raw binary data as the evidence; the plotted view is only a visualization.

### 7.5 Profiles

Build a safe, versioned profile editor—not a bank of raw relay toggles.

- profiles have `Draft`, `Validated`, `Approved`, `Retired` state;
- profile revisions are immutable once used by a run;
- edit creates a new revision rather than mutating the old one;
- mode, source/fixture version, R-bank/L-bank selection, frequency, allowed range, expected values and profile limitations are explicit;
- physical values come from a versioned hardware config/calibration; catalog/nominal values never silently become measured values;
- uncharacterized states are `DIAGNOSTIC_ONLY` or `UNREACHABLE`, not silently accepted as precision results;
- hardware-mode profiles require all required configuration hashes and validation gates;
- no user can select a state that the firmware reports as source-on/selector feedback-unknown or outside the characterised operating domain.

### 7.6 Captures & Analysis

Show a table with: capture ID, acquisition mode, run/profile revision, time, data length/frame count, raw hash, calibration ID, hardware config revision, firmware build ID, analysis version and quality state.

Capture detail sections:

1. **Summary:** acquisition mode and result class.
2. **Waveform:** original raw V/I traces, trigger window, markers, explicit units and time axis. Display downsampled preview if needed; original bytes remain unchanged.
3. **Metrics:** Vrms, Irms, peak current, I²t, fundamental phasors, phase, R/X/PF/L where calculation prerequisites are met.
4. **Quality flags:** CRC, frame count, DMA gap, sample continuity, ADC saturation, signal-to-noise, calibration validity, timing validity and supported state domain.
5. **Provenance:** raw hash, profile/config/calibration/firmware/analysis versions, command/event history.
6. **Export:** raw artifact, JSON manifest, CSV derived view and engineering PDF report.

### 7.7 Result status taxonomy

Use explicit evidence classes. Avoid generic, ambiguous `PASS`/`FAIL` for an MCB compliance result.

- `SIMULATED` — all data produced by simulator; never physical-valid.
- `PHYSICAL_DATA_CAPTURED` — real device capture exists, quality gate analysis not yet complete.
- `METROLOGY_VALID_FOR_PHASE_A` — capture passed specified Phase-A data-quality and calibration gates; not an IEC MCB compliance verdict.
- `DIAGNOSTIC_ONLY` — data may be informative but the selected state is outside the precision acceptance domain.
- `INVALID` — capture missing or violates a data-quality gate; cannot be promoted to valid.
- `INCOMPLETE` — acquisition/application stopped before evidence finalization.
- `FAULT_LATCHED` — controller or hardware fault state requires defined recovery.
- `REVIEW_REQUIRED` — captured data needs engineering review for a defined reason.

The app must not emit `IEC PASS`, `IEC FAIL`, `Icn PASS`, `Ics PASS`, `CERTIFIED` or equivalent for this Phase-A rig.

### 7.8 Reports

The report is an **engineering test record**, not a certificate of IEC compliance.

First page:

- project / station / run / timestamp;
- large source-mode banner (`SIMULATION` or `PHASE-A LOW-ENERGY HARDWARE`);
- profile/config/calibration/firmware/analysis revision;
- overall evidence class and reason;
- statement of limitations.

Main sections:

- test intent and approved profile;
- instrumentation/calibration provenance and reference-instrument details;
- raw capture metadata and artifact hash;
- waveform plot with clear units and sampling information;
- metrics, derived formulas/algorithm version and uncertainty/limitations;
- quality checks and failed/unknown gates;
- chronological events/faults and operator actions;
- raw/manifest export references;
- report-generation version and generated timestamp.

**Integrity rule:** SHA-256 helps detect changes when checked against a trusted recorded digest. A hash alone is not “tamper-proof”; if both the file and stored hash can be changed, the attacker can replace both. For Phase-A, use raw immutability by application convention, append-only audit records, manifests, trusted exports/backups and verification at import. A future signing key or protected audit store requires a separately designed key-management model.

### 7.9 Calibration

- list calibration records with ID, hardware configuration revision, instrument make/model/serial, calibration date, operator, method, reference evidence and validity state;
- record amplitude/phase/calibration constants as an immutable revision;
- calibration provisioning is an engineering/commissioning procedure, not a general operator feature;
- no cloud or ordinary HMI operation can write calibration constants while a run is available;
- physical runs lacking valid calibration, reference evidence or hardware configuration are not `METROLOGY_VALID_FOR_PHASE_A`;
- simulator calibration is explicitly labelled simulated and rejected from physical results.

### 7.10 Diagnostics

Display these measured/reported fields, not invented health scores:

- backend service up/down and uptime;
- serial port identity and open/closed status;
- protocol version, controller identity, firmware hash and heartbeat age;
- RX/TX frames, CRC rejects, malformed frames, sequence errors, NACKs, timeouts and reconnects;
- acquisition state, sample/frame count, buffer overrun/underrun status, DMA-gap flag, ADC-saturation flag and ring-buffer status;
- relay selector command vs feedback state separately;
- safety input states as measured/reported from the documented circuit, with signal age and unknown state;
- storage free space, database/WAL size, pending artifacts and last backup/export;
- app/config/firmware versions;
- test of a new software build only in simulation until physical commissioning has separately authorized the build.

Never render a `100% safe` meter or an “immune to crashes” indicator. Provide exact evidence and unknowns instead.

### 7.11 Audit & Events

Each event record should include:

- immutable event ID and UTC timestamp plus local display time;
- operator/service identity;
- event type and severity;
- run/session/command ID if applicable;
- previous state → new state;
- request payload summary and controller ACK/NACK;
- reason code and details;
- source/mode context;
- associated artifact reference and version hashes.

Acknowledging an alarm means the operator saw it; it must not clear the fault. Hardware fault clear/recovery is outside the normal browser command surface.

---

## 8. Interaction and visual rules

1. **No ambiguous colours:** pair status colour with label, icon and text explanation.
2. **No green-by-default:** neutral is the normal background. Green is used only for explicitly named successful checks.
3. **No false motion:** never animate an output/contactor to “closed” before feedback confirms it.
4. **No optimistic state updates:** request pending → confirmed or rejected; timeout → unknown/reconcile.
5. **No auto-rearm, auto-repeat or hidden retries** for ARM/TEST.
6. **No command queues on disconnect:** cancel stale UI actions; reconnect must reconcile device state, not replay commands.
7. **No live 40 kS/s web stream:** low-rate state/event stream; transfer full raw capture only when frozen.
8. **No mystery zeros:** unknown/unavailable values use `—`, `UNKNOWN` or `NOT MEASURED`.
9. **No accidental destructive actions:** profile retire, data deletion, calibration changes and software update require separate confirmation and role checks; evidence deletion should be disabled or use controlled archival/retention.
10. **Keep critical information pinned:** mode, interlocks/faults and freshness are not hidden by scrolling.
11. **Every alarm is actionable:** title + current state + first occurrence + exact reason + permitted next step.
12. **Separate draft from approved:** a profile being edited cannot be the live test profile until validated and approved.
13. **Clear units and precision:** display resolution is not measurement accuracy; show units, range, calibration state and quality flags.
14. **Screen reader/accessibility:** do not rely on colour alone; sensible tab order; visible keyboard focus; clear labels; adequate contrast.
15. **No AI in control decisions:** AI can help summarize engineering logs in a future read-only workflow, but must not choose a hazardous profile, clear a fault or authorise a test.

---

## 9. Command and event architecture

### UI → API

Use typed request/response schemas. Each control request includes a unique command ID and expected current state/revision. The API validates input and role, writes an audit event, submits the request to the run coordinator, and returns a request receipt—not assumed physical success.

### API → STM32

The exclusive device actor owns the serial handle. All commands pass through it. Frame fields follow the blueprint: magic, protocol version, message type, session ID, sequence number, payload length, payload, CRC32C, COBS framing and zero delimiter. CRC32C detects transport/data corruption; it is not authentication.

Key handling rules:

- session mismatch → reject;
- duplicate/out-of-order sequence → reject;
- no ACK before timeout → reconcile via STATUS and command ID/state; do not blind-retry ARM/TEST;
- serial reconnect → new session and re-identification; no queued command replay;
- malformed/CRC-invalid frame → drop and count event;
- bounded queue overflow → explicit fault/health state, never silently discard control commands;
- raw data chunk read only after capture is frozen;
- calibration write and hardware fault reset remain outside normal HMI commands.

### UI real-time updates

Use REST for stable reads/writes and SSE for lower-rate state/event updates. Target a status/event display rate around 2–5 updates/s at most, adjustable after profiling. `40 kS/s` acquisition is a firmware/DMA concern; it is not the UI refresh rate.

### Suggested API surface

```text
GET  /api/v1/system/status
GET  /api/v1/system/health
GET  /api/v1/events/stream          # SSE
GET  /api/v1/profiles
GET  /api/v1/profiles/{id}/revisions
POST /api/v1/profiles/validate
POST /api/v1/profiles/{id}/approve
POST /api/v1/runs/preflight
POST /api/v1/runs                     # create run record only
POST /api/v1/runs/{id}/arm-request
POST /api/v1/runs/{id}/test-request
POST /api/v1/runs/{id}/abort-request
GET  /api/v1/runs/{id}
GET  /api/v1/captures
GET  /api/v1/captures/{id}/metadata
GET  /api/v1/captures/{id}/waveform-preview
GET  /api/v1/captures/{id}/raw
POST /api/v1/captures/{id}/analyze
GET  /api/v1/reports/{id}
GET  /api/v1/diagnostics/transport
GET  /api/v1/diagnostics/acquisition
GET  /api/v1/audit
```

These are proposal routes, not existing deployed endpoints. The UI must not expose hidden `force`, `override-interlock`, `clear-hardware-fault` or cloud-control endpoints.

---

## 10. Data and persistence design

### 10.1 Separate raw files from relational metadata

Store 40 kS/s binary samples in files, not as 40,000 SQLite rows per second. SQLite stores indexes, event history, profile revisions, calibration records, result JSON, artifact references and hashes.

Suggested logical tables:

- `runs`
- `profiles`, `profile_revisions`
- `hardware_configs`
- `calibrations`, `calibration_revisions`
- `captures`
- `analysis_results`
- `artifacts`
- `events`
- `audit_entries`
- `software_builds`
- `users`, `role_assignments`
- `backup_records`

A capture is not marked complete until the frozen raw file is written, flushed, length-checked, checksum-verified and atomically moved into its final storage path. A DB row remains `INCOMPLETE` if the process crashes midway. On startup, an integrity reconciler finds incomplete metadata/files; it does not quietly delete evidence or mark it valid.

### 10.2 Provenance required for any physical metrology-valid result

- hardware revision/configuration hash;
- firmware version/hash and board identity;
- profile revision and CRC32C;
- calibration ID/revision and reference instrument evidence;
- raw artifact hash and size/frame count;
- sample rate and timing/continuity checks;
- analysis algorithm/version/hash;
- capture mode and test-station identity;
- any known fault, warning, missing data or manual annotation.

Missing or inconsistent provenance means `INVALID` or `REVIEW_REQUIRED`, not “best effort PASS”.

### 10.3 Database durability and SD-card risk

Use a SQLite transaction model with migrations. WAL may help readers coexist with the writer, but WAL alone does not guarantee power-loss durability. Choose and test synchronous/durability settings; `FULL` is the conservative starting point for the evidence database. No setting substitutes for robust power, filesystem and storage behavior. Test sudden power loss on the actual Pi and storage media. Do not disable sync solely to improve a benchmark.

Raw capture file write flow:

1. create temporary file on the same filesystem;
2. write raw bytes and manifest;
3. flush and fsync file;
4. validate byte count, sample/frame count and SHA-256;
5. atomically rename to finalized artifact path;
6. commit capture metadata/status in SQLite;
7. generate derived metrics/report from frozen artifacts, never by editing them in place.

The exact fsync/rename guarantees must be verified on the selected filesystem and storage device.

---

## 11. State and failure policy

The existing blueprint state names should be preserved as the authoritative embedded state machine, including:

`BOOT_SAFE`, `SELF_TEST`, `DISARMED_SAFE`, `RL_CONFIG_READY`, `ARMING`, `SOURCE_READY`, `ARMED_PRETRIGGER`, `TEST_ACTIVE`, `POSTTRIGGER_CAPTURE`, `SHUTDOWN`, `SOURCE_OFF_VERIFY`, a terminal result state, and `FAULT_LATCHED`.

The UI may group states for display, but the raw state and transitions must be saved. The backend must not manufacture state transitions to make the interface appear smooth.

### Fail-closed policy

- stale or missing device heartbeat/lease → no new run request; state displayed unknown until reconciled;
- unknown source feedback → source state `UNKNOWN`, not `OFF`;
- unknown relay feedback → configuration not accepted;
- calibration absent/expired/incompatible → no physically valid result;
- DMA gap, sample discontinuity, missing samples, ADC saturation, invalid CRC or malformed frame → capture invalid or explicitly diagnostic according to pre-defined rules;
- software restart during an active run → attempt status reconciliation; never automatically restart/arm;
- power loss during raw save → incomplete artifact quarantine/reconciliation;
- API timeout after `TEST` request → `OUTCOME UNKNOWN`, query controller, do not retry the action blindly;
- fault acknowledgement → audit acknowledgement only; hardware fault remains latched until defined physical recovery;
- app crash → hardware must de-energize/withhold permit according to the independent design; the Pi cannot be the sole interruption path.

### Important naming rule

Use “source state confirmed OFF by feedback” rather than “source OFF” when talking about feedback status. If the feedback is missing, stale, inconsistent or not independently wired, display `NOT CONFIRMED`/`UNKNOWN`.

---

## 12. Security posture

This is an OT-like local instrument system. The initial attack surface should be intentionally small.

- No internet-facing bind, router port-forwarding or public cloud control.
- Prefer dedicated, isolated local Ethernet for the commissioning/operator station. If wireless access is used, use a separate controlled network; do not expose the device to a normal untrusted LAN by default.
- Single-origin frontend/API; strict allowed hosts; CSRF protection for state-changing requests; validate all input server-side; secure local authentication and password storage; session timeout and logout; least-privilege role policy.
- Disable default credentials; keep software versions pinned and record build hashes.
- Run under an unprivileged service account; read-only application/code paths; runtime data directory separated from code.
- No shell commands built from user input, no browser-provided file paths, no unauthenticated admin endpoints.
- No ARM/TEST/fault-clear over WAN or cloud. Mobile interface read-only by policy.
- CRC32C is error detection, not authentication. A hostile actor on the link requires stronger physical/network protections and, if needed, an authenticated protocol designed separately.
- Audit logs and raw files should be access-controlled and exported/backed up. Hashes are useful only when the expected digest is protected or independently retained.
- Use [OWASP ASVS 5.0](https://owasp.org/www-project-application-security-verification-standard/) as a web-security checklist and [NIST SP 800-82](https://csrc.nist.gov/pubs/sp/800/82/r3/final) as OT-security context, selecting controls appropriate to the lab threat model.

---

## 13. Performance design for Raspberry Pi 3B+

The Pi 3B+ has 1 GB RAM and microSD storage; design for predictable latency rather than maximum concurrent users.

- one application worker;
- one serial actor;
- bounded queues;
- no high-rate waveform SSE;
- no per-sample database writes;
- render only the waveform preview needed for the current view;
- downsample for screen preview but retain original raw samples;
- run analysis after capture or in one controlled background task, not inside UI request/serial receive paths;
- use pagination and bounded event-history queries;
- cap upload/export sizes and free-storage thresholds;
- no heavy background indexing or video/AI processing on this Pi;
- time-consuming exports are explicit background jobs with visible state.

Initial engineering targets (verify with tests; these are project targets, not sourced guarantees):

| Target | Initial goal |
|---|---|
| Local navigation/interaction response | UI feedback under 100 ms for local-only interactions, where practical |
| Typical API read on idle Pi | p95 under 250 ms in the selected build |
| Status event display | 2–5 updates/s, only after actual profiling |
| Serial ownership | exactly one process/actor per physical port |
| Capture transfer | post-capture only; timeout and chunk verification enabled |
| Acquisition loop | no dependency on Pi/browser timing |
| 8-hour soak test | no unhandled exceptions, queue leak, unexpected process restart, or unaccounted capture/event loss |

Do not advertise a timing target as achieved until it has been measured on the actual Pi with the actual storage card and full UI.

---

## 14. Role/capability model

Use simple named roles with explicit capabilities; do not scatter role-specific conditions through components.

| Capability | Operator | Engineer | Administrator |
|---|---:|---:|---:|
| View state, events and reports | Yes | Yes | Yes |
| Run approved Phase-A profile | Only after all preflight gates | Yes, if authorized | Yes, if authorized |
| Create/edit draft profile | No | Yes | Yes |
| Approve profile revision | No | Separate explicit approval | Separate explicit approval |
| Modify calibration provenance | No | Commissioning workflow only | Commissioning workflow only |
| Change deployment/network settings | No | No | Only with source de-energized and no active run |
| Clear hardware fault latch | No | No through web UI | No through web UI |
| Bypass hardware interlock | Never | Never | Never |
| Delete/overwrite raw evidence | Never in normal workflow | Never in normal workflow | Never in normal workflow |

For this student prototype, one operator may fill multiple roles during development, but the application should still enforce the capability boundary in code. A role check on the frontend alone is insufficient.

---

## 15. Testing and release gates

### Gate A — web/simulator development

- simulator is the default and physically incapable of driving outputs;
- every mock measurement/report is visibly `SIMULATED`;
- UI can finish a full virtual run;
- profile versioning, raw-file mock, event history and report export work;
- simulated faults include disconnect, stale status, invalid profile, CRC error, missing sample, saturation, storage nearly full and report interruption;
- a simulated test result can never be stored as a physical-valid result.

### Gate B — host/protocol tests

- COBS/CRC32C test vectors shared by C and Python;
- malformed/short/long frames rejected;
- session and sequence checks verified;
- duplicate ARM/TEST request reconciliation tested;
- state transitions tested against legal/illegal transition tables;
- API authz, CSRF, schema validation, rate limits and command audit tested;
- concurrent API calls cannot create concurrent serial writers or two active runs.

### Gate C — STM32 digital-only commissioning

- firmware boots into safe/disarmed state;
- actual target build hash and board/clock configuration recorded;
- UART framing and STATUS response verified on hardware;
- timer/ADC/DMA acquisition timing, continuity and overrun behavior measured;
- watchdog and communication lease failures tested;
- unknown input/feedback inhibits transition;
- physical source remains disconnected/de-energized during digital-only validation.

### Gate D — calibrated signal-only test

- known, low-energy injected signals compared to an independent reference instrument;
- amplitude/phase/error targets and uncertainty method agreed in advance;
- no result valid without calibration traceability;
- raw binary decodes identically across clean re-runs;
- measured reference and actual fixture/sense-point map recorded.

### Gate E — bounded Phase-A physical experiment

Only after qualified review of the fixture, interlock circuit, wiring, ratings and commissioning procedure. Do not jump from simulator success to energized operation. Verify the bounded source and all hardware protections under an approved procedure. The web app does not authorize an experiment that the physical review has not authorized.

### Gate F — fault injection and evidence reproducibility

Run an approved test matrix for E-stop, guard, thermal and overcurrent fault, source-feedback inconsistency, relay-feedback mismatch, serial unplug, Pi process termination, watchdog reset, SD nearly full, malformed frame, duplicate/out-of-order command and power interruption. Verify:

- output permit is removed by the independent hardware path where the design requires it;
- fault stays latched/no automatic re-arm;
- UI displays unknown when feedback is unknown;
- events are recorded where power remains;
- recovered artifacts are `INCOMPLETE` if completeness cannot be proved;
- same raw + same calibration + same analysis version yields reproducible metrics within an explicit tolerance.

The exact physical fault-injection plan must be reviewed for risk before execution. Do not intentionally inject a hazardous condition into an energized power path without a verified safe test procedure.

### Existing project evidence gates

The prior R&D blueprint marks G1–G6 open: (G1) F446 runs physically, (G2) real R/X/L/PF characterization, (G3) repeatability, (G4) reference calibration, (G5) physical safety fault injection, (G6) raw-to-report reproducibility. Software completion cannot silently close these physical evidence gates.

---

## 16. Known project blockers to resolve before hardware mode

These must become explicit controlled configuration, not guessed code constants:

1. **Inductor nominal-value mismatch:** the wider project documents describe different nominal inductance per choke in different sections. Software must load a versioned hardware config and measured calibration, not a hard-coded catalogue value.
2. **Topology mismatch:** one description presents an R/L series path and another drawing appears to branch R and L in parallel. Approve one authoritative schematic and align the analyzer equations with the actual sense nodes.
3. **Sense-point definitions:** impedance calculations require voltage/current boundaries to be well-defined. “DUT voltage” alone may not equal the voltage across the entire test-loop network. Store `sense_point_definition_id` for every capture.
4. **BOM reconciliation:** existing BOM displayed rows do not sum to the stated total and a row is missing. This does not directly prevent simulator UI work, but hardware configuration/release records must use a reconciled BOM revision.
5. **Pin/clock/board revision:** verify the actual NUCLEO-F446RE board revision, clock source/bridges, ADC/DMA routing, input polarity and pin map against official ST documentation before flashing the physical acquisition configuration.
6. **Safety circuit proof:** K0/K1/K2/K3/K4 roles, independent hardware latch/reset behavior, source-off feedback and selector lockout need physical schematic review and fault-injection evidence. The UI must not claim these work merely because the mock states do.
7. **Calibration values:** calibrations are measured records. They must not be filled from the simulation’s nominal model and later relabelled “real”.

---

## 17. Repository structure

```text
mcb-sih2026/
  README.md
  ARCHITECTURE.md
  SAFETY_BOUNDARY.md
  SECURITY.md
  frontend/
    src/app/                 # router, shell, mode banner, error boundaries
    src/features/overview/
    src/features/new-run/
    src/features/run-monitor/
    src/features/profiles/
    src/features/captures/
    src/features/reports/
    src/features/calibration/
    src/features/diagnostics/
    src/features/audit/
    src/api/                  # typed API client
    src/components/           # labels, status, alarm, tables, charts
  backend/
    mcb_app/api/v1/
    mcb_app/domain/           # states, profiles, run rules, quality flags
    mcb_app/services/         # coordinator, profile, capture, report, auth
    mcb_app/device/           # one actor, DevicePort, simulator, serial adapter
    mcb_app/analysis/         # decode, calibration, metrics, quality gates
    mcb_app/persistence/      # migrations, repositories, audit
    mcb_app/artifacts/        # atomic writes, manifests, exports
  firmware/
    include/
    src/                      # protocol, core state machine, acquisition, feedback
    target/                   # linker/HAL/clock config and build manifest
    tests/
  shared/
    protocol/
    schemas/
    test_vectors/
  sim/
    synthetic_waveforms/
    fault_scenarios/
    golden_captures/
  tests/
    unit/
    integration/
    api_security/
    golden_analysis/
    fault_injection/
    hardware_in_loop/
  deploy/
    systemd/
    network/
    backup_restore.md
  data/                       # runtime-only; never committed to Git
    db/
    raw/
    reports/
    manifests/
```

Keep runtime captures, credentials and generated reports out of source control. Provide a synthetic demo dataset and mock configuration so that a judge can see the UI without access to physical hardware.

---

## 18. Recommended build order

1. **Freeze domain contracts first:** result states, profile schema, hardware-config schema, event shape, protocol schema and `DevicePort` interface.
2. **Build simulator and tests:** deterministic scenarios and golden captures; ensure `SIMULATED` cannot become physical-valid.
3. **Build UI shell + overview:** persistent mode/status/fault strips and navigation.
4. **Build the New Run + Run Monitor flow:** preflight, pending/ACK/NACK/UNKNOWN handling and explicit state timeline.
5. **Build profiles + capture viewer + reports:** all revisioned and provenance-bound.
6. **Build storage and audit hardening:** atomic files, hashes, incomplete-run reconciliation, backup/export and power-loss tests.
7. **Implement/verify C/Python protocol:** test vectors, CRC/COBS, sessions, sequence/replay behavior and fault cases.
8. **Build actual F446 target:** record board/clock/toolchain/fingerprint and verify digital-only on the real board.
9. **Calibrate measurement path:** independent reference, known signals, uncertainty and repeatability.
10. **Commission bounded hardware only after reviewed safety gates:** keep every open gate visibly open in the dashboard and report.

Do not start by polishing animations or building AI analytics. The best use of development time is state correctness, error handling, provenance and repeatable evidence.

---

## 19. Final acceptance checklist

### UX

- [ ] Mode always visible and visually unmistakable.
- [ ] Source feedback distinguishes `CONFIRMED OFF`, `NOT CONFIRMED` and `UNKNOWN`.
- [ ] Device freshness and last update time visible.
- [ ] Failed/unknown preflight gates explain why they block a run.
- [ ] Every critical alert has cause, priority, time and next permitted action.
- [ ] `Request Abort` is not styled/named as a physical E-stop.
- [ ] Simulation data cannot be mistaken for measured data.
- [ ] Captures retain full raw data; charts are views only.
- [ ] Report says “Phase-A engineering record” and does not imply IEC compliance.

### Architecture

- [ ] UI contains no direct UART/GPIO logic.
- [ ] Exactly one serial actor/process owns the device.
- [ ] Firmware sampling does not depend on Pi/browser scheduling.
- [ ] Reconnect never replays queued ARM/TEST commands.
- [ ] Timeout after command becomes unknown/reconciled—not assumed success.
- [ ] All event transitions and command outcomes are auditable.

### Data quality

- [ ] Raw artifact is frozen, length-checked and hashed before valid analysis.
- [ ] Physical result has profile, hardware config, calibration, firmware and analysis revisions.
- [ ] Missing frames/invalid CRC/overrun/saturation force invalid or explicit diagnostic status.
- [ ] Raw-to-report reproducibility test passes.
- [ ] Backup/restore and abrupt-power-loss recovery are tested.

### Safety and security

- [ ] Physical protections work independently of application software as designed.
- [ ] Faults latch; no automatic re-arm.
- [ ] Hardware fault reset is not exposed through ordinary web controls.
- [ ] App runs as non-root with a restricted local network exposure.
- [ ] Remote/cloud ARM/TEST/fault-clear paths do not exist.
- [ ] Physical fault-injection and commissioning gates are documented and approved.

---

## 20. Final recommendation

**Use a local browser-based industrial HMI hosted on the Pi, with a modular FastAPI application, a single exclusive serial actor, the STM32 as deterministic acquisition/controller, a separate offline analyzer, and an evidence-first data store.** It is the best fit for your current budget, hardware, local/offline demo and incremental development constraints.

The differentiator should not be flashy UI or AI. It should be:

- a clear and honest operating state;
- no misleading safety or metrology claims;
- visible reasons for every blocked action;
- deterministic device communication;
- raw evidence that is preserved and reproducible;
- profiles, calibrations, firmware and reports tied to exact revisions;
- a complete simulator that lets judges explore the workflow before every part arrives;
- hard separation between browser/software requests and independent hardware safety.

“Industrial-grade” is a release outcome earned through review, tests, fault injection, reproducible data and validated hardware—not a label achieved by selecting React or FastAPI. This document is a high-maturity design specification; it is not evidence that the physical rig has passed its open commissioning gates.

---

## References

1. International Society of Automation, ISA-101 HMI guidance: https://www.isa.org/standards-and-publications/isa-standards/isa-101-standards
2. International Society of Automation, ISA-18 alarm management: https://www.isa.org/standards-and-publications/isa-standards/isa-18-series-of-standards
3. ISO 13850:2015, Emergency-stop function principles: https://www.iso.org/standard/59970.html
4. IEC 60898-1 consolidated publication page: https://webstore.iec.ch/en/publication/66269
5. NI FlexLogger: https://www.ni.com/en/shop/data-acquisition-and-control/flexlogger.html
6. NI TestStand UI development best practices: https://www.ni.com/en/support/documentation/supplemental/08/teststand-user-interface-development-best-practices.html
7. Keysight PathWave BenchVue: https://www.keysight.com/in/en/products/software/pathwave-test-software/benchvue-software.html
8. Siemens SIMATIC WinCC Unified: https://www.siemens.com/en-us/products/simatic-hmi/wincc-unified-software/
9. PicoScope 7 User Guide: https://www.picotech.com/download/manuals/PicoScope_7_User_s_Guide_psw7.en.pdf
10. Raspberry Pi 3B+ specifications: https://magazine.raspberrypi.com/articles/raspberry-pi-3bplus-specs-benchmarks
11. STMicroelectronics STM32F446RE: https://www.st.com/en/microcontrollers-microprocessors/stm32f446re.html
12. NIST SP 800-82 Rev. 3: https://csrc.nist.gov/pubs/sp/800/82/r3/final
13. OWASP Application Security Verification Standard: https://owasp.org/www-project-application-security-verification-standard/
14. SQLite synchronous settings: https://www.sqlite.org/pragma.html