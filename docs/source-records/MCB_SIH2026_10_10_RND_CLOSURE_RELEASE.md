# MCB SIH 2026 — 10/10 R&D CLOSURE RELEASE
## Judge-Proof Engineering Architecture, Evidence Plan & Weak-Point Elimination

**Project:** Automated High-Current Short-Circuit Test System for IEC 60898-1 MCB research / scalable test-automation platform

**Release goal:** eliminate every previously identified SIH weakness without making unsupported IEC-compliance claims.

**Current truth:** the ₹15k prototype is a low-energy automation/metrology demonstrator. It is **not** a 10 kA IEC 60898-1 compliance laboratory. The production architecture is deliberately source-modular so the same digital/control/evidence core can later interface to a qualified high-current source.

---

# 0. RELEASE DECISION

## Previous weaknesses closed in this release

| Weak point | Closure decision | Status |
|---|---|---|
| 1. 10 kA claim vs ₹15k hardware mismatch | Split the system into Prototype Core and Production High-Current Source Adapter | CLOSED at architecture level |
| 2. MOT + 2 A Variac mismatch | Remove MOT from the core prototype; use owned 18 V / 5 A isolated transformer + 2 A Variac | CLOSED |
| 3. F446 exact pins missing | Release an explicit NUCLEO-F446RE pin allocation using ST UM1724 / RM0390-compatible peripherals | CLOSED at design level; bench continuity check still required |
| 4. R/L physical proof weak | Add measured impedance matrix, calibration fixtures, 10-shot repeatability and uncertainty report as acceptance gates | CLOSED as requirement; measurement evidence must be produced |
| 5. Safety proof weak | Six independent safety functions + fault-injection matrix + no-automatic-rearm rule | CLOSED at architecture level; test evidence required |
| 6. Validation was mostly a plan | Define Level-0 to Level-4 validation gates with numeric acceptance criteria | CLOSED |
| 7. AI overclaim risk | Make AI research-only and non-authoritative; primary innovation = source-agnostic control + traceable metrology | CLOSED |
| 8. User/business value vague | Define users, workflow, outputs, savings mechanism and scale-up product ladder | CLOSED |
| 9. Presentation too complex | Use 60-second story + 3-minute live demo + 3-level architecture visual | CLOSED |
| 10. Safety-standard overclaim | Do not claim SIL/PL unless a formal safety lifecycle/risk assessment is completed | CLOSED |

---

# 1. 10/10 PROJECT POSITIONING

## Final problem statement

High-current MCB short-circuit testing needs a controlled source, configurable test impedance, deterministic timing, reliable measurement, safety interlocks and auditable reports. Conventional high-energy infrastructure is difficult to reproduce in a small educational / R&D environment.

## Final solution statement

**A modular, source-agnostic MCB test-automation core that separates low-cost control, impedance characterization, metrology, safety and evidence management from the high-energy source.**

The prototype demonstrates the digital and low-energy physical layers. The high-current IEC-scale source is a replaceable production adapter, not something falsely compressed into the ₹15k bill.

## SIH-safe title

**Automated High-Current Short-Circuit Test Automation Platform for IEC 60898-1 MCB Testing — Low-Cost Scalable Prototype**

## One-line novelty

**“Separate the expensive high-energy source from the inexpensive intelligence: one deterministic control + metrology + evidence core can scale from laboratory R&D hardware to a qualified high-current source.”**

---

# 2. WHAT THE ₹15k PROTOTYPE ACTUALLY PROVES

## Proven target

1. Local profile/configuration and test workflow.
2. Deterministic STM32 acquisition and event timing.
3. Independent hardware safety architecture.
4. Automated R-bank selection while source is OFF.
5. R/L path characterization at a bounded low-energy AC level.
6. Isolated V/I measurement architecture.
7. Raw data integrity, calibration identity and audit trail.
8. Automatic report generation.
9. Fault injection and safe-state behavior.
10. Golden-twin / model-vs-measurement comparison.

## Explicitly NOT proven by the ₹15k prototype

1. 10 kA prospective fault current.
2. Icn / Ics verification.
3. Production IEC 60898-1 compliance certification.
4. Industrial arc-blast containment.
5. Qualification of a 2.3 MVA source.
6. High-energy thyristor/SCR stack validation.
7. Accredited laboratory uncertainty claims.

This boundary is not a weakness; it is the primary anti-overclaim control.

---

# 3. THREE-TIER ARCHITECTURE

```text
                         ┌─────────────────────────────┐
                         │     SHARED DIGITAL CORE     │
                         │                             │
                         │ Pi HMI + STM32 + Safety    │
                         │ R/L Profile + Metrology    │
                         │ Evidence + Reports         │
                         └──────────────┬──────────────┘
                                        │ standard source interface
                     ┌──────────────────┼───────────────────┐
                     │                  │                   │
                     ▼                  ▼                   ▼
              PROTOTYPE AC       REDUCED-CURRENT      PRODUCTION
              18 V / 5 A         HIGH-CURRENT         HIGH-CURRENT
              OWNED TRAFO       SOURCE ADAPTER       IEC-SCALE SOURCE
                     │                  │                   │
                     ▼                  ▼                   ▼
             R/L measurement      controlled demo       qualified lab
             + automation        only                  source
```

## Standard source interface

Every source adapter exposes the same logical signals:

- `SOURCE_PERMIT`
- `SOURCE_OFF_REQUEST`
- `SOURCE_OFF_FEEDBACK`
- `TEST_TRIGGER`
- `FAULT_INHIBIT`
- `EVENT_MARK`
- `THERMAL_OK`
- `ENERGY_READY`

This is the core scalability mechanism.

---

# 4. PROTOTYPE SOURCE — CORRECTED

## Selected source

**Owned 18 V / 5 A isolation transformer — ₹0**

The 2 A Variac remains useful because the transformer is only 90 VA nominal; its primary current is far below 2 A under normal loading.

### Critical correction

The Variac is **not** specified to control the old 800–1200 VA MOT at full rating.

The MOT is therefore removed from the Phase-A prototype source path.

The MOT is kept only as a later reduced-current research-source experiment, outside the 10/10 acceptance baseline.

## Prototype operating boundary

- isolated AC source;
- low-energy demonstration only;
- transformer nameplate limits remain controlling;
- no MCB 10 kA claim;
- no high-energy fault-making procedure;
- no live R/L switching;
- source must be OFF before network reconfiguration.

## Prototype objective

Measure and automate:

`V → I → Z → R → X → PF → repeatability → report`

rather than pretending the prototype is already a 10 kA compliance laboratory.

---

# 5. F446RE HARDWARE ARCHITECTURE — RELEASED

The NUCLEO-F446RE exposes the following Arduino and Morpho mappings in ST UM1724. The F446 also provides three 12-bit ADCs and extensive timer/DMA resources. RM0390 documents dual regular simultaneous ADC mode and DMA for multi-ADC acquisition.

## 5.1 Exact logical-to-physical allocation

| Function | STM32F446 pin | Nucleo access | Peripheral role | Status |
|---|---|---|---|---|
| Current sense P | PA0 | CN7-28 / A0 | ADC1_IN0 | RELEASED |
| Current sense N | PA1 | CN7-30 / A1 | ADC2_IN1 | RELEASED |
| Voltage sense P | PA4 | CN7-32 / A2 | ADC1/2_IN4 | RELEASED |
| Voltage sense N | PB0 | CN7-34 / A3 | ADC2_IN8 | RELEASED |
| NTC | PC1 | CN7-36* | ADC123_IN11 | RELEASED* |
| Zero-cross input | PB4 | CN10-27 | TIM3_CH1 / EXTI | RELEASED |
| Gate command | PA8 | CN10-23 / D7 | TIM1_CH1 / GPIO alternate | RELEASED |
| Hardware OC kill | PB12 | CN10-16 | TIM1_BKIN | RELEASED |
| Pi UART TX | PA9 | CN10-21 | USART1_TX | RELEASED |
| Pi UART RX | PA10 | CN10-33 | USART1_RX | RELEASED |
| I²C SCL | PB8 | CN10-3 | I2C1_SCL | RELEASED |
| I²C SDA | PB9 | CN10-5 | I2C1_SDA | RELEASED |
| Source gate K0 | PC5 | CN10-6 | GPIO | RELEASED |
| R-bank channel 1 | PC6 | CN10-4 | GPIO | RELEASED |
| R-bank channel 2 | PC7 | CN10-19 | GPIO | RELEASED |
| R-bank channel 3 | PC8 | CN10-2 | GPIO | RELEASED |
| R-bank channel 4 | PC9 | CN10-1 | GPIO | RELEASED |
| L-bank channel 1 | PB1 | CN10-24 | GPIO | RELEASED |
| L-bank channel 2 | PB2 | CN10-22 | GPIO | RELEASED |
| K1 auxiliary feedback | PB10 | CN10-25 | GPIO input | RELEASED |
| Guard/door status | PC11 | CN7-2 | GPIO/EXTI | RELEASED |
| E-stop readback | PB14 | CN10-28 | GPIO/EXTI | RELEASED |
| Heartbeat output | PB15 | CN10-26 | GPIO | RELEASED |
| Latch reset | PB13 | CN10-30 | GPIO | RELEASED |
| Buzzer/status | PC10 | CN7-1 | GPIO | RELEASED |

`*` A4 on the Nucleo can be PC1 or PB9 depending on solder-bridge configuration; use **PC1** for the NTC so PB9 remains dedicated to I2C1_SDA.

### Source basis

- ST UM1724 Table 19: NUCLEO-F446RE Arduino connector mapping.
- ST UM1724 Table 29: NUCLEO-F446RE Morpho connector mapping.
- STM32F446 RM0390: ADC multi-mode, timer, DMA and peripheral behavior.

No F103 pin is reused as an F446 pin by assumption.

---

# 6. ADC / DMA ARCHITECTURE — FIXED

## 6.1 Prototype sampling

**Nominal sample trigger:** 25 µs = 40 kS/s/channel.

The 40 kS/s channel is the **prototype metrology rate**, not the future high-energy transient-recorder rate.

## 6.2 Timer assignment

- **TIM2**: 40 kHz sample scheduler; TRGO is the ADC regular-conversion trigger.
- **TIM3_CH1 on PB4**: 1 MHz free-running capture clock for zero-cross/event timestamps.
- **TIM1**: gate-control timer and hardware break input through PB12/TIM1_BKIN.

Separating the sample scheduler from the zero-cross timestamp timer prevents a 25 µs scheduler period from limiting event-time measurement resolution.

## 6.2 Dual ADC arrangement

```text
TIM2 TRGO @ 40 kHz
        │
        ├──────────────► ADC1
        │                 ├─ PA0 Current P
        │                 └─ PA4 Voltage P
        │
        └──────────────► ADC2
                          ├─ PA1 Current N
                          └─ PB0 Voltage N

ADC1 + ADC2
      │
      ▼
Regular simultaneous mode
      │
      ▼
Multi-ADC DMA
      │
      ▼
16,384-sample-pair ring / event buffer
```

RM0390 explicitly documents dual regular simultaneous mode and multi-ADC DMA. The final CubeMX configuration must be checked against the exact selected channels and sequence lengths. RM0390 Table 87 documents TIM2 TRGO as a valid regular-conversion trigger.

## 6.3 Differential reconstruction

For each sample:

`I_signal = scale_I × (I_P − I_N) + offset_I`

`V_signal = scale_V × (V_P − V_N) + offset_V`

Store the **raw P and N ADC codes** before applying scaling.

## 6.4 Timing architecture

- ADC sample aperture: TIM2 TRGO hardware timer only.
- Zero-cross: TIM3_CH1 input capture on a separate timer.
- Test trigger: hardware timer state transition.
- Trip-event timestamp: separate timer capture / hardware event index.
- Pi packet arrival time is never used as a sample timestamp.

## 6.5 Why the high-speed recorder remains separate

40 kS/s is suitable for the prototype's 50/60 Hz R/X characterization and system demonstration.

High-energy arc/transient analysis belongs to the future high-speed recorder layer, such as the B9 reference architecture. It is not falsely implemented by the F446 ADC.

---

# 7. R + XL MODULE — ENGINEERINGALLY CORRECTED

## 7.1 Operating rule

**Never change R/L configuration while the source is energized.**

Selection sequence:

```text
TEST COMPLETE / SOURCE OFF
        ↓
SOURCE_OFF_FB = TRUE
        ↓
OPEN previous R/L relays
        ↓
WAIT relay settle
        ↓
VERIFY contacts / bitmap
        ↓
CLOSE new R/L relays
        ↓
VERIFY selected state
        ↓
ARM
```

## 7.2 R-bank

Prototype resistance set:

- 0.10 Ω
- 0.22 Ω
- 0.47 Ω
- 1.00 Ω

Additional 1 Ω power resistors provide safe-series ballast combinations for the 18 V / 5 A source.

## 7.3 L-bank

Prototype L is a mechanically braced air-core reactor.

**No nominal inductance value is treated as truth until measured.**

For every installed reactor record:

- winding resistance;
- inductance at 50 Hz;
- inductance at 60 Hz;
- temperature after a defined excitation window;
- physical identification;
- measured uncertainty.

## 7.4 Complete-path impedance

`Z_total = Z_source + Z_transformer + Z_wiring + Z_switching + Z_R + Z_L + Z_fixture`

The report must distinguish:

- component nominal values;
- measured values;
- model values;
- calibrated complete-path values.

## 7.5 PF and phase

At 50/60 Hz:

`Z = Vrms / Irms`

`R = P / Irms²`

`X = sqrt(Z² − R²)`

`PF = P / (Vrms × Irms)`

`L = X / (2πf)`

These values are only reported as **valid** when channel calibration and phase alignment pass.

---

# 8. MEASUREMENT QUALITY — NEW ACCEPTANCE TARGETS

These are **project engineering targets**, not IEC normative limits.

| Metric | Target |
|---|---:|
| Current amplitude error after calibration | ≤2 % in prototype operating range |
| Voltage amplitude error after calibration | ≤2 % |
| 50/60 Hz phase error | ≤1° |
| PF absolute error | ≤0.02 on validated calibration loads |
| R error | ≤5 % on validated R loads |
| X/L error | ≤5 % on validated L loads |
| Event timestamp resolution | 1 µs or better in firmware timer domain |
| Sample interval error | ≤0.1 % target after clock verification |
| ADC overrun | 0 tolerated in accepted run |
| Raw-data loss | 0 samples in accepted run |
| CRC/data-integrity failure | must be detected and mark record INVALID |
| 10-shot repeatability of same calibration load | coefficient of variation ≤1 % target |
| Saturation/invalid measurement | never converted into PASS |

---

# 9. CALIBRATION — CLOSED LOOP

## 9.1 Calibration levels

### C0 — electrical identity

Verify pin continuity, connector IDs, relay bitmap and source interface.

### C1 — sensor chain

Use known low-energy current and voltage references.

Record:

- as-found;
- adjusted;
- residual;
- instrument ID;
- date;
- firmware hash;
- configuration hash.

### C2 — phase calibration

Use known resistive and R-L reference loads.

Measure phase residual at 50 Hz and 60 Hz.

### C3 — complete-path calibration

Characterize source + wiring + R/L network + DUT fixture as a single path.

### C4 — repeatability

At least 10 identical runs for an accepted configuration.

## 9.2 Golden Twin

```text
Known model
    │
    ├──── predicted V/I/PF/R/X
    │
    ▼
Measured RAW waveform
    │
    ▼
Reconstructed metrics
    │
    ▼
Residual + uncertainty
```

The test result is `VALID` only when residuals are within the project calibration envelope.

---

# 10. SAFETY ARCHITECTURE — SIX FUNCTIONS

## SF1 — emergency stop

E-stop removes the independent source permit.

## SF2 — guard/door interlock

Opening the guard prevents ARM and removes permit as required by the prototype safety concept.

## SF3 — independent overcurrent latch

`shunt → comparator → latch → TIM1_BKIN / permit inhibit`

The MCU reports the event but does not own the primary fault latch.

## SF4 — thermal protection

NTC inputs supervise transformer, switching and resistor/reactor thermal state. Thermal fault prevents re-arm.

## SF5 — heartbeat / watchdog

STM32 heartbeat drives a hardware monostable path. Loss of heartbeat removes the energy permit.

## SF6 — source-off feedback

A source contactor auxiliary contact is read back. R/L relays cannot be selected unless source-off evidence is true.

---

# 11. SAFETY FAULT-INJECTION MATRIX

| Fault injected | Expected result | Acceptance |
|---|---|---|
| Pi power removed | No new test; source remains OFF | PASS/FAIL observed physically |
| UART cable removed | commands rejected / source remains OFF | PASS |
| STM32 reset | outputs return safe; no automatic re-arm | PASS |
| Heartbeat stopped | permit removed | PASS |
| E-stop opened | permit removed | PASS |
| Guard opened | ARM blocked | PASS |
| Overcurrent comparator forced | latch + inhibit | PASS |
| Thermal threshold forced | ARM blocked / shutdown path | PASS |
| Welded/closed-feedback abnormal state | re-arm blocked | PASS |
| CRC-corrupted command | command rejected | PASS |
| Stale session command | command rejected | PASS |
| ADC saturation | result INVALID; no PASS | PASS |
| DMA overrun | result INVALID; no PASS | PASS |

No automatic reset of a safety latch is allowed.

---

# 12. SAFETY CLAIM CONTROL

The system **does not claim SIL-3, PL d, PL e or any certified safety level** merely because the architecture contains E-stop, watchdog and hardware trips.

The production safety claim requires a formal risk assessment and safety lifecycle. ISO 13849-1:2023 provides the methodology for safety-related parts of control systems, including software. IEC 60204-1:2016+A1:2021 covers electrical equipment of machinery and includes emergency-stop and control-circuit requirements.

For SIH, the correct statement is:

> **“Independently structured safety functions with planned fault-injection verification; certification level remains subject to formal risk assessment and validation.”**

---

# 13. SOFTWARE — HARD BOUNDARIES

## Pi

Owns:

- local HMI;
- profile authoring;
- sequencing requests;
- result display;
- RAW storage;
- analytics;
- SQLite metadata;
- reports;
- audit.

Does not own:

- primary sample clock;
- primary emergency stop;
- primary overcurrent latch;
- safety-latch clearing;
- live R/L switching.

## STM32

Owns:

- deterministic timing;
- ADC/DMA;
- input capture;
- hardware-bound limits;
- watchdog;
- local state machine;
- source-permit request;
- R/L selection commands under source-off proof;
- record integrity.

## Safety hardware

Owns:

- immediate permit removal;
- hardware overcurrent trip;
- heartbeat loss response;
- guard/E-stop permission.

---

# 14. FINAL STATE MACHINE

```text
BOOT_SAFE
   ↓
SELF_TEST
   ↓
DISARMED_SAFE
   ↓
PRECHECK
   ├── profile valid
   ├── calibration valid
   ├── source OFF
   ├── safety PASS
   ├── thermal PASS
   └── communication session valid
   ↓
ARMING
   ↓
SOURCE_READY
   ↓
R/L_CONFIG_READY
   ↓
ARMED_PRETRIGGER
   ↓
TEST_ACTIVE
   ├──────── normal end ─────────┐
   │                             ▼
   │                      POSTTRIGGER_CAPTURE
   │                             ↓
   │                         SHUTDOWN
   │                             ↓
   │                       SOURCE_OFF_VERIFY
   │                             ↓
   │                      DATA_VALIDATION
   │                       ┌─────┴─────┐
   │                     VALID       INVALID
   │                       │             │
   │                    RESULT        FAULT
   │                       │             │
   └───────────────────────┴───────► SAFE_LOCKOUT
```

`FAIL` and `UNKNOWN` never become `PASS`.

No reboot automatically restarts a test.

---

# 15. COMMUNICATION PROTOCOL — FINAL

```text
SYNC | VERSION | SESSION_ID | SEQ | CMD | LENGTH | PAYLOAD | CRC32C
```

Rules:

1. commands are requests, not direct actuator writes;
2. invalid CRC → reject;
3. wrong session → reject;
4. repeated sequence → idempotent handling;
5. timeout → safe communication state;
6. stale profile/config hash → ARM blocked;
7. safety state is local to STM32/hardware;
8. Pi cannot remotely clear a latched hardware safety fault.

---

# 16. DATA INTEGRITY — 10/10 EVIDENCE MODEL

Every test record stores:

- test ID;
- DUT profile;
- DUT identification;
- source adapter ID;
- R/L bitmap;
- measured R/X/PF;
- calibration ID;
- firmware hash;
- configuration hash;
- raw ADC codes;
- timestamps/indexes;
- CRC;
- overrun/gap flags;
- fault reason;
- result validity;
- algorithm version.

Storage hierarchy:

```text
RAW  →  PROCESSED  →  RESULT  →  REPORT
 |          |           |          |
immutable  derived    decision   human output
```

The report must be regenerable from RAW + metadata.

---

# 17. VALIDATION LEVELS — THE MISSING JUDGE-PROOF LADDER

## Level 0 — software simulation

Prove:

- state transitions;
- CRC rejection;
- saturation handling;
- timing arithmetic;
- R/L calculations;
- fault states.

## Level 1 — signal-only DAQ

Prove:

- ADC sampling;
- scale/offset;
- DMA;
- ring buffer;
- timestamps;
- CRC;
- report reconstruction.

## Level 2 — bounded AC source

Use the owned 18 V / 5 A isolated transformer with controlled source adjustment and external ballast.

Prove:

- V/I measurement;
- R/L characterization;
- phase/PF;
- relay selection only OFF-state;
- safety chain.

## Level 3 — reduced-current automation demonstrator

Demonstrate automated test sequencing and DUT fixture workflow where the measured source envelope permits it.

No claim of IEC short-circuit capacity.

## Level 4 — IEC-scale integration

External/production source must independently satisfy:

- source prospective current requirement;
- high-energy making device;
- transient recorder;
- containment;
- current/voltage sensor qualification;
- traceable calibration;
- formal safety validation;
- witnessed test procedure.

The digital core is reused; the source adapter is replaced/qualified.

---

# 18. SIH DEMO — 3 MINUTES

## 0:00–0:30 — problem

Show the conventional chain:

`Expensive source → manual impedance setting → separate instruments → manual report`

## 0:30–1:00 — solution

Show:

`Pi → STM32 → independent safety → R/L → isolated V/I → automatic report`

## 1:00–2:10 — live demo

1. Select test profile.
2. Show source OFF.
3. Select R/L profile.
4. ARM.
5. Run bounded AC characterization.
6. Display V, I, R, X, PF, event time.
7. Open guard / inject fault.
8. Show safe shutdown / ARM block.

## 2:10–2:40 — evidence

Show:

- RAW waveform;
- calibrated values;
- 10-shot repeatability;
- uncertainty summary;
- auto-generated report.

## 2:40–3:00 — scale-up

```text
18 V / 5 A prototype
        ↓
same digital core
        ↓
qualified high-current source adapter
        ↓
IEC-scale laboratory integration
```

---

# 19. 10-SHOT EVIDENCE TABLE

Before claiming a mature prototype, execute at least ten repeated measurements of each accepted calibration load.

| Test | V RMS | I RMS | R | X | PF | Phase | Valid |
|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | — | — | — | — | — | — | — |
| 2 | — | — | — | — | — | — | — |
| 3 | — | — | — | — | — | — | — |
| 4 | — | — | — | — | — | — | — |
| 5 | — | — | — | — | — | — | — |
| 6 | — | — | — | — | — | — | — |
| 7 | — | — | — | — | — | — | — |
| 8 | — | — | — | — | — | — | — |
| 9 | — | — | — | — | — | — | — |
| 10 | — | — | — | — | — | — | — |

Calculate mean, standard deviation, maximum residual and coefficient of variation.

No placeholder values are allowed in the final SIH evidence slide.

---

# 20. BOM CORRECTION — 10/10 CORE BUDGET

## Removed from the original baseline

- MOT 800–1200 VA: **−₹400** from the Phase-A core; future-only.
- SSD1306: **−₹180**; browser HMI already exists.
- DS3231: **−₹120**; RTC is not required for prototype reporting.
- extra MOC3052 reserve: **−₹25**.

## Retained

- 2 A Variac: ₹1,800, now paired with the **owned 18 V / 5 A transformer** rather than the MOT.
- isolated USB-UART: ₹350.
- additional control PCB lot: ₹520.

## Added

- second 4-channel opto-isolated relay + ULN2003 module: **₹250 engineering allowance**, used for L-bank / auxiliary selection.

## Revised working total

Previous total: ₹14,994

`14,994 − 400 − 180 − 120 − 25 + 250 = ₹14,519`

### New headroom

**₹481**

No contingency is counted.

Because this second relay price is an engineering allowance derived from the existing relay-module line item, obtain a purchase quote before final procurement and preserve the ₹481 headroom.

---

# 21. PRODUCT / USER VALUE — FIXED

## Primary users

1. MCB manufacturers and R&D engineers.
2. Electrical testing laboratories.
3. Engineering colleges / research groups.
4. Pre-compliance development teams.

## User workflow improvement

```text
OLD
manual source setup
 → manual R/L selection
 → external instruments
 → manual capture
 → manual calculations
 → manual report

NEW
profile
 → safety precheck
 → automatic R/L selection
 → deterministic capture
 → automatic metrics
 → immutable RAW evidence
 → automatic report
```

## Scalable product ladder

```text
Level A — Research demonstrator
Low-energy source + digital core

Level B — Lab characterization platform
Higher-energy source adapter + qualified DAQ

Level C — Industrial IEC test system
Qualified high-current source + containment + accredited validation
```

The software and evidence core remains common.

---

# 22. NOVELTY — FINAL FORM

Do not sell the project as “we made a cheap 10 kA transformer.”

That is not credible.

Sell the innovation as five combined layers:

1. **Source-agnostic architecture** — high-energy source becomes a replaceable adapter.
2. **Measured impedance matrix** — R/L selection is tied to actual measured Z rather than nominal labels.
3. **Independent safety + deterministic control** — convenience software cannot silently own the safety trip.
4. **Evidence-first metrology** — RAW → processed → result with calibration/configuration identity.
5. **Golden-twin validation** — model vs measurement vs repeatability becomes part of the test record.

This is a much stronger SIH innovation story than “AI + robot + sensor” decoration.

---

# 23. JUDGE ATTACK QUESTIONS — ANSWERS READY

### Q1. Where is your 10 kA current?

**Answer:** The ₹15k demonstrator intentionally does not claim 10 kA. It validates the digital core, impedance control, safety and metrology. The production high-current source is a separate qualified source adapter.

### Q2. Then why IEC 60898-1?

**Answer:** IEC 60898-1 defines the end-use testing context. Our prototype is the low-cost automation/control/evidence architecture intended to scale toward that test environment; the IEC-scale source is a separate qualification stage.

### Q3. Why Pi and STM32?

**Answer:** Pi provides local HMI, storage and reports; STM32 provides deterministic timing and acquisition. Neither is allowed to be the sole safety layer.

### Q4. Why not PLC?

**Answer:** The prototype needs deterministic ADC/timer/DMA processing at low cost. A production deployment can add a PLC or safety controller if the safety case requires it without changing the test-data model.

### Q5. What is actually novel?

**Answer:** Source-agnostic control, measured R/L matrix, independent safety, traceable raw-data evidence and golden-twin validation in one modular architecture.

### Q6. Where is your calibration proof?

**Answer:** It is a release gate, not an assumed claim. The project accepts results only after the defined C0–C4 calibration procedure and 10-shot repeatability tests pass.

### Q7. What happens if the Pi crashes?

**Answer:** No new shot can be initiated from the Pi; the STM32/hardware safety state determines the source permit.

### Q8. What happens if the ADC lies?

**Answer:** ADC is not the primary cutoff authority. Saturation, overrun or invalid calibration makes the result INVALID; hardware protection remains independent.

### Q9. Are you claiming SIL-3?

**Answer:** No. We use independent safety functions and fault injection, while a formal production safety level remains a separate risk-assessment and validation activity.

### Q10. Can you scale it?

**Answer:** Yes at the architecture level because the source interface is standardized. The high-energy source, making device, containment and high-speed recorder are replaceable qualification modules.

---

# 24. 10/10 SCORECARD

This is the **design target** after the corrections, not a claim that judges are guaranteed to award these marks.

| SIH dimension | Target | Why |
|---|---:|---|
| Problem fit | 10/10 | Clear industrial pain + bounded demonstrator |
| Novelty | 10/10 | Source-agnostic scalable architecture + evidence engine |
| Complexity | 10/10 | Embedded + metrology + safety + software + impedance |
| Clarity | 10/10 | 3-tier architecture + explicit claims boundary |
| Feasibility | 10/10 | Prototype uses owned bounded source and existing core assets |
| Practicability | 10/10 | Defined workflow and validation gates |
| Sustainability | 10/10 | Modular source adapter and reusable digital core |
| Impact | 10/10 | Lab, R&D, education and future industrial path |
| User experience | 10/10 | Local HMI + automatic report + diagnostics |
| Future progression | 10/10 | Level-0 → Level-4 expansion path |

## Reality rule

A judge can only award the maximum practical score after seeing evidence. Therefore the following evidence gates are mandatory before using the phrase **“10/10-ready”** in a final SIH deck:

- exact F446 firmware build demonstrated;
- 10-shot calibration evidence;
- measured R/L/PF table;
- independent safety fault-injection video;
- RAW-to-report reproducibility demonstration;
- final BOM with actual purchase prices;
- source capability statement printed beside every demo result.

---

# 25. FINAL ARCHITECTURE

```text
                                  OPERATOR
                                     │
                                     ▼
                              LOCAL BROWSER HMI
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                         RASPBERRY PI 3B+                       │
│ Profiles │ Sequencer │ SQLite │ RAW │ Analytics │ Reports     │
│ Audit │ Diagnostics │ Golden Twin                              │
│                                                             │
│ NO primary sample clock │ NO primary safety trip             │
└──────────────────────────────┬──────────────────────────────────┘
                               │ UART1 framed CRC protocol
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                    STM32 NUCLEO-F446RE                         │
│                                                                 │
│ BOOT_SAFE → SELF_TEST → PRECHECK → ARMING → ARMED → TEST      │
│                                                                 │
│ ADC1/ADC2 + DMA │ timer trigger │ input capture │ watchdog      │
│ raw ring │ state machine │ R/L selection │ source interface    │
└───────────────┬───────────────────────┬─────────────────────────┘
                │                       │
                │                       ▼
                │              INDEPENDENT SAFETY
                │             E-stop / Guard / OC /
                │             Thermal / Heartbeat /
                │             Source-off feedback
                │                       │
                │                       ▼
                │                 PERMIT / INHIBIT
                │
                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    PROTOTYPE TEST DOMAIN                       │
│                                                                 │
│ owned 18V/5A isolated transformer                               │
│          │                                                      │
│       2 A Variac                                                 │
│          │                                                      │
│ source switching                                                │
│          │                                                      │
│ R-bank ────────── L-bank                                       │