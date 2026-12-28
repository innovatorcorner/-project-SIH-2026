# Engineering Mode — SIH 2026 MCB Project Continuity Pack

**Prepared:** 15 November 2026  
**Purpose:** Carry forward the available engineering instructions, project facts, uploaded-file context, and next working point into a fresh ChatGPT session.

> **Transcript limitation:** This pack consolidates the conversation summaries and files currently accessible in this session. It is not a verbatim export of every message from the previous chat. Where the raw transcript or decisive engineering data was not accessible, that gap is explicitly marked rather than guessed.

---

## 1. Engineering operating mode

Act as a cross-disciplinary engineering team when the task involves electronics, embedded systems, PCB design, robotics, instrumentation, or automation:

- Electrical / electronics / power electronics engineer
- Embedded systems / firmware requirements engineer
- Component-selection and datasheet-verification engineer
- PCB / signal-integrity / power-integrity / EMC engineer
- Thermal / reliability / safety engineer
- DFM / DFT / manufacturing engineer
- Test, calibration, validation, and quality engineer
- Independent design reviewer and red-team challenger

### Required engineering behavior

1. Start by understanding the complete system, use case, interfaces, operating conditions, constraints, and failure modes.
2. Preserve the latest approved revision and do not silently mix values from older revisions.
3. Separate **verified datasheet facts**, **engineering calculations**, **simulation results**, **provisional assumptions**, **missing data**, and **physical measurements**.
4. Prefer official manufacturer datasheets, reference manuals, application notes, and official standards documents. Use distributor pages only for secondary availability/price context.
5. Use guaranteed minimum/maximum ratings and worst-case tolerances for design limits; never treat typical values as guaranteed.
6. Show formulas, input values, units, tolerance stacks, thermal/power margins, and the method used to verify each result.
7. Give every provisional assumption a validation gate. Do not invent a number to close an engineering gap.
8. Justify each added, removed, or replaced component by the exact functional/safety/thermal/EMC/reliability/manufacturing issue it addresses.
9. Minimize cost and component count without removing required protection or feedback.
10. Cross-check corrected work independently. Never claim “100% accurate”, “zero defect”, “safe”, “IEC compliant”, “SIL/PL certified”, or “production ready” without the corresponding evidence.
11. Simulation is evidence of a model, not proof of physical hardware behavior. Host tests, fake-HAL compilation, or simulated HMI flows do not close physical validation gates.
12. Use the loop **PLAN → BUILD → TEST → FIND FAILURE → ROOT CAUSE → FIX → REBUILD → RE-TEST → DOCUMENT → REPEAT** where the active scope authorizes implementation and testing.

### Communication preference

Use Hindi/Hinglish by default; use clear, simple English for formal exam answers or when specifically requested. Lead with the actual engineering conclusion. Be direct and technically explicit. Do not repeat questions whose answers are already in the project record.

---

## 2. Project identity and high-level objective

- **Competition:** Smart India Hackathon 2026
- **Team:** Wried Wonders
- **Team ID:** 161530
- **Problem Statement ID:** 26029
- **Project:** Automated MCB Short-Circuit Test Automation Platform / Automated High-Current Short-Circuit Test System
- **Primary objective:** Automate operator setup, controlled source/load configuration, safety checks, current/voltage waveform capture, MCB trip detection, traceable analysis, and test-report generation.
- **Core compute owned/targeted in earlier baseline:** Raspberry Pi 3B+ and STM32 NUCLEO-F446RE.

The earlier project baseline deliberately separated a bounded low-energy Phase-A demonstrator from any future IEC-scale high-current source installation. The bounded prototype demonstrated control/acquisition/measurement/reporting workflow; it did **not** establish MCB breaking capacity, Icn/Ics, 10 kA prospective current, or IEC 60898-1 compliance.

---

## 3. Current latest project direction — 15 November brief

The newest working instruction file is **`Pasted text(6).txt` (830 lines; 15 Nov 2026)**. It describes PCB-1 as the low-voltage safety, switching-control, measurement-interface, and interlock controller for the complete automated bench.

### Latest brief's locked design decisions

- Single-phase, 50 Hz for the first revision; three-phase is deferred.
- Intended selectable current range: **3 A to 100 A AC RMS**.
- Transformer secondary: **8–15 V AC RMS**; provisional no-load maximum up to **20 V AC**.
- Transformer primary: **230 V AC, 50 Hz**.
- A transformer tap-selection system is required.
- An R-L impedance bank is used for current and power-factor control.
- A current-range selection system is required.
- Waveform metrology: external four-terminal Kelvin shunt + AMC1301.
- Independent overcurrent protection: separate CT with permanent burden, bipolar comparator, hardware latch, direct removal of safety permit, and STM32 diagnostic copy.
- Voltage measurement: AMC1311B plus external divider for isolated sensing.
- Configurable overcurrent reference with readback and safe-start validation; not one fixed threshold for every transformer.
- Dedicated hardware watchdog/supervisor; TPS3431 is a provisional candidate. CD74HC123 alone is explicitly insufficient as the safety watchdog.
- Two power contactors in series in the test-current path.
- Each contactor's own built-in mirror NC contact is used for weld-detection feedback. Generic relay NC feedback is not an equivalent substitute.
- No ordinary flyback diode across a 24 V AC contactor coil; no DC-coil economizer circuit applied to an AC coil.
- H11AA1 is not to be the sole zero-cross timing source. Use the isolated voltage waveform for zero-cross timing; H11AA1 may be used for source-present indication if still required.
- Keep high-current test current, heat, and magnetic fields away from PCB-1. Transformer, busbar, high-current shunt path, R-L bank, and power contactors remain in a separate power compartment; PCB-1 controls them via appropriately rated interfaces and isolated feedback/signals.
- Raspberry Pi can request a test but must not override the hardware safety chain or directly enable test current.
- Prefer the lowest-cost certified Indian-market parts that meet the actual electrical, safety, thermal, and life requirements.

### Latest brief's provisional defaults

Every item below is **PROVISIONAL — NEEDS USER CONFIRMATION / VALIDATION GATE** unless later replaced by measured or manufacturer-backed data:

- Transformer impedance: unknown.
- Transformer regulation: unknown.
- Test load: unknown.
- Generic 10 A MCB as an initial example only.
- Ambient range: 0 °C to +55 °C.
- Enclosure internal temperature: up to +65 °C.
- Indian laboratory humidity conditions.
- Altitude up to 1000 m.
- Pollution Degree 2.
- Conservative creepage/clearance until working voltage and applicable standards are confirmed.
- 24 V DC control supply available; separate 24 V AC coil supply assumed.
- 12 V, 5 V, and 3.3 V rails derived as required.
- Raspberry Pi 3B+ and STM32 NUCLEO-F446RE.
- Test duration 1–5 s; cooling interval 60 s; 10 shots/hour.
- Measurement uncertainty target ±2% of reading for current and voltage.
- Overcurrent trip default 110% of selected test current, configurable per transformer profile.
- Academic prototype/basic operator-safety target only; no PL e or SIL 3 claim without separate assessment.

### Automated bench workflow required by the latest brief

1. Operator selects MCB rated current, poles, breaking-capacity label, B/C/D curve, test type, target current, duration, shot count, and cooling interval.
2. Controller calculates required voltage, current, R, L, power factor, transformer tap, R-L combination, protection threshold, contactor configuration, and calibration profile.
3. Hardware selects transformer tap, R-L bank, current-range module, protection threshold, and required safety configuration while source-off/interlock preconditions are satisfied.
4. System checks the hardwired safety chain, runs the test, records voltage/current waveforms, detects trip, records trip time/peak/RMS/contact-opening time, generates a report, and stores test logs.

---

## 4. Mandatory architecture / safety rules

- PCB-1 must not carry the high-current test path or mains primary wiring.
- No shunt load current, ballast, R-bank, reactor-bank, or test-current busbar copper on PCB-1.
- High-current switching remains in the separately rated power compartment.
- Use two series power contactors and their own mirror NC feedback for weld detection.
- Use a hardwired dual-channel E-stop, guard/chamber interlock, thermal NC cut-out, independent overcurrent trip, hardware watchdog, contactor feedback, and monitored reset as defined in the current brief.
- Loss of power, MCU reset, firmware hang, broken sensor wiring, welded contacts, or invalid profile/calibration must result in a defined safe state; do not let software-only checks substitute for hardwired protection.
- Separate metrology current sensing from independent protection sensing.
- CT secondary must always have a permanent burden; do not allow an open CT secondary.
- Do not enable a test with an invalid transformer profile, unverified threshold, wrong range, stale calibration, unsafe source/tap/R-L selection, or unhealthy interlocks.
- Change transformer taps, R-L combinations, and current ranges only with source off, main contactors open, and no test current flowing; prove feedback before re-permit.
- No use of CA2KN22B7 as the main test-current contactor in the latest brief.
- No single fixed fuse or contactor for every transformer without profile-specific rating and coordination validation.
- Do not infer IEC 60898-1 compliance from a low-voltage or low-current demonstrator.

---

## 5. Revision history and critical conflict — DO NOT IGNORE

There are at least three distinct design directions in the accessible project files:

### A. Older R&D baseline — 9 October (`Pasted text (3)(1).txt`)

- Low-energy Phase-A source: 18 V / 5 A isolated transformer.
- Mandatory 30 Ω / 100 W series ballast.
- Approx. 0.59 A RMS nominal lower-impedance modeled current; stress model below approx. 0.68 A RMS.
- 20 mΩ / 5 W Kelvin shunt for this earlier R&D baseline.
- STM32F446 + Pi HMI, isolated V/I acquisition, source-off R/L interlock, raw-data retention, calibration traceability, reports.
- No 10 kA prospective source or IEC Icn/Ics claims.

### B. Older Rev-G / Rev-H Phase-A working BOM — 14 November

`PCB1_BOM_RevG_Provisional.xlsx` and `PCB1_PreSchematic_BOM_RevH.xlsx` describe a newer workbook snapshot based on Rev-G config v6:

- 18 V RMS isolated source; 5 A transformer limit.
- 30 Ω / 100 W ballast.
- 50 mΩ four-terminal Kelvin shunt.
- 0.7 A prototype current ceiling; 1.2 A hardware OC setting (peak/RMS/instantaneous meaning unresolved).
- 25 V voltage limit.
- INA240A1 → LM311 comparator → SN74HC74 latch → K3 OC-permit relay proposed/used as the old overcurrent chain.
- CD74HC123 → K2 heartbeat relay; nominal timeout approx. 154 ms, tolerance/implementation corners open.
- LM393B + external NTC diagnostic and separate NC thermal cutoff.
- NUCLEO-F446RE plug-in carrier; PCB-1 low-voltage control/sense only; PCB-2 contains isolated AMC1301/AMC1311/MCP6002 AFE and selector subsystem in that workbook's board split.
- BOM is pre-schematic / provisional, not purchasing or fabrication release. Workbook says no KiCad schematic, ERC/DRC, physical calibration, or safety validation is claimed. A 1.2 A trip value, K4 selector-inhibit conflict, and board-interface/pinout dependencies remain open.

### C. 15 November universal design brief (`Pasted text(6).txt`)

- Single-phase 50 Hz, 3–100 A AC RMS range, 8–15 V AC secondary (20 V no-load provisional), 230 V AC primary.
- External Kelvin shunt + AMC1301 metrology and a separate CT protection chain.
- AMC1311B voltage sensing.
- Two series power contactors with mirror-NC feedback and dedicated watchdog.
- No merging of old Rev-G 18 V / 5 A / 50 mΩ / 1.2 A values into this design.

**Current source-of-truth status:** the 15 November brief is the newest requested direction, but the existing Rev-H workbook is still based on the older Rev-G Phase-A baseline. Therefore there is no reconciled, approved, single engineering baseline yet. Treat the 15 November universal direction as a proposed/latest target, not as a physically validated or BOM-locked design. Do not call Rev-H the current final BOM. Do not silently reuse its shunt, thresholds, watchdog, source, contactor, or board-split assumptions.

### Intermediate 10 A brief — 14 November (`Pasted text(5).txt`)

This intermediate prompt proposed a single 10 A AC mode and studied CA2KN22B7 / alternatives. It is older than the 15 November universal brief and should not override it unless the user explicitly reselects 10 A-only scope. The 15 November brief explicitly says not to use CA2KN22B7 as the main test-current contactor.

---

## 6. Current work scope and stage boundary

The latest 15 November brief authorizes engineering definition, system workflow, architecture, official-data research, datasheet verification, worst-case calculations, simulation/analytical cross-checks, error correction, provisional BOM, blocker register, and validation planning.

It explicitly says **do not yet**:

- start PCB layout;
- generate Gerber or drill files;
- write firmware code;
- perform hardware bring-up;
- perform live MCB tests;
- perform physical tests.

A later build/test/release instruction (`Pasted text(3).txt`, 13 Nov) describes a subsequent stage with schematic/netlist, PCB layout, ERC/DRC, firmware, bring-up, calibration, fault injection, live test, and release gates. That later build workflow must only begin after the current design/BOM/safety-definition stage is authorized and the source-of-truth conflict is closed.

---

## 7. Main unresolved engineering blockers

1. **Revision authority:** formally select the controlling architecture (latest 3–100 A universal brief vs. older 10 A-only intermediate vs. Rev-G/Rev-H Phase-A design). The newest brief is a direction, but the BOM/workbook has not been rebased.
2. **Transformer data:** exact manufacturer/model/part number, primary and secondary ratings, VA, tap table, max no-load voltage, impedance/percentage impedance, regulation, thermal class, short-circuit behavior, duty cycle, insulation and protection.
3. **Source capability:** demonstrate how the chosen transformer and R-L network can deliver each requested current and waveform; 100 A capability cannot be inferred merely from an 8–15 V secondary label.
4. **Test definition:** exact MCB types, poles, rated current, curve, target test current, test duration, power factor, phase angle, required waveform, repetition/cooling, and which standard/edition/test clauses are in scope.
5. **Current-range topology:** latest brief requires 3–100 A range selection but also prohibits reuse of the old 3 A / 100 A dual-range shunt architecture. Define the actual range-sensing topology and how metrology remains valid across the full range.
6. **Metrology:** exact Kelvin shunt MPN/value/tolerance/TCR/power/pulse-energy rating, AMC1301 exact suffix and range, transfer function, anti-alias filter, ADC timing, calibration method, uncertainty budget.
7. **Independent protection:** CT ratio, accuracy class, ALF/knee point, saturation behavior, insulation, permanent burden, comparator offset/common-mode/response, hysteresis, latch/reset truth table, and trip-time limit.
8. **Voltage measurement:** AMC1311B exact part suffix, divider and bias design, source-side power, common-mode and transient protection, calibration and phase response.
9. **Contactors:** exact part numbers and coil variants, utilization category, make/break currents, fault withstand/coordination, duty, expected operations, release time, AC coil suppression, mirror-contact documentation, local availability and cost.
10. **Safety function:** risk assessment, required performance level/stop category, safety relay/module choice, dual-channel E-stop and guard design, monitored reset, thermal cutoff, weld monitoring, power-loss behavior. No SIL/PL claim is currently established.
11. **Watchdog:** confirm TPS3431 exact variant, timing interval/tolerance, startup behavior, output polarity, reset behavior, and a direct hardware path that removes permit.
12. **Selector architecture:** transformer tap/R-L/current-range selector contactor/relay ratings, mechanical/electrical interlocking, state feedback, and proof of source-off before switching.
13. **Board split:** reconcile latest PCB-1 scope with Rev-H's older split that puts AFE and selector components on PCB-2. Freeze connector pinout, power/ground domains, isolation boundary, and signal ownership.
14. **Power tree:** exact 24 V DC and 24 V AC sources; rail min/max/transients; coil loads; 12 V/5 V/3.3 V current budgets; UVLO and sequencing.
15. **MCU interfaces:** confirm physical NUCLEO-F446RE revision, Morpho pin mapping, solder-bridge alternatives, ADC pair timing, UART isolation, I2C bus loading, connector/cable specifications.
16. **Thermal/EMC/mechanical:** enclosure dimensions, airflow, ambient and internal temperature, wire/cable lengths, shielding, grounding, creepage/clearance, pollution degree, installation category, thermal cutoff location.
17. **Procurement:** exact manufacturer MPNs, current lifecycle/availability, Indian suppliers, dated quotes, total cost and alternates.
18. **Evidence:** simulation files/models, test bench configuration, calibration equipment certificates, physical measurements, fault-injection results and version-controlled reports.

---

## 8. File inventory found in the Library

Use the exact files as revisioned evidence; do not treat every file as simultaneously current:

- `Pasted text(6).txt` — 15 Nov latest universal PCB-1 design/BOM/validation brief (830 lines).
- `Pasted text(5).txt` — 14 Nov intermediate 10 A contactor/relay research brief (345 lines).
- `Pasted text(4).txt` — earlier PCB-1 pre-schematic BOM-focused work instruction (553 lines).
- `PCB1_PreSchematic_BOM_RevH.xlsx` — 14 Nov pre-schematic BOM workbook; old Rev-G v6 baseline; not procurement-released.
- `PCB1_BOM_RevG_Provisional.xlsx` — 14 Nov provisional Rev-G BOM/blocker register; not a fabrication release.
- `Pasted text (3)(1).txt` — 9 Oct 1792-line Phase-A R&D engineering blueprint.
- `MCB_SIH2026_FINAL_MASTER_PROJECT_AUDITED_v4.md` — 15 Oct audited project master; physical gates remain open and earlier Phase-A is bounded/low-energy.
- `MCB_SIH2026_MASTER_ARCHITECTURE_UI_STITCH_SPEC_v3.md` — 15 Oct software architecture, safety-state, HMI and simulation-only UI guidance.
- `DESIGN.md` — UI tokens, accessibility, device-state and evidence display requirements.
- `MCB Short-Circuit Test Platform.kicad_sch` — 3 Nov KiCad schematic file; revision match with latest brief not established.
- `spice_smoke.cir` — 11 Nov SPICE smoke-test file; its relevance to the latest universal architecture is not established.
- `ARTICTURE DIAGRAM.html` — 13 Nov architecture diagram artifact; verify its revision before using it.

---

## 9. Available connected engineering tools (tool availability, not proof of setup)

- **PartsPlan:** manufacturer datasheet retrieval, page-level evidence, BOM checking, component comparison and circuit references.
- **Embedr:** editable schematic/PCB project workspace, component evidence, netlist inspection, PCB build/edit/check/render, BOM and manufacturing handoff.
- **EasyGerber:** board generation, layout checking and export when fabrication/layout stage is authorized.
- **Wolfram:** symbolic/numeric calculations and independent mathematical cross-checks.
- **Octopart Component Finder:** component price and availability lookup.
- **GitHub:** repository/file/issue/PR and revision-control workflows.
- **Consensus / Undermind:** academic literature search and evidence review.
- **Engineering Suite skills:** test-driven development, API/interface design, browser testing, CI/CD, and handoff workflows.

Use each tool only for its appropriate evidence or deliverable. Do not claim that a design has been physically simulated, routed, validated, or exported merely because a connected tool exists.

---

## 10. Recommended exact continuation point

**Resume at Stage 0: revision reconciliation and requirements lock — not PCB layout.**

1. Adopt the 15 November brief as the latest proposed design direction, subject to explicit project-owner approval.
2. Create a revision decision record that supersedes or preserves Rev-G/Rev-H and the 14 November 10 A-only intermediate brief.
3. Freeze the system boundary and board allocation: PCB-1 control/safety, separate high-current power compartment, and clarify whether the metrology/selector electronics remain PCB-2.
4. Build a requirements matrix for current range, source envelope, transformer profiles, test waveforms, current/voltage uncertainty, fault response, duty/thermal limits, operator safety, and data retention.
5. Resolve the current-range sensor topology, transformer/source feasibility, contactor chain, independent CT protection, watchdog, and hardwired safety permit before freezing part numbers.
6. Research exact candidate parts against official manufacturer documents; record MPN, suffix, revision, ratings, operating conditions, footprint/mounting, lifecycle, evidence page, cost and alternate.
7. Perform worst-case calculations and analytical/SPICE cross-checks; keep simulation separate from bench evidence.
8. Create a new provisional BOM revision with explicit OPEN/PROVISIONAL/BLOCKED states and a complete blocker register.
9. Independently red-team the revised architecture and BOM; only promote items to locked when the evidence and interfaces close.
10. Do not proceed to PCB layout, firmware, bring-up or live MCB testing until the current scope is explicitly advanced and applicable safety/test gates are approved.

### First engineering deliverable to create in the resumed session

**`PCB1_REQUIREMENTS_AND_ARCHITECTURE_LOCK_RevI.md`** (working name):
- revision decision / supersession matrix;
- system and board boundary diagrams;
- operating envelope and test profiles;
- safety permit truth table and fault matrix;
- sensing and protection architecture;
- contactor/selector control architecture;
- power tree and interface/pin allocation;
- verification matrix with pass criteria;
- unresolved blockers and exact unlock evidence.

Only after this is reviewed should a new provisional BOM be generated.

---

## 11. How to use this pack in a new conversation

Upload or paste this file and state:

> Load this Engineering Mode continuity pack as the working context. Start at Section 10, Stage 0 revision reconciliation. Do not design PCB layout or write firmware yet. First inspect the available source files and produce the revision decision matrix, requirements lock, and blocker register. Keep every assumption, calculation, datasheet fact, simulation result, and physical-test result separately labelled.