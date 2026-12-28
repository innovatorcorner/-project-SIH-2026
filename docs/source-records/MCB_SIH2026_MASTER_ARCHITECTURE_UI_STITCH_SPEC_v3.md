# MCB SIH 2026 — Research-Verified Software Architecture + Complete UI Specification + Google Stitch Prompt Pack

**Master release:** v3.0  
**Research review date:** 15 October 2026  
**Project:** Automated High-Current Short-Circuit Test System for IEC 60898-1:2015 MCB Compliance  
**Team:** Wried Wonders · **Team ID:** 161530 · **Problem Statement ID:** 26029  
**Target hardware:** Raspberry Pi 3B+, STM32 NUCLEO-F446RE, isolated 18 V / 5 A Phase-A source as defined in the project baseline  
**Document type:** Engineering design recommendation and UI-generation specification—not a safety certification or verified physical release.

---

## Read this first — project truth and intended use

This is the consolidated, single-file master document for the software architecture, UI behavior, design tokens, research register, verification checklist and five Google Stitch prompts. It combines the project architecture and prompt files, then adds an explicit cross-check register and source-status notes.

### The recommended product

Build a **local-first instrument HMI**: React + TypeScript in the browser; FastAPI and SQLite on the Raspberry Pi; a single serial `DeviceActor`; deterministic state/acquisition firmware on the STM32; and an independent physical safety-permit chain. Begin with a fully functional **simulation-only** application while parts are still in transit. Keep the simulator and physical driver behind the same typed interface, but never allow simulator results to be labelled physical.

### Important limits

- The Phase-A prototype is a bounded **low-energy automation and metrology workflow demonstrator**. It does not prove 10 kA prospective current, MCB breaking capacity, IEC Icn/Ics compliance, accredited-lab status, SIL/PL certification, or industrial arc-containment certification.
- The six physical evidence gates G1–G6 are **OPEN** until supported by dated physical evidence. Passing host tests or simulated workflows does not close a physical gate.
- The project baseline contains unresolved source-of-truth inconsistencies: R/L topology, choke nominal value, voltage-sense boundary, AFE divider BOM values and BOM arithmetic. The software must not silently pick a convenient answer. Use an approved schematic/configuration revision and measured calibration as the source of truth.
- “World’s best” cannot be objectively guaranteed. This specification aims for a strong, testable, project-appropriate design based on documented industrial HMI, OT-security, accessibility, embedded and data-integrity practices.
- The design has been cross-checked against cited official/vendor sources and against the supplied project baseline. This is not a third-party engineering audit, certification assessment, physical safety review, or guarantee of zero defects.

## How to use this document

1. Read Sections 1–23 for architecture, state model, storage, protocol, security and release gates.
2. Import the design tokens in Section 24 / the `DESIGN.md` excerpt into Google Stitch.
3. Run the five Stitch prompts in Section 25 **in order, in the same Stitch project/canvas**. Review the generated output after each pass before proceeding.
4. Use the cross-check matrix near the end before implementation and before any physical release.
5. Start in simulation mode. Do not connect real source/relay control until the approved schematic, GPIO map, hardware interlocks, firmware and physical gates are verified.

---

## Research conclusions and current-source checks (15 October 2026)

The external research and project-specific reasoning are separated below:

- **ISA-101:** its official scope includes menu hierarchies, navigation, graphics/color, dynamic elements, alarm conventions, security/signature attributes, historical databases and configuration interfaces. It does not prescribe the hex palette in this document. Source: [ISA101 committee](https://www.isa.org/standards-and-publications/isa-standards/isa-standards-committees/isa101) and [ISA-101 series](https://www.isa.org/standards-and-publications/isa-101-standards).
- **IEC 60898-1:** the official consolidated edition states scope for relevant AC circuit-breakers and rated short-circuit capacities up to 25,000 A under specified ratings/conditions. The low-energy prototype does not validate that performance. Source: [IEC 60898-1 consolidated edition](https://webstore.iec.ch/en/publication/66269).
- **NIST OT security:** SP 800-82 Rev. 3 is the final published guide. NIST's Rev. 4 page lists a draft and a public-comment deadline of 30 November 2026, so the draft must not be described as the final edition. Source: [NIST SP 800-82 Rev. 3](https://csrc.nist.gov/pubs/sp/800/82/r3/final) and [OT Security publications](https://csrc.nist.gov/Projects/operational-technology-security/publications).
- **STM32F446:** ST's product documentation lists RM0390 Rev. 9 updated in February 2026 and DS10693 v11.0 in May 2026; the reference manual documents ADC modes, external triggering, dual/triple ADC and DMA-related behavior. This supports architectural feasibility, not proof that the project's exact clock, pin mapping or DMA mode is configured correctly. Source: [STM32F446 documentation](https://www.st.com/en/microcontrollers-microprocessors/stm32f446/documentation.html) and [RM0390 reference manual](https://www.st.com/resource/en/reference_manual/dm00135183-stm32f446xx-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf).
- **SQLite durability:** WAL and `synchronous` choices have different power-loss durability behavior. For critical evidence metadata, choose durability deliberately and validate on the actual storage medium; do not use `OFF` just to make writes faster. Source: [SQLite WAL](https://www.sqlite.org/wal.html) and [SQLite PRAGMA](https://www.sqlite.org/pragma.html).
- **Google Stitch:** Google's April 2026 post documents `DESIGN.md` as a reusable design-rules format; May 2026 updates describe iterative design workflows and export paths. Stitch remains a design/prototyping aid, not a functional safety or firmware verification tool. Sources: [DESIGN.md open-source announcement](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/) and [Stitch real-time design updates](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-updates/).
- **Accessibility:** WCAG 2.2 SC 1.4.3 specifies a minimum 4.5:1 contrast ratio for normal text and 3:1 for large text, subject to its stated exceptions. The palette is a proposal; check actual foreground/background pairs with a contrast tool. Source: [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
- **Application security:** OWASP ASVS is a verification framework for web application technical security controls. Use the current stable ASVS requirements relevant to authentication, access control, validation, session handling, logging and configuration. Source: [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/).
- **React:** use supported current React documentation and avoid deprecated Create React App guidance. Source: [React documentation](https://react.dev/learn/installation).

### Distinguish source-backed facts from recommendations

The official-source statements above are source-backed. The exact component hierarchy, palette, page dimensions, endpoint examples, freshness thresholds, timing targets and build sequence are **project-specific engineering recommendations**. They require design review, operator usability testing, code tests and physical verification before being treated as final acceptance criteria.

---

# MCB SIH 2026 — Research-Grounded Software Architecture v2.0

**Project:** Automated High-Current Short-Circuit Test Automation Platform for IEC 60898-1:2015 MCB Compliance  
**Team:** Wried Wonders · **Team ID:** 161530 · **Problem Statement:** 26029  
**Architecture baseline date:** 15 October 2026  
**Intended software mode:** offline-first local engineering HMI, simulation first  
**Status:** design proposal; not a certification or physical verification report

---

## 0. Executive decision

Build a **local-first web HMI with a deterministic embedded controller**, not a cloud product and not an AI-driven control system.

- **Frontend:** React + TypeScript, compiled static assets, same-origin with backend API. Use a light, high-performance industrial HMI theme and a kiosk-capable desktop layout.
- **Backend:** Python + FastAPI + Pydantic; explicit domain services and a single serialized device-transport owner.
- **Persistence:** SQLite for metadata, profiles, results, audits and indexes; immutable run-artifact directories for raw captures and reports.
- **Device transport:** separate `SimulatedDeviceTransport` and `UartDeviceTransport` behind the same typed interface. Do not silently fall back from hardware to simulation.
- **Embedded controller:** STM32 NUCLEO-F446RE owns deterministic state transitions, timer-triggered acquisition, ADC/DMA, raw capture buffering, protocol validation and embedded-side safety-state logic.
- **Independent hardware:** E-stop, guard, overcurrent latch, thermal permit, heartbeat and source-off / selector interlocks retain independent authority. Neither React nor FastAPI is a safety controller.
- **Analysis:** versioned, offline, deterministic pipeline that consumes a frozen capture plus a pinned calibration/configuration snapshot.
- **Reports:** engineering reports with provenance, quality gates and clear mode labels; no automatic IEC compliance verdict from the Phase-A prototype.

The goal is not to maximize the number of technologies. The goal is to minimize uncontrolled state, stale information, irreversible mistakes, hidden assumptions and unexplained measurement results.

### Why this is the best fit for this particular rig

A Raspberry Pi 3B+ has a 1 GB RAM budget and is an edge computer, not a server-cluster platform. A single local HMI, one API process and one serial actor are enough for this project. The STM32 is better suited to deterministic timing than the Pi/browser. Keeping raw 40 kS/s acquisition away from the browser prevents UI refreshes, chart rendering and network jitter from being confused with measurement timing.

**Do not add for the initial release:** Kubernetes, Redis, Kafka, a cloud database, cloud control, user-facing AI agent, microservices for every module, a message broker, or browser-side high-rate waveform ingestion. These add failure modes and maintenance burden without solving a current requirement.

---

## 1. Research findings and what they imply

### 1.1 Industrial HMI patterns

ISA-101 covers menu hierarchy, navigation conventions, graphics and color, dynamic elements, alarm conventions, security/signatures, historical data and database/server interfaces. It supports a consistent HMI philosophy and a hierarchy of overview → workflow/detail → diagnostic evidence. It does **not** say that any particular dark theme or color hex makes an interface compliant.

**Design implication:** use a neutral baseline, reserve strong color for meaningful states, preserve consistent control placement, show actionable alarms, and make status distinguishable by words/icons/shape as well as color.

### 1.2 Test and measurement software patterns

NI FlexLogger describes configurable visualization, logging settings, metadata capture and traceable test results. Current commercial HMIs such as Siemens WinCC present alarm rows with timestamps, filters and an information bar. The useful patterns are repeatable configuration, visible acquisition state, traceable metadata, separated trends/alarms, and data review after capture.

**Design implication:** a test is a reproducible transaction, not a button click. It has an immutable profile revision, a preflight snapshot, a device-reported sequence of states, a frozen raw artifact, analysis version, calibration revision and an evidence bundle.

### 1.3 Standard scope and honesty

IEC 60898-1 applies to relevant AC miniature circuit-breakers and covers rated short-circuit capacities up to 25,000 A within the standard's stated scope. IEC 61010-1 is a general safety standard for measurement, control and laboratory equipment. This software architecture does not establish conformity with either standard, and a low-energy 18 V Phase-A rig cannot validate 10 kA interrupting performance.

**Design implication:** product title may describe the target application, but every screen/report must identify the current prototype mode and prohibit accidental wording such as “IEC compliant,” “certified,” “10 kA tested,” “tamper-proof,” or “SIL/PL certified” unless separate evidence and qualified approvals exist.

### 1.4 Operational technology security

NIST SP 800-82 Rev. 3 is the current final OT-security guide identified during research; Rev. 4 appeared as a draft on 21 September 2026. Draft material should be monitored but not silently treated as final. OT security must account for safety, reliability, availability and physical effects—not just ordinary web application concerns.

**Design implication:** default offline, no internet dependency, no cloud-originating ARM/TEST, minimal exposed services, a narrow command allowlist, local authentication, server-side authorization and explicit hardware/firmware states.

### 1.5 Stitch design workflow

Google's 2026 Stitch updates describe an AI-native canvas, design-agent iteration, interactive prototypes, design-system continuity via `DESIGN.md`, and export paths toward developer tooling. This favors a staged workflow: create shared design tokens and a reusable shell first, then generate related screen families with the same design context and iterate against a checklist.

**Design implication:** use five prompts in the same Stitch project. Import or preserve `DESIGN.md`, keep screen names and state vocabulary fixed, and request interaction prototypes rather than five unrelated posters.

---

## 2. Truth boundary: current vs future capability

### Existing baseline

- Raspberry Pi 3B+.
- STM32 NUCLEO-F446RE.
- Isolated 18 V / 5 A transformer and 12 V / 24 V supplies noted in the project baseline.
- Phase-A bounded low-energy demonstrator design, target budget below ₹15,000.
- Current firmware architecture plans 40 kS/s timer-triggered ADC/DMA capture and a 64 KiB ring.
- Isolated UART framing, CRC32C, session/sequence handling and a 1500 ms control lease are part of the baseline.

### Must remain labelled OPEN until evidence exists

- G1: actual F446 firmware execution on the physical NUCLEO.
- G2: measured R/X/L/PF and actual fixture/source baseline.
- G3: repeatability data.
- G4: calibration comparison to reference instruments.
- G5: physical safety/fault-injection tests.
- G6: RAW → report reproducibility using actual capture files.

### Known design issues to reconcile before physical release

1. Detailed blueprint sections are inconsistent about series vs parallel R/L topology. Use one approved schematic as source of truth.
2. Voltage sense-point boundaries must be explicitly defined before using V/I for loop impedance or baseline subtraction.
3. Choke nominal value varies between sections. Store measured/versioned inductance in a calibration/configuration record; do not hard-code an ambiguous value.
4. AFE divider examples disagree on absolute resistor values despite similar nominal ratios. Reconcile to the final schematic/BOM.
5. BOM total and line-item arithmetic must be reconciled.
6. Physical cutoff behavior, K4 lockout and source-off confirmation are design intents, not verified safety performance until tested.

The software must display these as engineering/configuration blockers where relevant. Do not let a UI mockup imply that they are closed.

---

## 3. System context and boundaries

```text
                  OPERATOR / LOCAL ENGINEER
                            │
                            ▼
              React + TypeScript local web HMI
            (same-origin, kiosk-capable, read-only
             observer sessions; role-gated actions)
                            │ HTTPS/local origin
                            ▼
                  FastAPI application layer
       ┌────────────────────┼─────────────────────┐
       │                    │                     │
  Run coordinator     Readiness evaluator     Audit service
       │                    │                     │
       ├──────────── Profile/config service       │
       ├──────────── Artifact/result service      │
       ├──────────── Report/export service        │
       ├──────────── Diagnostics service          │
       │                                          │
       └────── single DeviceActor / bounded queue │
                         │                         │
                 typed device interface            │
                  /              \                 │
           simulator         isolated UART          │
                                  │                │
                                  ▼                │
                         STM32F446RE firmware       │
                  state machine / ADC / DMA         │
                  raw buffer / watchdog/status      │
                                  │                │
                     ┌────────────┴─────┐          │
                     ▼                  ▼          │
               isolated AFE       independent      │
                 V/I path         safety permits   │
                     │             E-stop / guard  │
                     │             thermal / OC    │
                     │             source feedback │
                     ▼                             ▼
              frozen raw capture             SQLite + artifact FS
                     │                             │
                     └──── versioned analyzer ─────┘
                                  │
                                  ▼
                         engineering report
```

### Authority hierarchy

1. **Level 0 — physical safety chain:** E-stop, guard, thermal NC, overcurrent latch, independent permit/contactor path and relevant interlocks.
2. **Level 1 — STM32 embedded logic:** state machine, protocol validation, acquisition validity, source-state feedback, timeout/fault behavior.
3. **Level 2 — Pi application:** profile selection, sequenced requests, analysis and records; never overrides Levels 0–1.
4. **Level 3 — browser:** displays evidence and submits typed requests; it has no electrical authority.
5. **Future cloud/export:** report export only; never ARM, TEST, fault-clear or E-stop replacement.

A browser crash or stale tab must never create authority. UI controls reflect the last fresh server/device state, but the MCU and independent hardware must enforce safety regardless of UI truthfulness.

---

## 4. Technology decisions

| Layer | Decision | Reason / caveat |
|---|---|---|
| Web UI | React + TypeScript + Vite build | Component reuse, typed props, fast local iteration, static bundle |
| UI styles | CSS variables/design tokens; CSS Grid/Flex | Predictable performance; avoid enormous component libraries |
| Icons | Lucide-class consistent line icons | Clear small-size affordances; always pair critical icons with labels |
| API | FastAPI + Pydantic models | Typed request/response schemas, generated API docs for engineering |
| Device protocol | Python `DeviceActor` + isolated UART driver | Single serial owner, bounded command queue and explicit ACK/NACK |
| Simulator | Same interface as physical driver, visibly separate mode | UI, API and analysis development while components are missing |
| Database | SQLite, local disk | Single-machine metadata and audit; no database server needed |
| Raw artifacts | Filesystem per run, atomic finalize + SHA-256 | Large binary blobs do not belong in metadata rows |
| Charts | Canvas-based lightweight plotting (e.g. uPlot or equivalent) | Captured waveforms are rendered after capture; avoid streaming all raw samples to React |
| Service management | `systemd` on the Pi | Restart policy, logs and orderly startup/shutdown |
| Testing | pytest, C host/core unit tests, browser tests, protocol fuzz/property tests | Catch errors before hardware and during regression |
| Deployment | Debian/Raspberry Pi OS environment, pinned Python packages, built static frontend | Small deployment surface; exact OS/toolchain to be pinned at implementation time |

Do not assume latest framework minor versions are automatically compatible with the Pi. Lock tested versions in dependency files, retain build output, and upgrade only after full regression and bench soak tests.

### Process model recommendation

Start with **one production API process and one serial owner**. Do not run multiple Uvicorn workers against the same UART. The serial actor has a single writer, a bounded TX queue, a bounded RX parser and an explicit session. CPU-heavy analysis runs only after a capture is frozen and must not block the device actor. It can start as a bounded background task; move it to a separate systemd worker only if profiling shows a real need.

On process restart, do not infer the controller's state from stale SQLite state. Reconnect, obtain a fresh device status, verify source-off/permit feedback and reconcile any interrupted run as `INTERRUPTED_NEEDS_REVIEW`.

---

## 5. Recommended repository layout

```text
mcb-platform/
  README.md
  DESIGN.md
  pyproject.toml
  requirements.lock
  .env.example                 # no secrets; safe defaults only
  frontend/
    package.json
    package-lock.json
    src/
      app/                     # router, shell, auth/session, mode banner
      components/              # buttons, status badge, gate row, modal
      features/
        overview/
        runs/
        profiles/
        captures/
        reports/
        calibration/
        diagnostics/
        audit/
        settings/
      api/                     # typed HTTP/SSE clients only
      charts/                  # static capture rendering/downsampling
      design-tokens.css
      test/
  mcb/
    api/                       # route handlers; no direct serial access
    domain/                    # types, states, invariants, errors
    services/
      run_coordinator.py
      readiness.py
      profile_service.py
      artifact_service.py
      report_service.py
      audit_service.py
      diagnostics_service.py
    device/
      actor.py
      interface.py
      simulator.py
      uart.py
      protocol.py
      framing.py
    analysis/
      pipeline.py
      calibration.py
      quality_gates.py
      phasor.py
      metrics.py
      report_snapshot.py
    persistence/
      db.py
      repositories.py
      migrations/
    security/
      auth.py
      authorization.py
      csrf.py
    schemas/
      api.py
      profile.py
      result.py
      events.py
  firmware/
    include/
    src/
    target/
    tests/
  sim/
    profiles/
    fixtures/
    capture_generator.py
  tests/
    unit/
    integration/
    protocol/
    api/
    ui/
    safety-model/
  deploy/
    systemd/
    scripts/
    backup/
  docs/
    architecture.md
    protocol.md
    state-machine.md
    threat-model.md
    calibration-workflow.md
    commissioning-gates.md
    release-checklist.md
  data/                        # runtime-owned; never commit real test data
```

Repository rule: separate hardware interface, domain policy, API, and display. A React component must not contain a serial protocol rule or measurement formula. A FastAPI route must not toggle raw GPIOs or relays. Formula code belongs in tested analysis modules with units and validity metadata.

---

## 6. Canonical state model

### Device states (reported by STM32; authoritative for physical state)

- `BOOT_SAFE`
- `SELF_TEST`
- `DISARMED_SAFE`
- `RL_CONFIG_READY`
- `ARMING`
- `SOURCE_READY`
- `ARMED_PRETRIGGER`
- `TEST_ACTIVE`
- `POSTTRIGGER_CAPTURE`
- `SHUTDOWN`
- `SOURCE_OFF_VERIFY`
- `RESULT_VALID`
- `FAULT_LATCHED`

Use the precise device labels returned by firmware; do not let the UI make up state transitions.

### Application run states (host record; not equivalent to device state)

- `DRAFT`
- `PREFLIGHT`
- `BLOCKED`
- `REQUESTED`
- `IN_PROGRESS`
- `CAPTURE_PENDING`
- `CAPTURE_STORED`
- `ANALYSIS_PENDING`
- `ANALYSIS_COMPLETE`
- `REVIEW_REQUIRED`
- `COMPLETE`
- `ABORTED`
- `INTERRUPTED_NEEDS_REVIEW`
- `FAILED`

The run state is a bookkeeping/lifecycle projection. It must not be used as proof the source is on or off.

### Readiness gates use four-valued logic

Every gate returns one of:

- `PASS` — required condition is confirmed from an adequate source and is fresh.
- `FAIL` — condition is false or a fault is active.
- `UNKNOWN` — not observed, invalid, uncalibrated or contradictory.
- `STALE` — once-known state has exceeded its freshness limit.

**Only fresh PASS gates satisfy readiness.** Unknown and stale are blockers, not warnings. The UI must show the reason and evidence source, e.g. `Source OFF feedback — UNKNOWN — last update 8.2 s ago`.

### Essential invariants

1. No auto-arm or auto-rearm after restart, timeout or fault.
2. No ARM/TEST if any required readiness gate is not fresh PASS.
3. No selector command while source-present is true, unknown or stale.
4. No physical TEST when current mode is `SIMULATION`.
5. No data result class can be promoted by a user clicking a button; it is calculated from mode, calibration, raw quality and gates.
6. Device `ACK` to a command means it was accepted/rejected at the protocol layer; a subsequent status transition is needed to prove the operation completed.
7. A timed-out ARM/TEST request is reconciled by querying status, never by blind retries.
8. No software endpoint can clear an independent hardware overcurrent/thermal/E-stop latch.

---

## 7. Data modes and result validity

Display the current mode in the header on every screen and include it in every report.

### Modes

- `SIMULATION` — synthetic device and synthetic captures only. It can never produce a physical result.
- `DIGITAL_BENCH` — physical controller connected with source disabled; protocol/state/DAQ electronics checks only.
- `SIGNAL_CALIBRATION` — isolated signal injection or approved signal-only test; does not imply source-loop or DUT compliance validity.
- `PHASE_A_BOUNDED` — explicitly authorized low-energy setup after the relevant physical commissioning gates are signed off.
- `FUTURE_QUALIFIED_LAB` — reserved/future mode; disabled in current software until a separate system-specific engineering release exists.

Mode changes that alter physical capability require a maintainer/supervisor role and a restart/reconnect or physical authorization where appropriate. Never expose a convenient dropdown that converts Simulation into Hardware mode.

### Result classes

- `SIMULATED`: generated from known synthetic inputs.
- `PHYSICAL_UNVALIDATED`: physical samples exist, but one or more calibration/quality/repeatability gates are open.
- `PHYSICAL_VALIDATED`: only if all configured project validity gates and provenance checks pass. This still does not mean IEC certified.
- `COMPLIANCE_DETERMINATION`: not available in the Phase-A build; do not implement as a possible badge.

### A result is not valid unless it has

- run ID, capture ID and immutable raw artifact;
- mode and hardware revision;
- firmware build ID/version and configuration hash;
- profile revision and profile canonical hash/CRC;
- calibration ID/revision, validity date/status, reference instrument details and actual uncertainty/residual record as applicable;
- sample rate/timing metadata and capture continuity checks;
- voltage/current channel scaling/gain/offset/phase calibration revision;
- saturation, missing frame, DMA overrun, clipping, low-SNR and protocol error flags;
- source/fixture measurement boundary and measured baseline version;
- analysis algorithm version, versioned parameters and result JSON hash;
- creation timestamps with timezone and monotonic/device timestamps when available.

If one required field is absent, the result can still be inspected as data but must be marked `REVIEW_REQUIRED` or `PHYSICAL_UNVALIDATED`, never silently `VALID`.

---

## 8. Profile model and configuration safety

Profiles are immutable revisions. Editing a profile creates a new draft revision; already-executed runs retain the exact revision used.

Each profile includes:

- stable profile ID, revision and human-readable name;
- purpose tag: simulation, signal calibration, digital bench or Phase-A bounded;
- source frequency assumption and approved range;
- selected R/L bitmap and interpreted values from **versioned measured hardware configuration**;
- approved fixture/topology revision;
- fixed ballast and limits from the approved configuration (not freely editable in the operator UI);
- acquisition configuration and capture window IDs;
- measurement boundary definition for each voltage/current channel;
- preflight gates and quality thresholds;
- allowed role to edit/approve;
- creation/review/approval audit events.

### Profile controls

- `New Draft`
- `Duplicate Revision`
- `Validate Draft`
- `Submit for Approval`
- `Approve Revision` (authorized role only; not while a run is active)
- `Retire Revision`
- `Compare Revisions`
- `Export JSON`

Do not provide an unconstrained button called `Toggle Relays`. The profile editor presents intent-level values and verified states, never arbitrary GPIO/coil controls. In simulation, selectors are visible but prominently simulated. In physical mode, selector requests are only available under validated state-machine and source-off conditions.

All numerical fields show units, bounds, the validation reason and whether a value is nominal, measured, calibrated or estimated. No ambiguous default zero. Unknown measured values are `NOT CONFIGURED`.

---

## 9. Operator workflow

### 9.1 Start-up

1. Frontend loads and fetches `/api/v1/system/summary`.
2. Header defaults to `CONNECTING`; no green-ready assumption.
3. Backend queries one device status through the DeviceActor.
4. Readiness engine evaluates freshness, mode, faults, calibration, profile and artifact-storage health.
5. Dashboard shows a clear mode banner and all readiness blockers.
6. If disconnected, show `DEVICE DISCONNECTED` with diagnostic steps; do not offer physical ARM/TEST.

### 9.2 Create run

1. Operator selects an approved profile revision and enters run metadata.
2. Backend snapshots profile/config/calibration/build identity.
3. Preflight evaluates all required gates; each row shows source, current state, timestamp/freshness, severity and explanation.
4. If any gate is FAIL/UNKNOWN/STALE, `Continue to ARM` remains disabled; no override-by-click.
5. Operator reviews configuration summary and confirms intent.
6. Backend issues a typed request with an idempotency key.
7. DeviceActor serializes command and awaits ACK/NACK.
8. UI displays requested state versus confirmed device state separately.
9. Before a test event, backend refreshes readiness and the MCU independently evaluates its conditions.
10. During the event, browser updates are observational; acquisition never depends on browser render timing.

### 9.3 Capture and analysis

1. MCU reports capture complete and source-off verification state.
2. Host requests frozen raw metadata and chunked transfer only after capture freeze.
3. Each chunk has run/session/offset/length/CRC or protocol-equivalent validation.
4. Write artifact to a temporary path; verify expected size and hash; flush/fsync; atomically rename.
5. Commit artifact metadata and audit row after the artifact is durable; handle crash recovery explicitly.
6. Analyze only the frozen artifact plus a frozen calibration/configuration snapshot.
7. Run quality gates before computing or publishing a valid result.
8. Store algorithm version and parameters with the result.
9. Generate report from an immutable `report_snapshot.json`, not live mutable profile/config rows.

### 9.4 Interrupted or failed run

- Reconnect and re-query actual device state.
- Verify source-off via defined fresh feedback, not the last UI label.
- Preserve partial RAW chunks and mark them partial/untrusted; do not label them complete.
- Add `INTERRUPTED_NEEDS_REVIEW` with precise cause and last-known state.
- Do not auto-repeat a test.
- Keep the fault evidence and allow export of a diagnostic bundle.

---

## 10. Serial transport and API boundary

### DeviceActor responsibilities

- Sole owner of UART/USB serial port.
- One bounded TX queue and one receive parser.
- COBS framing, protocol version, length and CRC32C validation.
- Session/sequence validation; duplicate/out-of-order rejection.
- Command-specific timeout and ACK/NACK errors.
- State/status reconciliation after timeouts.
- 1500 ms lease semantics as defined by the firmware spec, with explicit telemetry.
- Immutable diagnostic events and bounded memory usage.
- Never directly authorize a test from UI state; use domain readiness plus MCU acknowledgement.

CRC32C is transport/data-error detection, **not authentication**. SHA-256 detects artifact change only when compared to a trusted manifest; a digest stored alongside a file is not by itself tamper-proof. The initial design should call this `integrity verification`, not `tamper-proof certification`.

### HTTP route groups

Use `/api/v1` and typed JSON errors.

**Read routes**

- `GET /api/v1/system/summary`
- `GET /api/v1/system/health`
- `GET /api/v1/device/status`
- `GET /api/v1/device/events`
- `GET /api/v1/readiness`
- `GET /api/v1/profiles`
- `GET /api/v1/profiles/{profile_id}/revisions`
- `GET /api/v1/runs`
- `GET /api/v1/runs/{run_id}`
- `GET /api/v1/runs/{run_id}/events`
- `GET /api/v1/captures/{capture_id}`
- `GET /api/v1/captures/{capture_id}/waveform-preview`
- `GET /api/v1/captures/{capture_id}/analysis`
- `GET /api/v1/reports/{report_id}`
- `GET /api/v1/audit`
- `GET /api/v1/diagnostics/summary`

**Mutating routes (server authorization + audit required)**

- `POST /api/v1/runs` — create draft record
- `POST /api/v1/runs/{run_id}/preflight` — snapshot readiness and return gates
- `POST /api/v1/runs/{run_id}/arm-request`
- `POST /api/v1/runs/{run_id}/test-request`
- `POST /api/v1/runs/{run_id}/abort-request` — software abort request only; not E-stop
- `POST /api/v1/device/disarm-request`
- `POST /api/v1/profiles` — create draft
- `POST /api/v1/profiles/{id}/validate`
- `POST /api/v1/profiles/{id}/submit-approval`
- `POST /api/v1/profiles/{id}/approve`
- `POST /api/v1/reports/{run_id}/generate`
- `POST /api/v1/exports`

No API route for remote E-stop, hardware latch clear, arbitrary GPIO, arbitrary relay toggles or remote calibration writes.

### Live update pattern

Use Server-Sent Events (SSE) or modest polling for **status and event deltas**, not raw high-rate samples. A reasonable initial target is 2–4 status updates per second for status cards, with slower updates for health metrics. Waveforms are fetched as frozen capture previews after recording; downsample for screen width while preserving access to the full-resolution raw file. Measure performance on the actual Pi rather than promise theoretical latency.

---

## 11. Security and access model

### Network posture

- No cloud dependency and no automatic external telemetry.
- Default bind to local interface; explicit setup is required to enable access from a controlled lab LAN.
- Never expose the HMI/API directly to the public internet or configure router port forwarding.
- Host firewall allows only required ports from a designated local subnet when LAN access is intentionally enabled.
- Frontend and API use the same origin; avoid wildcard CORS.
- Apply request origin/CSRF protections to cookie-authenticated mutations, server-side authorization to every mutating route, secure session cookies, input validation, rate limits on login and command endpoints, CSP and restrictive content types.
- Use a first-run supervisor setup; no default password, no hard-coded credentials, no credentials in Git.
- Separate read-only monitor access from operator/maintainer abilities.

### Suggested roles

- `VIEWER`: overview, waveform preview, reports and diagnostics read-only.
- `OPERATOR`: create run, select approved profile, request permitted sequence and export evidence.
- `SUPERVISOR`: approve profile revisions, close review outcomes, create operator accounts if needed.
- `MAINTAINER`: software/firmware identity, configuration, calibration record management and controlled commissioning workflow.

Role permissions do not replace physical authorization or hardware keys/interlocks. Do not store a plaintext password or use obscurity as security.

### Audit event fields

`event_id`, UTC timestamp, monotonic timestamp if available, actor ID/role, action, target type/ID, prior/new state, reason, request ID, source IP/session (for security audit), firmware/mode/config revision, outcome, and a correlation ID. Avoid logging passwords, session tokens or unrelated personal data.

Audit should be append-only at the application policy level, with exportable bundles and integrity hashes. Because SQLite/filesystem access by an OS administrator can alter local records, the UI must not claim cryptographic tamper-proof storage without a separately designed and validated protected-key/signing or external audit mechanism.

---

## 12. Persistence and artifact format

### SQLite tables (minimum)

- `users`, `sessions` (if login is enabled)
- `profiles`, `profile_revisions`, `profile_approvals`
- `runs`, `run_events`, `readiness_snapshots`
- `device_sessions`, `device_events`, `firmware_builds`
- `captures`, `capture_chunks` (only if needed for resumable transfers)
- `calibration_records`, `configuration_revisions`
- `analysis_results`, `quality_gate_results`
- `reports`, `artifacts`, `audit_events`
- `system_settings`, `schema_migrations`

No raw waveform arrays in SQLite. Keep raw files and generated PDFs in the artifact filesystem and index by stable IDs.

### Directory per run

```text
data/runs/<run-id>/
  run-manifest.json
  profile-snapshot.json
  readiness-snapshot.json
  device-status-before.json
  raw/
    capture-0001.bin
    capture-0001.sha256
  analysis/
    analysis-input.json
    result-v1.json
    quality-gates.json
  report/
    report-snapshot.json
    report-v1.pdf
    report-v1.sha256
  events.jsonl
```

### Atomic write and recovery

1. Write to `.partial`/temporary path.
2. Verify framing, byte count, metadata and expected offset coverage.
3. Flush buffers and `fsync` file, then hash.
4. Atomically rename within the same filesystem.
5. Persist committed artifact metadata + audit record in SQLite transaction.
6. Reconcile orphan temporary files/artifacts during startup; never silently upgrade incomplete capture to complete.
7. Include database and artifact filesystem in backup/restore workflow; SQLite WAL files are part of live persistent state while the database is open, so do not copy only the main DB file as an ad-hoc backup.

SQLite WAL may improve reader/writer concurrency, but choose journal/synchronous settings based on measured durability and performance. For critical run/audit commits, prefer durable configuration and test it under abrupt-power-loss scenarios. WAL `synchronous=NORMAL` can lose a recent committed transaction on power failure; `OFF` is unsuitable for evidence-critical writes.

### Export package

Each export has a manifest with relative path, byte length, SHA-256, file type, creator, UTC creation time, source run, profile/config/calibration revisions, analysis version and software build ID. Hashes provide integrity checks, not signatures or proof that the source itself was truthful.

---

## 13. Measurement analysis boundary

Keep all calculations in a pure, versioned analysis package. The HMI displays output; it does not implement equations inside components.

Recommended pipeline:

1. Validate capture identity, expected frame count, sample rate and schema.
2. Validate sequence continuity, clipping/saturation, missing samples, DMA overrun and channel quality.
3. Load the exact calibration and configuration snapshots recorded at run time.
4. Identify the approved analysis window only from stored event/timestamp metadata.
5. Apply declared offset/gain/phase corrections.
6. Compute declared metrics (V/I RMS, fundamental phasor, phase, R/X/PF, I²t) only when channel boundaries and baseline definition support those calculations.
7. Attach metric-specific validity and uncertainty/limitations metadata.
8. Run quality gates and classify result.
9. Store deterministic result JSON and report-input snapshot.

Every derived number needs a unit, data window, algorithm version and quality state. “Calculated” does not mean “validated.” Any unsupported channel boundary, unmeasured inductance, missing calibration or diagnostic-only configuration must block a precision PASS.

### Avoid these errors

- Do not infer total loop impedance from voltage measured only across a nearly-closed DUT unless the measurement plan says that voltage boundary is intended and the model supports it.
- Do not report actual Icn/Ics or breaker compliance from the 18 V low-energy rig.
- Do not claim the 40 kS/s rate automatically captures every microsecond transient.
- Do not turn simulated current-error estimates into physical calibration claims.
- Do not label an estimate as a reference measurement.

---

## 14. Web information architecture and design rules

Persistent left navigation:

1. Overview
2. New Run
3. Run Monitor
4. Profiles
5. Captures & Analysis
6. Reports
7. Calibration
8. Diagnostics
9. Audit Trail
10. Settings (maintainer-only sections gated)

Persistent top bar:

- product mark and instrument ID;
- environment banner (`SIMULATION`, `DIGITAL BENCH`, `SIGNAL CALIBRATION`, `PHASE-A BOUNDED`);
- controller connection/freshness;
- device-reported state;
- hardware permit/source feedback status (never imply these are verified if unknown/stale);
- logged-in user/role;
- local time with timezone and clock-health indicator.

Global patterns:

- Desktop-first operator UI optimized at 1440×900 and usable at 1280×720; layout can reflow at smaller widths, but physical-control workflows require a large-screen operator station.
- Neutral surfaces, visible text hierarchy, consistent label/units, stable control positions.
- Critical states have words + icon + color; never color alone.
- `UNKNOWN` and `STALE` are distinct from `OFF` and `PASS`.
- Use short, actionable alarms with source, timestamp, consequence and permitted next step.
- Avoid flashing, animated alarm backgrounds, decorative gauges, excessive gradients and large marketing-style hero cards.
- Modal confirmation is not a safety device. Use a clear review step, readiness gates and firmware/hardware guards.
- Do not label a UI button “Emergency Stop.” A red `Request Abort` button is only a software abort request and must say so.
- Do not place physical safety actions only behind navigation; real E-stop is hardware.
- Disable controls with a nearby explanation and preserve the reason in accessible text.
- Support keyboard focus/visible focus, readable contrast, non-color indication and accessible chart summaries.

### Color system — recommended tokens

This is a proposed high-performance style system, not a quoted standard palette.

| Token | Hex | Use |
|---|---|---|
| `app-bg` | `#F3F5F7` | Main neutral background |
| `surface` | `#FFFFFF` | Cards, panels, dialogs |
| `surface-muted` | `#E9EEF3` | Secondary panel/table header |
| `border` | `#CBD5E1` | Dividers, card borders |
| `text-primary` | `#182230` | Main text |
| `text-secondary` | `#536274` | Helper text, labels |
| `nav-bg` | `#152434` | Persistent left navigation |
| `nav-hover` | `#24394F` | Hover/selected nav background |
| `brand-blue` | `#2457A7` | Primary non-hazard actions, focus |
| `info-blue` | `#1D4ED8` / bg `#EAF2FF` | Informational state |
| `success-green` | `#18794E` / bg `#EAF6EF` | Confirmed healthy/pass only |
| `warning-amber` | `#9A5B00` / bg `#FFF4DB` | Warning, pending operator attention |
| `fault-red` | `#B42318` / bg `#FEE4E2` | Active fault and destructive/abort request UI |
| `unknown-gray` | `#475467` / bg `#EAECF0` | Unknown, not configured, stale (add label) |
| `wave-current` | `#0F766E` | Current trace |
| `wave-voltage` | `#7C3AED` | Voltage trace |
| `wave-reference` | `#B45309` | Reference/threshold trace where needed |

Use colors sparingly and consistently. Do not paint entire panels green just because the system is nominal. A readiness banner should be mostly neutral with a compact state token. A red fault uses an icon, explicit text and timestamp; avoid repeated flashing.

### Typography and geometry

- Use a system sans/Inter-like family; do not require remote fonts on an offline instrument.
- Page title 24–28 px; section title 16–18 px; body 14–16 px; dense tables at least 13 px; units/helper text 12–14 px.
- Critical numerical values 28–36 px but not giant at the expense of evidence/context.
- Minimum normal click/tap target about 40–44 px high; critical primary controls 44–48 px.
- 8 px spacing rhythm; 12–16 px card padding; 16–24 px panel gap; consistent corner radius 6–10 px.
- Use tabular numerals for values; always show units and valid/unknown state.
- Use thin borders rather than heavy shadows; no glassmorphism or glossy buttons.

### Button semantics

- Primary blue: `Create Run`, `Save Draft`, `Generate Report`, `Export Evidence`.
- Neutral: `Cancel`, `Back`, `View Details`, `Compare Revisions`.
- Amber: `Review Blockers`, `Confirm Configuration`, `Acknowledge Alarm` when applicable (ack does not clear hardware latch).
- Red: `Request Abort` only when there is an active run; copy must say “software abort request, not emergency stop.” Never offer a browser `Clear Safety Fault` action.
- `Request ARM` / `Request TEST` require staged confirmation and all gates fresh PASS; design their state explicitly and avoid one-click accidental activation. Exact color is less important than wording, permissions, preconditions and state acknowledgement.
- Disabled buttons must have visible explanation; do not rely on hover-only tooltips.

---

## 15. Screen-by-screen functional UI specification

### 15.1 Overview

Purpose: answer “Can I safely proceed, what is unknown, and what happened recently?” in under a few seconds.

Order:
1. Full-width environment strip. In simulation it says `SIMULATION — NO PHYSICAL HARDWARE CONTROL`.
2. Device summary: connected/disconnected, firmware/build ID, last valid heartbeat/status age, controller state.
3. Readiness gate list with PASS/FAIL/UNKNOWN/STALE and evidence source/time.
4. Hardware-permit panel: E-stop input, guard input, thermal input, OC permit, MCU permit, source contactor auxiliary, independent source-present feedback, selector lockout status. These values may show “not wired/not commissioned” until the physical input exists; do not fake PASS.
5. Last run and last fault cards.
6. Storage space and write-health / clock sync status.
7. `Create Run` and `Open Diagnostics` buttons; physical sequence controls only when allowed.

### 15.2 New Run wizard

Steps: Run metadata → profile/revision → configuration summary → preflight gates → final review.

Fields include run name/ID (generated), operator, notes, DUT make/model/serial if collected, profile revision, mode, hardware revision and test objective. Do not make operator manually retype calculated circuit values. Show selected R/L interpreted values from the approved configuration revision.

Preflight gate row: label, state token, observed value, expected condition, source, last update, freshness limit, help/reason. Sort blocking gates first. Unknown/stale gates block proceeding. A `Recheck` refreshes device data and returns a new snapshot; it does not clear a fault.

Final confirmation: summary of mode, profile revision, fixture, source limits, and command being requested. Use one explicit checkbox/confirmation phrase only if justified; never use it as a substitute for a real state gate.

### 15.3 Run Monitor

Layout at 1440×900:
- Top 72–96 px: Run ID, mode, elapsed time, device state, connection freshness, source feedback.
- Left 240–280 px: state timeline and chronological event log with timestamps.
- Center 60–70% width: status/measurement tiles and captured waveform viewer.
- Right 260–320 px (collapsible): readiness/quality flags and last command ACK/NACK.
- Bottom 56–72 px: state-appropriate actions, with `Request Abort` only during an active software-managed run.

Never imply the browser samples raw 40 kS/s live. Before frozen capture, show acquisition/trigger/capture status and low-rate telemetry. After capture, show a frozen waveform. Raw transfer progress, expected bytes and verified bytes belong in a separate transfer state.

### 15.4 Profiles

Table: profile name, revision, purpose/mode, status, updated by, last validation, configuration revision, actions. Use Draft/Validated/Pending Approval/Approved/Retired states. Profile details show resistor bitmap, inductor bitmap, measured R/L mapping revision, ballast setting (read-only for operator), source frequency, acquisition preset, allowed range and validation warnings. Provide an explicit `Compare Revisions` view.

### 15.5 Captures & Analysis

Capture table: run ID, capture ID, mode/result class, timestamp, sample rate, frame count, quality state, file size, raw hash. Detail tabs: Overview, Waveform, Metrics, Quality Gates, Provenance, Raw Artifact.

Waveform viewer: timebase control, autoscale, channel checkboxes, cursor readouts, event markers and full-resolution region selection where supported. Voltage and current have units on axes. Show plotted-data decimation note when waveform is downsampled for display. The raw binary file remains unchanged. If analysis is invalid, show metrics as `NOT VALID`/`REVIEW` rather than a misleading plausible value.

### 15.6 Reports

Report list with version and generation time. Detail page includes executive run summary, mode and limits, method/config revision, raw artifact hash, calibration and hardware identity, V/I metrics, R/X/PF/I²t where valid, quality gates, issues/limitations, algorithm version and audit provenance.

Prominent report class:
- `SIMULATED RESULT`
- `PHYSICAL — NOT VALIDATED`
- `PHYSICAL — PROJECT VALIDATION GATES PASSED`

Avoid `IEC CERTIFIED`, `100% accurate`, `tamper-proof`, or compliance PASS in Phase-A. Report actions: `Preview`, `Generate New Version`, `Export PDF`, `Export Evidence Bundle`, `Verify Bundle`. Reports should be regenerated from an immutable run snapshot and versioned algorithms.

### 15.7 Calibration

Show calibration record ID/version, date, operator, reference instrument make/model/serial, reference calibration validity, channel gain/offset/phase/uncertainty, supported range, verification residuals and status. Distinguish `DRAFT`, `VERIFIED`, `EXPIRED`, `INVALIDATED`, `SIMULATION ONLY`. Only authorized maintainers can propose changes; two-person review can be added if the workflow requires it. No browser action can override calibration status.

### 15.8 Diagnostics

Cards: backend health, device communication, session/sequence counters, bad CRC/frame count, queue saturation, last ACK/NACK, firmware version, ADC/DMA overrun counters, capture-ring readiness, sample-frame gaps, storage health, clock status and recent faults. Provide `Export Diagnostic Bundle` (read-only). Hide physical commands from this screen. A simulator diagnostic must say `SIMULATED DEVICE`.

### 15.9 Audit Trail

Append-only UI view with filters by date, actor, event class, run ID, profile revision and outcome. Every record has source, actor, timestamp, target, before/after state and correlation ID. Do not let normal roles edit/delete events. Local OS-admin tampering remains a threat; communicate the integrity boundary truthfully.

### 15.10 Settings

Sections: General; Network (read-only by default; isolated-LAN enablement gated); Users & Roles; Data/Backup; Software & Firmware Identity; Device Configuration; UI Preferences; Release Status. Hardware-related settings are not generic toggles; changes create a new revision and may require re-commissioning gates.

---

## 16. Error, empty and degraded states that must be designed

Create explicit designs for all of these, not just the happy path:

- first run / no device configured;
- simulation active;
- device disconnected;
- stale status/heartbeat;
- source-off feedback unknown;
- E-stop or guard open;
- thermal/overcurrent permit failed;
- selector state unknown;
- calibration missing/expired;
- profile draft not approved;
- sample-rate mismatch;
- DMA overrun/sample gap;
- capture incomplete or corrupt;
- CRC/framing/sequence error;
- source failed to turn on within timeout;
- source-off could not be confirmed;
- server restart during a run;
- browser reconnect after stale tab;
- disk low/full or raw artifact write failure;
- UTC/time synchronization questionable;
- analysis failed or quality gates blocked;
- report generation failure;
- export verification mismatch;
- permission denied;
- unknown/unexpected device state;
- an active fault latch (acknowledge/display only; no software clear).

Every error page/panel should answer: what happened, what data or state is known, what is unknown, what action is safe/permitted, and whether a re-test is prohibited pending review.

---

## 17. Performance targets to measure (not promises)

Use these as initial engineering targets and profile on actual hardware:

- dashboard useful state loaded in under 2 seconds on the dedicated local UI after warm start;
- status/event updates 2–4 Hz without blocking commands;
- normal frontend idle memory bounded; browser chart never receives the full capture as frequent live events;
- one serial writer, no unbounded queue, no duplicate command after timeout;
- no data loss from backend/UI rendering load during acquisition;
- raw capture transfer verified by byte count/offset/hash before analysis;
- capture data not kept entirely in RAM if avoidable; stream chunks to a temp file;
- report generation operates on immutable inputs and returns a clear progress/result state;
- app/system restart recovers into unknown until actual device state is queried;
- no externally hosted asset required for core function.

Do not optimize by weakening audit durability or using SQLite `synchronous=OFF` for evidence-critical writes. Run a controlled power-loss test after choosing storage settings and SD-card/SSD media.

---

## 18. Verification strategy and release gates

### Software-only (while components are missing)

1. Type-check frontend and API schemas.
2. Unit-test every state transition and readiness rule.
3. Property/fuzz tests for COBS frames, length bounds, CRC32C, session and sequence handling.
4. Simulation device implements the same typed interface but presents an unmissable simulation banner.
5. API tests for denied commands, missing gates, duplicate request IDs and timeouts.
6. Browser tests for all 10 screens and all degraded/error states.
7. Deterministic capture generator with known waveform parameters.
8. Golden-file tests for result JSON and report snapshots.
9. Simulated abrupt stop during transfer; verify partial files never show complete.
10. Security checks for role access, CSRF/origin enforcement and forbidden routes.

### Digital-only hardware stage

- boot to safe state;
- actual UART framing/CRC/session behavior;
- physical firmware identity and state telemetry;
- ADC timer/DMA and raw ring behavior with source isolated/disabled;
- watchdog and communication loss behavior;
- source-permit remains disallowed after reset until required conditions pass.

### Signal/calibration stage

- isolated signal injection; verify gain, offset, phase, clipping and sample continuity;
- reference instrument residuals;
- calibrated V/I channel mapping and measured voltage boundaries;
- raw-to-report reproducibility.

### Phase-A commissioning stage

- approved isolated low-energy source setup only, reviewed schematic and BOM;
- measure actual R/X/L/PF and fixture/source baseline;
- repeated-run statistics;
- physically inject each approved fault and verify permit removed, fault latched and no auto-rearm;
- verify independent source-off feedback and selector interlock;
- test host/browser loss, serial loss, MCU reset, disk-full and power-loss scenarios.

All current physical gates G1–G6 remain `OPEN` until dated, repeatable test evidence is attached. Simulator tests do not close physical gates.

---

## 19. Build order

### Phase 0 — Freeze shared contracts

- Approve the vocabulary: device states, run states, modes, gate states, error codes and result classes.
- Reconcile schematic/topology/config assumptions with engineering owner.
- Pin repository structure and API/protocol schemas.
- Import shared `DESIGN.md` into Stitch; generate a small connected UI shell before all screens.

### Phase 1 — Simulation vertical slice

- Header/mode banner, overview/readiness, new-run wizard, simulated run sequence.
- SQLite records and audit events.
- Synthetic raw artifact and versioned analysis/report.
- Complete error paths and tests.

### Phase 2 — Profile, capture and reports

- Profile revisions/approval, raw metadata browser, waveform chart, quality gates, report and export manifest.
- Golden files and deterministic analysis regression.

### Phase 3 — Device protocol integration

- Hardware transport behind same interface, parser tests, single DeviceActor, status freshness and command reconciliation.
- Still no source activation until firmware/toolchain/electrical build are reviewed.

### Phase 4 — Digital and calibration commissioning

- Actual board, source-disabled tests, then signal-only calibration.
- Mark evidence gates with timestamp, build, operator, method, result and artifacts.

### Phase 5 — Bounded Phase-A physical validation

- Only after schematic/BOM/safety review and physical commissioning sequence.
- Build test evidence; no unqualified high-current operation.