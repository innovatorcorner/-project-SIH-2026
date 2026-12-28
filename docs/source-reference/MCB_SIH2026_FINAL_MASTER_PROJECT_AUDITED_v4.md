# SIH 2026 — FINAL MASTER PROJECT BLUEPRINT v4.0
## Audited engineering baseline, verification record, release gates, software architecture and UI/Stitch specification

**Project:** Automated High-Current Short-Circuit Test System for IEC 60898-1 MCB research workflow  
**Team:** Wried Wonders  ·  **Team ID:** 161530  ·  **Problem Statement ID:** 26029  
**Review date:** 15 October 2026  
**Target hardware:** Raspberry Pi 3B+, STM32 NUCLEO-F446RE, isolated 18 V / 5 A Phase-A source  
**Release class:** R&D / low-energy demonstration / engineering design candidate  
**Status:** document and numerical-model audit complete; physical release gates remain OPEN.

> **Authority rule.** This file is the proposed single source of truth for the project documentation. It supersedes inconsistent wording in earlier Markdown and the six-slide SIH deck, but it does not make a circuit physically safe or a measurement physically accurate merely by documenting it. The exact approved schematic, component part numbers, firmware source, calibration records and dated bench evidence remain authoritative for physical implementation.

---

## 0. READ THIS FIRST — TRUTH, CAPABILITY AND SCOPE

### 0.1 What Phase-A is

Phase-A is a bounded, low-energy **control, acquisition, impedance-characterization and evidence-workflow demonstrator**. Its objective is to prove a disciplined automation architecture using:

- Raspberry Pi local HMI/API, run coordination, metadata, audit records, artifact storage and reproducible reports;
- STM32F446 deterministic state handling and timer-triggered ADC/DMA acquisition;
- isolated current/voltage analog front ends;
- a configurable low-voltage R/L network with source-off selector interlocking;
- a de-energize-to-permit intent, supervised feedback and explicit fault handling;
- raw-data retention, versioned calibration/configuration and reproducible post-capture analysis.

### 0.2 What Phase-A cannot prove

The described 18 V / 5 A transformer with a mandatory 30 Ω ballast is not a 10 kA prospective short-circuit source. Under the nominal simplified model, the lowest-series-impedance state gives approximately **0.593 A RMS**. Such a current is not sufficient to demonstrate an ordinary MCB's short-circuit breaking capacity and is not a substitute for the prescribed high-current tests. Do not claim that the Phase-A apparatus validates MCB trip curves, Icn/Ics, arc interruption or IEC 60898-1 compliance.

The system must not be described as IEC certified, BIS/NABL accredited, SIL/PL certified, arc-blast contained, 100% safe, tamper-proof, zero-latency, immune to software crashes, or capable of microsecond-transient capture unless separate, appropriate evidence and approvals support that exact claim. A future IEC-scale source/containment adapter is a separately engineered project, not a direct plug-in consequence of this prototype.

### 0.3 Evidence status vocabulary

| Label | Meaning | Permitted evidence |
|---|---|---|
| `CALCULATED` | Arithmetic derived from stated assumptions | Formula, inputs, independent recalculation |
| `SIMULATED` | Result from a stated model or synthetic input | Reproducible code, fixed seed, assumptions and outputs |
| `SOURCE-CLAIMED` | A prior document says a test passed | Source text only; not independently reproduced |
| `SOFTWARE-VERIFIED` | Exact source and environment were available and test ran | Source commit, command, logs, test artifacts |
| `PHYSICALLY-VERIFIED` | Measured on the actual assembled hardware | Dated test record, calibrated instrument, setup, operator and raw evidence |
| `OPEN / BLOCKED` | Essential evidence or design decision is missing | Must not be presented as pass |

### 0.4 Why this document does not claim “100% perfect”

No engineering document can guarantee zero defects. A desk audit can find contradictions, re-run arithmetic and validate a mathematical model; it cannot replace schematic review, component inspection, firmware compilation on the exact source tree, calibration, fault injection or physical commissioning. This master is designed to make every assumption, blocker and acceptance gate visible rather than conceal missing evidence.

---

## 1. AUDIT SCOPE AND SOURCE INVENTORY

### 1.1 Supplied artefacts examined

| Artefact | Role in audit | Outcome |
|---|---|---|
| `FINAL_COMPLETE_RND_BLUEPRINT(3).md` | Main hardware, firmware, acquisition, BOM and commissioning blueprint (1,792 lines) | Audited section-by-section; conflicts and unsupported release claims identified |
| `SIH2026-IDEA-Presentation-Format.pptx (1).pdf` | Six-page project/SIH deck | All six pages rendered and visually inspected; overclaims logged in Section 16 |
| `MCB_SIH2026_MASTER_ARCHITECTURE_UI_STITCH_SPEC_v3.md` | Prior software/HMI research and five Stitch prompts | Reused as subordinate Part II after the engineering truth boundary in this file |
| `MCB_SIH2026_INDUSTRIAL_SOFTWARE_ARCHITECTURE.md` | Software design baseline | Architecture and state-boundary ideas cross-checked |
| `MCB_SIH2026_WEB_HMI_RESEARCH_AND_INTERFACE_SPEC.md` | HMI behavior and interface specification | Cross-checked against route/state/claim rules |
| `MCB_SIH2026_STITCH_PROMPT_PACK.md`, `DESIGN.md`, `MCB_SIH2026_RESEARCH_REGISTER.md` | UI design tokens, generation prompts, research notes | Included/represented in Part II |
| `MCB_SIH2026_HMI_Wireframe.html` | Static interface wireframe | Available as a source artifact; not a substitute for working UI behavior |
| `MCB_SIH2026_*_Package.zip` files | Prior document bundles | ZIP listings contain Markdown/HTML design documents, not the firmware/Python source tree described by the blueprint |

### 1.2 Reproducibility limitation discovered

The provided workspace contains design documents, a static HTML wireframe and a presentation PDF, but **does not contain the actual firmware/Python/frontend source tree, executable simulator package, generated test logs, a commit SHA, toolchain lockfile or signed release bundle**. The GitHub text in the PDF appears as `https://github.com/innovatorcorner-project-SIH-2026`; this URL did not resolve as a repository as provided. The Google Drive links were not accessible to this audit tool. This does not prove that a private or differently linked repository does not exist; it means the prior document's build/test claims could not be independently reproduced from the supplied artefacts.

Consequently:

- the prior blueprint's statements `ALL CORE TESTS PASSED`, `PYTHON PROTOCOL TESTS PASSED`, `FASTAPI SIM INTEGRATION TEST PASSED` and `F446 application syntax PASS against strict fake HAL` are recorded as **SOURCE-CLAIMED**, not newly verified;
- the 5,000-run current-error percentage claimed in the source blueprint was not reproduced because its original simulation code and exact model definition were not supplied;
- the new independent numerical checks recorded in Section 10 were executed separately and are not firmware/physical test evidence.

---

## 2. RED-TEAM FINDINGS — MUST NOT BE HIDDEN

### P0 — blocker before schematic freeze or energization

| ID | Finding | Why it matters | Required disposition |
|---|---|---|---|
| P0-01 | Power-path text and diagrams disagree: some show series R/L, one detailed drawing branches R and L in parallel | Different electrical function and different impedance interpretation | This master chooses a **series R + L target topology**. The actual schematic must be redrawn/reviewed and approved before fabrication or energization. |
| P0-02 | Choke unit is stated as both 2.2 mH and 10 mH in different sections | L, X, expected PF, model table and BOM do not agree | The canonical procurement candidate in this revision is **10 mH per physical choke**, grouped 1/2/4/8. The earlier 2.2 mH line is retired from the intended baseline but not assumed physically false; confirm the exact part number before purchase. Any 2.2 mH hardware requires a versioned config change and a complete recalculation/revalidation. |
| P0-03 | “DUT voltage” label conflicts with the voltage boundary needed to calculate selected-network impedance | `V/I` only represents the impedance enclosed by the exact sense terminals | The primary voltage channel is defined here as **`V_RL` across the complete selectable series R/L module**, excluding the ballast and DUT. If DUT-terminal voltage is also required, add a second isolated channel; do not relabel one boundary as another. |
| P0-04 | Selector coil interlock is described as K4 energized while source-present, opening K4 NC; detector/coil/power failure can therefore restore selector-coil power | The described failure direction is not a proven fail-safe “source-off permit” | Do **not** use the present source-present/NC concept as an approved safety interlock. Replace it with a supervised, de-energize-to-inhibit **positive source-off permission**: selector power is available only when source-off is affirmatively and freshly proven; unknown, sensor failure or loss of interlock power must inhibit selection. A silent H11AA1 by itself cannot distinguish “source off” from “sensor failed open”; add self-diagnostics/proof logic or a suitably supervised voltage-monitoring arrangement. Physical safety review is still required. |
| P0-05 | K0 MCU-permit NO contact exists in the safety drawing but K0 is absent from the BOM | The shown contactor coil chain cannot be built as documented without a defined component or an approved alternate circuit | Add a correctly rated 24 V interposing/permit relay K0 (or formally redraw and review an alternate driver circuit). Exact coil/contact ratings and driver wiring remain to be specified; the cost is currently unpriced. |
| P0-06 | BOM total and row numbering do not reconcile | Budget feasibility is not verified; row 3 is missing | The visible priced rows total **₹12,473**, while the document states ₹14,069; difference **₹1,596** is unexplained. Row `#3` is not described. Do not infer what it was. Add the real row and K0, obtain actual quotations and recompute the total before asserting the ₹15,000 ceiling is met. |
| P0-07 | Voltage AFE values differ between BOM and circuit narrative | Ratio is nearly the same, but impedance, loading, filtering and exact procurement differ | The intended divider for this revision is **100 kΩ / 2.00 kΩ, 0.1% class**. Update BOM, schematic and calibration constants to match the built circuit. Do not mix `4.995 kΩ / 100 Ω` values into this build without an explicit revision. |
| P0-08 | Code/test claims cannot be reproduced from the supplied files | A document saying “pass” is not executable evidence | Obtain the exact software repository, commit, dependencies, build commands and logs before carrying any claimed host/core test into a verified release record. |

### P1 — blocker before a result can be called physically valid

| ID | Finding | Required action |
|---|---|---|
| P1-01 | The voltage divider and shunt measurement front ends have no physical calibration record | Calibrate gain, offset, phase delay, frequency response, isolation behavior and saturation margins against reference instruments |
| P1-02 | Only fundamental-phasor math is described, but PF is not distinguished from true power factor | Report `PF_true = P/(V_RMS I_RMS)` separately from fundamental displacement PF `DPF = cos(phi_1)` |
| P1-03 | Two ranks in one ADC sequence are not simultaneous with each other, even though ADC1/ADC2 pairs are simultaneous within a rank | Document and compensate/validate the approximately 4.27 µs rank-to-rank V/I skew and channel-filter phase delays |
| P1-04 | “Precision starts at two chokes” is stated without an uncertainty-based criterion | Classify each bitmap using measured uncertainty, reference residual, repeatability, X signal-to-noise and phase uncertainty; choke count alone cannot award precision status |
| P1-05 | A 40 kS/s stream has 25 µs sample spacing; it cannot substantiate “zero latency” or general microsecond-transient capture | Describe it as 40 kS/s acquisition; measure front-end bandwidth and cutoff response. Higher-speed transient capture needs a separately designed acquisition mode |
| P1-06 | A 30 Ω ballast does not provide a universally proven hard current limit; transformer nameplate/current rating is not a regulated current limit | Measure unloaded and loaded secondary voltage, actual ballast resistance, source impedance, waveform and peak current. Validate worst-case current and fault response before energization |
| P1-07 | The proposed 100 ms active + 50 ms post-trigger window leaves only 54.8 ms of pre-event history in a 204.8 ms ring | Confirm that at least 50 ms pre-trigger is sufficient; otherwise increase the buffer and re-budget DMA memory |
| P1-08 | The overcurrent comparator/latch has no reviewed numerical threshold, tolerance budget or response-time record | Derive the comparator threshold from measured normal peak current, component limits and response-time requirement; document threshold and measured trip time before use |

---

## 3. CANONICAL PHASE-A DESIGN DECISIONS

These decisions remove contradictory document language. A decision marked *target* is not yet a physically verified circuit fact.

| Topic | Canonical target in v4.0 | Evidence still required |
|---|---|---|
| Scope | 18 V-class bounded low-energy automation/metrology demonstrator | Confirm transformer output and actual circuit envelope |
| R/L topology | Series selectable R and L in the same current path | Approved schematic, relay contact truth table, continuity checks |
| R matrix | Four binary-weighted resistor modules: 10, 20, 40, 80 Ω; selectable total 0–150 Ω in 10 Ω steps | Relay insert/bypass topology and resistor thermal/voltage ratings |
| L matrix | Fifteen identical nominal 10 mH choke sections, grouped 1/2/4/8 units; selectable total 0–150 mH in 10 mH steps | Exact purchased part numbers; L(f, I, T), DCR, saturation and temperature measurement |
| Zero selection state | A defined, continuous **bypass** route through each unselected R/L module; no state may accidentally open the series path | Schematic and all 256 selector-state continuity tests |
| Fixed ballast | 30 Ω / 100 W always in Phase-A series path and cannot be bypassed by selector logic | Schematic review, resistor part/thermal mounting, wiring proof and fault review |
| Shunt | 20 mΩ, four-terminal Kelvin, 5 W prototype range | Actual resistance, temperature coefficient, wiring and calibration |
| Current AFE | AMC1301, differential output reconstructed as OUTP − OUTN | Exact gain/offset/phase calibration with ADC path |
| Voltage AFE | AMC1311, AC-coupled and biased near 1.000 V; divider target 100 kΩ / 2 kΩ | Exact schematic, source impedances, loaded response, phase calibration and physical headroom tests |
| Main current path voltage sense | `V_RL` across selectable R+L network only | Physical tap locations and documented sense-point ID |
| Selector permit | Positive, supervised source-off permission; any unknown/fault removes coil power | Safety review and fault-injection tests; current K4 source-present NC design is not approved as fail-safe |
| Source permit | Hardwired series chain including E-stop, guard, thermal, healthy heartbeat, healthy hardware OC permit and K0 MCU-permit contact controlling K1 | Approved schematic, exact components, contact ratings and measured response times |
| DAQ | STM32 timer-triggered dual-ADC regular-simultaneous DMA mode; nominal 40 kS/s frames | Exact source, clock register configuration, target build and on-board timing check |
| Buffer | 8,192 frames × 8 bytes = 65,536 bytes = 64 KiB, 204.8 ms at 40 kS/s | Hardware DMA sequence/count and wrap/stop verification |
| Protocol | COBS framing + CRC-32C + version/session/sequence/length; one command owner | Actual host/firmware code, shared vectors, fuzz/lost-ACK tests |
| Raw integrity | SHA-256 manifest for artifact comparison and provenance—not tamper-proof storage | Stable storage, atomic finalization, integrity test and backup/restore |
| Results | Separate data-quality validity from provenance/verification level | Schema and report-template tests |
| UI | Local-first, simulation-first, no cloud ARM/TEST; UI is not a safety controller | Working browser/API tests and server-side authorization |

---

## 4. SYSTEM ARCHITECTURE AND AUTHORITY BOUNDARY

```text
OPERATOR
  │
  ▼
Local browser HMI (React + TypeScript; view/request only)
  │ HTTPS/HTTP on restricted local interface
  ▼
Raspberry Pi 3B+ — FastAPI / run coordinator / profile revisions
  ├── SQLite metadata + append-oriented audit records
  ├── immutable raw artifact store (filesystem)
  ├── offline analyzer + report renderer
  └── single DeviceActor ── isolated USB-UART, 1 Mbps ── STM32F446
                                                           ├── state machine
                                                           ├── timer / ADC / DMA / raw ring
                                                           ├── feedback validation
                                                           └── source permit request

Independent physical domain (authority to remove permit):
E-stop NC ─ guard NC ─ thermal NC ─ K2 healthy contact ─ K3 healthy contact
          ─ K0 MCU-permit contact ─ K1 primary-source contactor coil

Separately supervised selector permission:
K1 auxiliary + monitored secondary-voltage proof + detector diagnostics
          ─ positive source-off permission ─ selector-coil supply

18 V isolated secondary → secondary fuse → fixed 30 Ω ballast
    → selectable R insert/bypass module → selectable L insert/bypass module
    → DUT fixture → 20 mΩ Kelvin shunt → return

V_RL isolated voltage input measures across the selectable R+L module.
```

### 4.1 Authority hierarchy

1. **Independent hardware** removes the source permit on E-stop, guard, thermal, hardware OC, permit-chain loss or other defined physical fault.
2. **STM32** controls legal device state transitions, validates feedback and owns the sample clock; it may request the permit but cannot bypass the independent series chain.
3. **Pi backend** coordinates the workflow, validates profiles/users/commands, collects state and stores evidence; it cannot claim a device transition without feedback.
4. **Browser** displays state and requests actions; its state is never the physical authority.

The hardware chain is an engineering design target, not a certified safety function. No SIL/PL claim is made. The physical circuit must be reviewed for stuck contacts, detector failures, loss of power and common-cause faults.

### 4.2 Mandatory selector design rule

Each R/L bit must choose between **insert component** and a documented **bypass path**. The all-zero bitmap must leave a continuous, current-limited path. The schematic must show exact contact states for relay de-energized, SET coil pulse, RESET coil pulse, power lost, broken feedback wire and welded contact. No UI command is allowed to select/clear bits while source-off has not been freshly and positively established.

### 4.3 MCB test boundary

The DUT fixture may hold a research MCB in the low-voltage loop for continuity/fixture workflow demonstration. Do not represent this as a short-circuit breaking or tripping test. High-current source design, arc containment, source switching, protection coordination and lab qualification are outside this Phase-A release.

---

## 5. ELECTRICAL MODEL — STATED ASSUMPTIONS AND REPRODUCIBLE CALCULATIONS

### 5.1 Nominal series-loop model

For a simplified 50/60 Hz sinusoidal source, use:

- `V_source = 18.0 V RMS` (nominal model input; not the measured transformer output);
- `R_source = 0.35 Ω` (assumed source/transformer model term; not measured);
- `R_ballast = 30 Ω` (must always be in series);
- `R_shunt = 0.020 Ω`;
- `R_trim ∈ {0, 10, 20, …, 150} Ω` from the four binary-weighted modules;
- `L ∈ {0, 10, 20, …, 150} mH` for the target 10 mH-unit design;
- `X_L = 2πfL`;
- `|Z| = sqrt((R_source + R_ballast + R_trim + R_shunt)^2 + X_L^2)`;
- `I_RMS = V_source / |Z|`.

This is a first-order sinusoidal model. It omits measured transformer nonlinearity, actual source impedance, choke DCR/saturation, relay/contact resistance, source frequency/error, analog gain/phase errors and thermal drift. The resulting values are **model outputs**, not a proven physical current envelope.

### 5.2 Nominal and sensitivity results

| Quantity | Independent recomputation | Interpretation |
|---|---:|---|
| Minimum-series-impedance current at 18 V RMS, R=30.37 Ω and L=0 | 0.59269 A RMS | Agrees with the approximate 0.59 A source-document claim under these model assumptions |
| Ballast dissipation at that point | 10.54 W | Does not remove the need for a properly mounted/rated chassis resistor and thermal assessment |
| 20 mΩ shunt drop at 0.59269 A RMS | 11.85 mV RMS | Low burden; measurement resolution/calibration still need verification |
| Shunt dissipation at 0.59269 A RMS | 7.02 mW | Well below the nominal 5 W rating, assuming correct wiring and actual shunt value |
| AMC1301 differential output at nominal current, gain 8.2 | 97.2 mV RMS | Approximate output signal; actual gain/offset and both ADC channels must be calibrated |
| 64 KiB ring duration at 40 kS/s | 204.8 ms | Exact arithmetic for 8,192 frames × 8 bytes |
| 100 ms active + 50 ms post-trigger leaves | 54.8 ms pre-event history | Assuming continuously running 204.8 ms circular buffer and freeze at 150 ms after event start |
| Sample period at 40 kS/s | 25.0 µs | This is not “zero latency” and does not prove microsecond-transient capture |

### 5.3 Defined sensitivity corner (not a physical bound)

An independently calculated scenario used `V_source = +10% (19.8 V RMS)`, `R_ballast = −5% (28.5 Ω)`, `R_source = 0.20 Ω`, `R_shunt = 0.019 Ω`, and no selected R or L. It gives approximately:

- `I_RMS = 0.6894 A`;
- `P_ballast = 13.55 W`;
- `V_shunt = 13.79 mV RMS`;
- `P_shunt = 9.51 mW`;
- `Vdiff_current ≈ 113.1 mV RMS` for a nominal 8.2 V/V gain.

This is a constructed sensitivity scenario. It shows why “below 0.68 A” is not justified from the documented values alone; it is **not** a measured maximum and not a guaranteed current limit. Measure the transformer's actual open-circuit/loaded secondary output and impedance, ballast tolerance, waveform and current before writing a physical ceiling. The transformer’s 5 A rating is not a regulated 5 A current limiter.

### 5.4 Exhaustive selector model

The independent model enumerated all `16 R bitmaps × 16 L bitmaps = 256 states` at 50 Hz and 60 Hz for both conflicting choke assumptions. The canonical 10 mH candidate produces a maximum selectable inductance of 150 mH, so `X_L,max ≈ 47.12 Ω at 50 Hz` and `56.55 Ω at 60 Hz`. The old 2.2 mH assumption would produce 33 mH and `X_L,max ≈ 10.37 Ω at 50 Hz` and `12.44 Ω at 60 Hz`. These are materially different designs; do not mix results from them.

| Choke assumption | Frequency | States evaluated | Max modeled current | Min modeled current | Maximum `X_L` |
|---:|---:|---:|---:|---:|---:|
| 2.2 mH/unit | 50 Hz | 256 | 0.59269 A | 0.09963 A | 10.367 Ω |
| 2.2 mH/unit | 60 Hz | 256 | 0.59269 A | 0.09956 A | 12.441 Ω |
| 10 mH/unit | 50 Hz | 256 | 0.59269 A | 0.09655 A | 47.124 Ω |
| 10 mH/unit | 60 Hz | 256 | 0.59269 A | 0.09522 A | 56.549 Ω |

These extrema refer only to the simplified series model and specified component bitmap sets. They are not calibrated device ratings. A component's printed 10 mH or catalog 1 kHz value is not its final 50/60 Hz value at operating current and temperature.

### 5.5 Independent 5,000-run sensitivity sampling

A new seeded (`26029`) Monte Carlo sensitivity run sampled 5,000 scenarios with source RMS voltage uniformly between 16.2 V and 19.8 V, ballast between 28.5 Ω and 31.5 Ω, source-resistance assumption between 0.20 Ω and 0.50 Ω, and shunt resistance between 19 mΩ and 21 mΩ. The current path was evaluated at the no-added-R/no-added-L state, which maximizes current in this simple series model.

| Statistic | Sampled current |
|---|---:|
| Minimum | 0.50894 A RMS |
| Median | 0.59417 A RMS |
| 95th percentile | 0.65715 A RMS |
| 99th percentile | 0.67279 A RMS |
| Maximum of 5,000 samples | 0.68596 A RMS |

The deterministic defined corner above gives 0.6894 A RMS, which is higher than the maximum observed in the finite random sample. This is exactly why a Monte Carlo maximum is not a hard limit. This run does not validate analog current error, physical accuracy, transformer behavior, fault response or safety.

### 5.6 Choke-state eligibility

Remove the unsupported universal rule “two or more chokes automatically qualify for precision.” A state can be called `PRECISION_ELIGIBLE` only after its measured calibration residual, X signal-to-noise, phase uncertainty, repeatability and thermal/current limits satisfy the accepted uncertainty budget. The one-unit state may begin as diagnostic-only during initial commissioning, but only measured evidence can set the eligibility flag for any bitmap.

---

## 6. HARDWARE DOMAINS AND CIRCUIT DESIGN REQUIREMENTS

### 6.1 Domain separation

- **Digital:** Raspberry Pi 3B+, STM32F446RE, 3.3 V logic, isolated USB-UART.
- **Low-energy source:** 18 V AC transformer secondary, ballast, R/L selection, DUT fixture and current shunt.
- **Isolated AFE:** AMC1301/AMC1311 source-side input domain and isolated 5 V supply; logic-side amplifier outputs go to the STM32 ADC domain.
- **Safety/permit:** 24 V coil/control domain, E-stop/guard/thermal/heartbeat/hardware OC and source/selector permit logic.
- Protective earth bonds enclosure/frame as required; it is not a normal measurement-current return.

Component isolation ratings do not certify the full PCB/system. Creepage/clearance, PCB slots, conductor routing, connectors, enclosure, insulation system and test voltage require separate review against the real operating domains and applicable safety standards.

### 6.2 R and L banks

- R bitmap: bit weights `[10, 20, 40, 80] Ω`; all 16 unique states from 0 to 150 Ω.
- L bitmap: group weights `[1, 2, 4, 8] × 10 mH`; all 16 unique states from 0 to 150 mH.
- The schematic must show a current-carrying bypass for every unselected segment and exact relay contacts for insert/bypass.
- Every choke is measured for 50/60 Hz inductance, DCR, current dependence, temperature rise and saturation. The target current rating and the actual component part number need approval before purchase.
- The selector driver uses one SET and one RESET pulse path per bistable selector; pulse width, coil voltage/current, flyback suppression and expander reset behavior must be defined from the exact relay datasheet.
- GPIO expander readback is supervisory feedback, not physical contact proof unless the feedback comes from the actual relay contacts through a defined, protected interface.

### 6.3 Selector expansion and feedback

Target allocation:

- PB8/PB9 I²C to MCP23017 `0x20` for SET/RESET pulses for the four R and four L selector groups;
- MCP23017 `0x21` GPA0–GPA3 for actual R-group feedback and GPA4–GPA7 for actual L-group feedback;
- K4/source-off permit physically removes selector-coil power unless the independent source-off permission is affirmatively healthy.

The schematic still has to define the other expander GPIO pins, input pull direction, input voltage levels, power-on state, reset state, bus pull-ups, device addresses, coil driver isolation, pulse cancellation behavior and whether any expander fault can cause an unintended state. An MCP23017 output state alone must not be treated as proof that a mechanical relay contact moved.

### 6.4 Safety/permit circuit target

```text
+24 V permit domain
  → E-stop NC
  → guard NC
  → thermal NC
  → K2 normally-open contact (closed only while external heartbeat relay is healthy)
  → K3 normally-open contact (closed only while independent OC latch is healthy)
  → K0 normally-open MCU-permit interposing contact
  → K1 24 V coil

K1 primary contacts control transformer primary power.
Source-off/selector permission is a distinct supervised path:
K1 auxiliary feedback + monitored secondary-voltage status + detector self-test
  → positive source-off permission relay/logic
  → normally-open selector-coil supply contact
```

The existing source-present relay description must not be copied forward as “physically impossible to hot-switch”. To earn that wording, the revised circuit must fail to selector-enabled on loss of any required safety supply, sensor wire open/short, detector failure, relay-coil failure, stuck/welded contact, I²C expander lock-up, STM32 reset and disagreement between source-present and K1 auxiliary feedback. Until this is proven, the hardware is “interlock design intent; physical verification OPEN.”

### 6.5 External heartbeat and OC latch

- PB15 feeds the external 74HC123 heartbeat/watchdog stage; PC0 reads back an auxiliary contact of K2. The heartbeat should be advanced by a monitored main-loop path only after mandatory checks complete, not toggled by an ISR that could continue while application logic is deadlocked.
- The LM311 + 74HC74 OC latch is intended to be independent of the firmware ADC path. K3 should be energized only in the healthy state and de-energized on fault or loss of safety supply.
- The actual OC threshold must distinguish normal waveform peak from fault, accounting for `I_RMS` versus instantaneous/peak current, component tolerance, source amplitude, comparator offset, shunt/AFe gain, propagation delay and contactor release time. The source material does not provide enough threshold or timing values to claim a demonstrated OC cutoff.
- A transformer-primary contactor is not an instantaneous semiconductor disconnect. Measure total time from detected fault to source voltage/current decay; do not claim a response time before measuring it.

---

## 7. STM32F446RE PIN MAP AND ACQUISITION CONTRACT

### 7.1 Proposed pin map

| MCU pin | Function | Direction/peripheral | Required physical check |
|---|---|---|---|
| PA0 | Current OUTP | ADC1 input, channel 0 | ADC range/filter/common-mode |
| PA1 | Current OUTN | ADC2 input, channel 1 | ADC range/filter/common-mode |
| PA4 | Voltage OUTP | ADC1 input, channel 4 | ADC range/filter/common-mode |
| PB0 | Voltage OUTN | ADC2 input, channel 8 | ADC range/filter/common-mode |
| PC1 | Thermal ADC | ADC3 input | divider/open-short diagnostic |
| PB4 | H11AA1 zero-cross/event | TIM3_CH1 input | edge polarity, pulse width, isolation |
| PA8 | scope/event marker | GPIO output | non-safety diagnostic only |
| PB12 | hardware OC status / TIM1_BKIN observation | input/BKIN configuration to verify | Must not be the only physical cutoff path |
| PA9/PA10 | isolated UART TX/RX | USART1 | baud, isolation and stable device identity |
| PC5 | MCU permit request | GPIO to K0 driver | default low, reset state and driver polarity |
| PC0 | K2 heartbeat relay feedback | GPIO input | actual auxiliary contact state |
| PB5 | source-present feedback | GPIO input | detector fault and stale-state behavior |
| PB10 | K1 auxiliary feedback | GPIO input | contact truth table and stuck-contact diagnostics |
| PC11 | guard status | GPIO input | actual NC/aux contact status |
| PB14 | E-stop status | GPIO input | actual NC/aux contact status |
| PC10 | thermal permit | GPIO input | physical NC/comparator relationship |
| PB13 | OC latch status | GPIO input | fail state and latch reset policy |
| PB15 | external heartbeat output | GPIO output | watchdog window and no-ISR-only feeding |
| PC12 | fault annunciator | GPIO output | never relied on as a safety output |
| PB8/PB9 | I²C SCL/SDA | I²C for MCP23017 | pull-ups, expander reset, fault behavior |
| PA13/PA14 | SWDIO/SWCLK | debug | preserve SWD/debug access |

PC6/PC7/PC8/PC9 and PB1/PB2/PC3/PC4 were formerly mentioned as direct selector GPIOs; the target architecture removes that direct ownership in favor of MCP23017. Keep these pins reserved unless the approved revision explicitly changes them. Verify every mapping against the exact NUCLEO-F446RE board revision, schematic, solder bridges and alternate-function tables before wiring.

### 7.2 Clock and timer configuration

Target clock model:

```text
HSE bypass clock = 8 MHz (from ST-LINK MCO only if the actual board revision/routing/power configuration supports it)
PLLM = 8, PLLN = 360, PLLP = 2 → SYSCLK = 180 MHz
APB1 prescaler = 4 → PCLK1 = 45 MHz; TIM2 clock = 90 MHz
TIM2 PSC = 0, ARR = 2249 → 90 MHz / 2250 = 40,000 Hz update trigger
Sample period = 25 µs
```

The clock arithmetic is correct under these register and board assumptions. `180 MHz` also requires the appropriate voltage scaling, flash latency and overdrive setup in the target startup code. Confirm the exact board version (including HSE bypass/MCO configuration) and whether ST-LINK MCO is present in the intended powered installation. If the firmware uses HSI or another clock tree, recalculate and measure sample timing rather than assuming the 40 kHz result.

### 7.3 ADC/DMA frame contract

Intended configuration:

- ADC1 ranks: current P on channel 0, voltage P on channel 4.
- ADC2 ranks: current N on channel 1, voltage N on channel 8.
- dual regular simultaneous mode, 12-bit conversion, DMA mode 2, circular transfer;
- one conversion-pair result is stored in a 32-bit word with ADC2 in the upper half-word and ADC1 in the lower half-word;
- two rank-pair words form one 8-byte logical frame.

```text
Frame (8 bytes)
  uint32 word 0: [ADC2 current-N code:16][ADC1 current-P code:16]
  uint32 word 1: [ADC2 voltage-N code:16][ADC1 voltage-P code:16]
```

A DMA buffer for 8,192 frames is 16,384 `uint32_t` words = 65,536 bytes. It wraps every 204.8 ms. HT/TC interrupts, NDTR/head-index capture and freeze must preserve pair/frame alignment; a partial final pair is an invalid capture.

The sampled pairs are simultaneous **within each ADC rank**. The voltage rank follows the current rank. With 22.5 MHz ADC clock and 84 sample cycles, a simplified 12-bit conversion estimate is `(84 + 12)/22.5 MHz ≈ 4.267 µs` per rank, and two ranks take approximately `8.533 µs`, below the 25 µs trigger interval. The V/I rank-to-rank timing offset is approximately 4.267 µs (about 0.077° at 50 Hz or 0.092° at 60 Hz) before analog front-end delay; measure/compensate it in the phasor phase calibration.

This is a timing-feasibility calculation, not a measured DMA run. The final firmware must check ADC/DMA overrun, half/full-transfer cadence, sequence order, alignment, timer clock, capture-stop boundary and recovery after errors on the actual board.

---

## 8. ISOLATED ANALOG FRONT ENDS (AFE)

### 8.1 Current channel — AMC1301 + Kelvin shunt

Target circuit:

```text
20 mΩ 4-terminal Kelvin shunt
  → AMC1301 INP/INN (source-side domain)
  → AMC1301 OUTP / OUTN (logic-side differential output)
  → PA0 / PA1

Vdiff_I = V(OUTP) − V(OUTN)
I = Vdiff_I / (G_I × R_shunt), after calibration of gain, offset and temperature effects
```

The AMC1301 vendor data describes a ±250 mV input range and nominal differential gain 8.2 V/V. At the defined nominal current, the shunt signal is far below that input range, but the end-to-end measurement accuracy is not known until the amplifier, both ADC outputs, analog filters, shunt, wiring and calibration procedure are tested together.

Reading OUTP and OUTN on two independent single-ended ADC inputs and subtracting codes is permitted only if their common-mode range, ADC reference, sampling skew, input impedance and calibration residuals have been demonstrated. Consider a differential-to-single-ended or higher-effective-resolution stage only if measured G4 residuals/repeatability require it; do not add it without a new analog design and BOM revision.

### 8.2 Voltage channel — AMC1311, divider and bias

Canonical target:

```text
V_RL taps across selectable R+L module
  → 100 kΩ / 2.00 kΩ precision divider (target 0.1%)
  → 10 µF AC-coupling capacitor
  → 1.000 V bias node restored by 100 kΩ resistor
  → MCP6002 buffer
  → AMC1311 INP relative to source-side GND1; INN = source-side GND1
  → AMC1311 OUTP / OUTN → PA4 / PB0
```

Nominal attenuation is `2,000/(100,000+2,000) = 0.0196078`, i.e. an inverse scale of 51.0. An 18 V RMS signal upstream of the divider gives about 0.353 V RMS or 0.499 V peak at the AC node before bias. A modeled maximum resistive drop near 14.97 V RMS across the R/L module gives about 0.415 V peak after division. Centered at 1.0 V, this is nominally within the AMC1311 linear input range of −0.1 V to +2 V. Validate transformer overvoltage, resistor ratio, coupling response, op-amp output swing and startup/settling margins before operation.

The alternative `4.995 kΩ / 100 Ω` BOM pair has nearly the same ratio (about 0.098% different in ratio), but it is not the chosen physical BOM for this revision. Its absolute impedance/loading differs; do not treat it as the same build without revising the schematic and checking the complete transfer function.

For a 10 µF coupling capacitor and approximately 100 kΩ bias return, the simple high-pass pole is around 0.16 Hz before detailed source/loading effects; 50/60 Hz amplitude attenuation should be small, but the phase shift and analog filter delays still require calibration. The `1.000 V` reference from a 20 kΩ / 5 kΩ divider and MCP6002 buffer is a nominal circuit target; measure its actual value, noise and startup behavior.

### 8.3 AFE pass criteria

Physical tests must record: gain linearity; offset and drift; 50/60 Hz amplitude/phase error; saturation/headroom; ADC code noise; input bias response; coupling-capacitor settling; analog bandwidth/anti-alias filter; isolation supply behavior; isolation creepage/clearance review; temperature drift; shunt resistance/temperature coefficient; and response to disconnected/open/shorted sensors. No measurement accuracy percentage is valid without these results.

---

## 9. IMPEDANCE AND POWER ANALYSIS — VALID DEFINITIONS

### 9.1 Sense boundary

The primary voltage signal is `V_RL`, measured across the entire selectable series R+L module. The shunt measures the same series current through this module. Therefore the fundamental impedance is:

`Z_RL,1 = V_RL,1 / I_1`

If a fixed fixture/lead/relay baseline is to be subtracted, first measure it with a defined reference connection across the **same sense terminals**. Then `Z_selected = Z_RL,measured − Z_fixture_baseline` using complex phasor subtraction. A baseline measurement from different terminals or a different DUT state is not valid. The exact `sense_point_definition_id` is stored with every run.

### 9.2 Metrics and definitions

- `V_RMS`, `I_RMS`: RMS over a declared analysis window, with saturation/gap checks.
- `V_1`, `I_1`: fundamental phasors calculated at a measured/validated source frequency, not blindly hard-coded to exactly 50 or 60 Hz.
- `Z_1 = V_1 / I_1`, `R_1 = Re(Z_1)`, `X_1 = Im(Z_1)`, `L_1 = X_1/(2πf)`.
- `P = mean(v[n] × i[n])` for samples belonging to the same electrical boundary and appropriately time-aligned.
- `PF_true = P / (V_RMS × I_RMS)`.
- `DPF = cos(angle(V_1) − angle(I_1))`; this is fundamental displacement power factor and must not be relabelled as true PF when waveform distortion matters.
- `I²t = integral i²(t) dt`; use trapezoidal integration of the squared calibrated current samples: `Σ 0.5 × (i[n]² + i[n+1]²) × dt` over the defined interval. Record the exact interval and any uncertain event-boundary/sample timing.
- `I_peak`: maximum calibrated sample magnitude only when acquisition bandwidth and saturation checks support the intended meaning; do not claim it captures unseen faster transients.

### 9.3 Capture-quality rules

`INVALID` or `INCOMPLETE` if any mandatory condition fails: raw transfer incomplete; CRC/hash mismatch; missing or mismatched calibration; DMA overrun/gap; partial-frame capture; ADC saturation; implausible/unknown timing; insufficient source-cycle coverage; low fundamental signal-to-noise; V/I boundary/config mismatch; or missing provenance. A software result must never convert invalid raw data into a passing result.

`RESULT_VALID` in the embedded state machine means only that the defined acquisition and quality rules passed. It does **not** mean IEC conformity, accredited-lab acceptance or a physical safety certification.

---

## 10. INDEPENDENT VERIFICATION LOG — EXECUTED IN THIS AUDIT

These results were freshly calculated from the documented assumptions. They are not claimed to be the original source document's executable test suite.

| Test ID | Method | Result | Limit |
|---|---|---|---|
| V01 | Parse all priced BOM rows in the source document | 40 visible priced rows; sum ₹12,473; stated total ₹14,069; delta ₹1,596; row #3 missing | Arithmetic verified; correct total remains OPEN |
| V02 | Enumerate R bitmap and L bitmap combinations for two frequencies and both choke assumptions | 256 unique states per model; 1,024 model-state evaluations in total; all modeled currents finite and positive | Only simplified series circuit model; not physical simulation |
| V03 | Recalculate nominal minimum series impedance current | 0.592690 A RMS | Assumes 18 V RMS, 0.35 Ω source, 30 Ω ballast, 20 mΩ shunt, zero selected R/L |
| V04 | Recalculate defined sensitivity-corner current | 0.689439 A RMS | Scenario assumption, not a safety limit; shows 0.68 A is not a robust documented cap |
| V05 | Seeded 5,000 scenario sensitivity sampling (`seed=26029`) | 95th 0.65715 A; 99th 0.67279 A; sampled max 0.68596 A | Finite Monte Carlo maximum is not a hard bound and does not model analog error |
| V06 | Recalculate buffer capacity/time | 8,192 × 8 = 65,536 bytes; 204.8 ms at 40 kS/s | Correct arithmetic; DMA behavior not tested on board |
| V07 | Recalculate timer/ADC timing | 90 MHz / 2250 = 40 kHz; two 96-cycle ranks at 22.5 MHz ≈ 8.533 µs, under 25 µs period | Correct under assumed clock tree/ADC timing; not measured on board |
| V08 | Recalculate AFE divider ratios | 100k/2k ratio = 0.0196078; 4.995k/100 ratio ≈ 0.0196271, relative difference ≈ 0.0981% | Ratios nearly equal, but use one exact component pair and calibrate actual transfer |
| V09 | Synthetic coherent fundamental phasor test | 100 generated 50/60 Hz RL waveform cases; max relative numerical Z error ≈ 9.81×10⁻¹⁶ in double precision | Tests math implementation only; no ADC quantization, analog noise, phase delay or physical data |
| V10 | Source artifact/release check | No actual firmware/Python source or reproducible test logs in the supplied bundle | Prior software PASS claims not independently reproduced |
| V11 | Visual audit of submitted 6-page PDF | Six pages rendered and inspected; misleading phrases identified in Section 16 | PDF is a presentation artifact, not proof of hardware claims |

### 10.1 What was not run

- No STM32CubeIDE/ARM embedded target build from original source: source tree was not supplied.
- No executable firmware, FastAPI or frontend test suite from the original project: corresponding source files and pinned environment were not supplied.
- No Proteus/SPICE/FEM model: no full schematic/model file was supplied. The independent simulation here is a first-order mathematical model.
- No hardware-in-the-loop, physical ADC/DMA, relay/interlock, calibration, thermal or fault-injection test: actual assembled rig and lab evidence were not available.

---

## 11. SOFTWARE BUILD/TEST BASELINE — WHAT MUST BE DELIVERED

### 11.1 Required repository structure

```text
mcb-sih2026/
├── README.md / ARCHITECTURE.md / SAFETY_BOUNDARY.md / SECURITY.md
├── frontend/                 # React + TypeScript + Vite; pinned npm lockfile
├── backend/mcb_app/
│   ├── api/ services/ domain/ device/ analysis/ persistence/ artifacts/ reports/
│   ├── one DeviceActor owning serial; simulator cannot access physical outputs
│   └── migrations/ schemas/ typed API contracts
├── firmware/
│   ├── include/ src/ target/ linker/ build files
│   └── tests/                 # C host/core tests and target-specific tests
├── shared/
│   ├── protocol/ schemas/ test_vectors/
├── sim/
│   ├── synthetic_waveforms.py fault_scenarios.py golden_captures/
├── tests/
│   ├── unit/ integration/ api/ analysis_golden/ fault_injection/ hardware_in_loop/
└── deploy/
    ├── systemd/ udev/ config.example.toml backup_restore.md
```

Keep runtime data, real captures, secrets, operator credentials, real calibration records and private keys out of source control. Every release should publish commit SHA, source archive hash, build commands, exact compiler/HAL/library versions, build logs, test results and firmware binary hash.

### 11.2 Responsibilities

| Layer | Owns | Does not own |
|---|---|---|
| Browser | Display, profile editing, review/confirmation and result view | Serial port, physical safety or authoritative device state |
| FastAPI | Input validation, authorization, run coordination, metadata/audit, file/API service | Sample clock or hardwired cutoff |
| Run coordinator | Legal command order, one-active-run lock, deadlines, result reconciliation | Pretending that an ACK proves a physical contact moved |
| DeviceActor | Exclusive UART access, frame parse/sequence/session, bounded command queue | Measurement math or web logic |
| Simulator | Deterministic fake feedback/data and fault scenarios | Physical relay access or `PHYSICAL_VALID` results |
| STM32 | Deterministic states, timer/ADC/DMA, raw ring, local validation and device feedback | Formal certification or dependence on Pi scheduling for sampling |
| Independent safety domain | Physical permit chain and selector lockout | Cloud/web dependency |
| Analyzer | Frozen RAW + exact calibration/config + versioned algorithm → metrics and quality report | Editing the original raw data or clearing invalidity flags |
| SQLite + file store | Metadata, revisions, audit, raw indexes and report provenance | “Immutable” against an administrator with filesystem access |

### 11.3 Required software tests

- protocol COBS/CRC32C known-answer vectors shared between C and Python;
- malformed frame, oversized length, invalid version/type, session mismatch, stale sequence, duplicate command and sequence-wrap tests;
- lost ACK during ARM/TEST must reconcile current state; never blindly retry a non-idempotent command;
- UART disconnect/reconnect, byte truncation, framing delimiter loss, CRC failure and device reboot during a run;
- every invalid/unknown/stale hardware gate blocks ARM/TEST in both backend and firmware;
- simulation data always visibly `SIMULATED`; the simulator adapter has no physical command/relay method;
- capture chunk reordering/duplication/gap/CRC/hash mismatch and partial raw file;
- ADC/DMA overrun, saturated ADC, wrong rank order, odd DMA word head, invalid ring anchor and source-frequency mismatch;
- power loss during capture finalization, disk full, SQLite WAL recovery, backup/restore and partial report writes;
- authorization/CSRF/origin configuration/access-control tests for all state-changing endpoints;
- golden analysis fixtures with known amplitudes, phase, DC offset, harmonic distortion, missing samples and low SNR;
- browser route, keyboard navigation, viewport overflow, non-color-only status, disconnected states and report-mode wording.

---

## 12. COMMUNICATION PROTOCOL — V1 CONTRACT TO FREEZE BEFORE CODE

### 12.1 Frame structure

```text
COBS( encoded raw frame ) + 0x00 delimiter

MAGIC          uint16  0xA5C3
VERSION        uint8   1
TYPE           uint8
FLAGS          uint16
SESSION        uint32
SEQ            uint32
PAYLOAD_LEN    uint16  0..256
PAYLOAD        bytes
CRC32C         uint32  calculated over header + payload (not the delimiter)
```

Use one explicitly documented byte order (recommended little-endian for this MCU protocol), one standard CRC-32C/Castagnoli parameter set, exact COBS decoder behavior, and a shared test-vector file. COBS is framing/byte-stuffing; CRC32C detects accidental corruption. Neither is encryption, authentication, error correction or proof against a malicious sender.

### 12.2 Commands and legacy ambiguity

The earlier command list included combined `SET_RL` and also separate `SET_R` / `SET_L`, which leaves two ways to update state. For a clean v1 contract, use one **bank-specific** R and L command; reserve/reject the legacy combined `SET_RL` ID unless an explicitly versioned compatibility layer is required. Suggested existing IDs retained where possible:

| ID | Command | Key rule |
|---:|---|---|
| 1 | `PING` | Heartbeat/status request; no direct output toggles |
| 2 | `STATUS` | Reports exact state, feedback, counters and freshness |
| 3 | `SET_PROFILE` | Only immutable/versioned validated profile can be selected for a run |
| 5 | `ARM` | Explicit state/feedback/calibration preconditions at host and MCU |
| 6 | `DISARM` | Requests a legal shutdown; does not fake physical source-off |
| 7 | `TEST` | Non-idempotent; unique request/event ID and one-time acceptance semantics |
| 8 | `ABORT` | Software request only; never replaces E-stop/hardwired permit chain |
| 9 | `GET_RAW_META` | Only for frozen capture |
| 10 | `SET_SESSION` | Session bootstrap; all other commands require current session |
| 11 | `GET_RAW_CHUNK` | Frozen capture only; exact offset/index and integrity data |
| 12 | `SET_R` | Source-off confirmed, bitmap 0–15, feedback readback required |
| 13 | `SET_L` | Source-off confirmed, bitmap 0–15, feedback readback required |
| 4 | Reserved/deprecated `SET_RL` | Reject as unsupported in this v1 target unless compatibility explicitly approved |

The final numeric IDs can be changed before firmware exists, but then update one shared protocol source, both implementations, docs and test vectors together. Do not ship two active meanings for the same bit/command.

### 12.3 Transport invariants

- A new session is established explicitly; session mismatch rejects a command.
- Each direction uses a defined sequence rule. Reject duplicates/out-of-order commands; re-bootstrap/reconcile before sequence wrap.
- ACK/NACK includes request ID/sequence, accepted/rejected result, current reported device state and stable error code.
- An ACK confirms command parsing/acceptance only, not mechanical state or source-off; only fresh feedback confirms the latter.
- Bulk capture transfer runs only after source-off and capture freeze, with exact byte count/offset, chunk CRC and final SHA-256 verification.
- A 64 KiB capture at 1 Mbps takes about 0.66 s of raw 8N1 wire time before framing/turnaround overhead; use bounded transfer timeouts and preserve higher priority for status/lease traffic.
- The 1,500 ms host control lease is not an independent safety function. Hardware heartbeat/watchdog timing must be separately designed and measured.
- No remote cloud ARM/TEST/fault-clear/calibration-write path. Local configuration and roles are enforced server-side, not only in UI buttons.

---

## 13. DATA, RAW ARTIFACT AND REPORT SCHEMAS

### 13.1 Immutable per-run evidence snapshot

Every run/result references:

- `run_id`, `capture_id`, event/request UUID and operator/session ID;
- mode/provenance (`SIMULATED` or `PHYSICAL`);
- test profile revision + profile CRC32C;
- hardware config revision and `sense_point_definition_id`;
- R bitmap, L bitmap, component identifiers and measured/calibrated L values;
- calibration ID, instrument IDs, calibration date/status and residual data;
- firmware version/build identity/hash; protocol and schema version;
- analyzer version/hash and exact analysis-window/algorithm parameters;
- raw artifact byte count, capture anchors, raw SHA-256 manifest, chunk integrity status;
- all required quality gate outcomes and source timestamps/freshness;
- result validity (`VALID`, `INVALID`, `INCOMPLETE`) separately from physical-validation level.

### 13.2 Result status model

Do not use one enum to mix evidence validity and certification meaning. Use at least these independent fields:

- `data_quality`: `VALID` / `INVALID` / `INCOMPLETE`;
- `run_mode`: `SIMULATED` / `PHYSICAL`;
- `project_validation_level`: `SIMULATED_ONLY` / `PHYSICAL_NOT_VALIDATED` / `PHYSICAL_PROJECT_GATES_PASSED`;
- `standard_compliance`: `NOT_ASSESSED` unless an independent, authorized compliance workflow is performed; Phase-A must not return `IEC_COMPLIANT`.

### 13.3 Raw metadata / chronology

DMA circular-buffer metadata needs an exact schema with: byte length, word count, frame count, head word, event-start head, event-start timestamp/timer tick, freeze timestamp/tick, active R/L bitmap, feedback snapshot, ADC errors/overrun, trigger/zero-cross edge count, frequency estimate, calibration/config revisions, raw hash and partial-transfer status. Specify index ranges and wrap semantics. `head_word` alone is insufficient without a consistent start/head/freeze model, and the captured head must align to a complete two-word frame.

### 13.4 Storage consistency

- Write raw data to a temporary file, validate expected length/CRC/chunks, `fsync` the file, compute SHA-256, atomically rename to finalized path, and record the artifact metadata in SQLite transactionally.
- Keep run IDs and artifact states such as `CAPTURE_REQUESTED`, `TRANSFER_IN_PROGRESS`, `RAW_FINALIZED`, `ANALYSIS_COMPLETE`, `REPORT_EXPORTED`, `INCOMPLETE` or `CORRUPT`.
- Never edit a raw artifact in place; derived/decimated waveforms are secondary artifacts.
- Choose SQLite WAL/synchronous settings deliberately. Critical evidence metadata should not use `synchronous=OFF`. Test power-loss and restore behavior on the actual Pi microSD; retain WAL state/backup consistently.
- SHA-256 validates equality only when compared with a trusted digest. A hash stored next to a modifiable file is not authentication or tamper-proof storage. If later requirements demand protected provenance, design signing keys and an external/append-only trust anchor as a separate requirement.

---

## 14. CALIBRATION, COMMISSIONING AND PHYSICAL EVIDENCE GATES

### 14.1 Calibration provisioning

ARM must be blocked unless the calibration record is present, valid, matches the physical hardware/AFE revision, is in date per the adopted policy and was provisioned through a controlled local process. Never invent calibration scale/offset values to unblock an experiment. Calibration is tied to the actual shunt, amplifier, divider/bias, ADC reference, filter, wiring/sense-point configuration and instrument set.

### 14.2 Commissioning sequence

**Stage 0 — de-energized inspection**
- inspect enclosure, mains primary wiring, fuse coordination, protective earth, wire sizes, terminations and segregation;
- review the approved schematic and relay truth table; verify 30 Ω ballast cannot be bypassed;
- verify source-off permission defaults inhibited on no power, unknown/stale signal and sensor disagreement;
- verify R/L insert/bypass states and actual contact feedback in all 256 bitmaps using low-energy continuity fixtures, no source energized;
- verify K0 is present and the permit-chain contact labels match the BOM.

**Stage 1 — digital-only**
- build/flash target firmware from pinned source;
- confirm reset defaults, boot-safe behavior, pin map, clock tree and measured timer frequency;
- test UART frame vectors, CRC32C, session/sequence rules and every NACK path;
- verify external heartbeat relay drops if the monitored firmware path stops;
- verify no source-permit energization on reset, disconnect, unknown feedback or unprovisioned calibration.

**Stage 2 — signal-only AFE**
- use safe isolated function-generator/known low-voltage signals and a calibrated reference meter/scope;
- confirm ADC order, common-mode, analog gain, noise, clipping, phase, V/I rank skew and filters;
- inject open, short, missing supply and out-of-range sensor conditions with the power path de-energized.

**Stage 3 — bounded AC source**
- only after Stages 0–2 pass, and under qualified supervision, connect the controlled 18 V secondary through the verified fixed ballast;
- record actual transformer output (no-load/loaded), current, ballast voltage/temperature, shunt voltage and source waveform;
- verify source-off state by both contactor feedback and independently supervised voltage feedback;
- test commanded shutdown and fault-path decay on a scope/recorder; no claim of “instant cutoff” without latency data.

**Stage 4 — R/L characterization**
- calibrate the exact `V_RL` sense boundary against a reference;
- measure every supported bitmap at 50/60 Hz; record R, X, L, DPF/PF_true, uncertainty and thermal effects;
- determine `PRECISION_ELIGIBLE` from measured uncertainty, not just choke count;
- any uncharacterized bitmap returns `UNCHARACTERIZED` or `DIAGNOSTIC_ONLY`, not PASS.

**Stage 5 — repeatability**
- run the declared repeated-capture plan under stable settings with one calibration/config revision;
- compute mean, spread, residuals and uncertainty; freeze the result and raw captures;
- the proposed 10-run test is an internal project gate, not an IEC accuracy requirement.

**Stage 6 — fault injection**
- E-stop/guard open; thermal permit open; external heartbeat stopped; hardware OC latch asserted; K0 permit removed; K1 feedback/source voltage disagreement; source detector disconnected/stuck; K4/selector permit supply loss; relay feedback open/stuck; MCU reset; Pi crash/UART disconnect; DMA overrun/ADC saturation; invalid/missing calibration; corrupted frame/raw chunk; duplicate sequence/lost ACK; disk full/power interruption.
- Verify source permit transitions, selector inhibition, data validity, fault latch and recovery procedure using a written low-energy safe test plan. Do not simulate dangerous high-current faults on this Phase-A fixture.

**Stage 7 — RAW-to-report reproducibility**
- export raw binary + metadata + calibration/config snapshot;
- regenerate metrics/report offline with the recorded algorithm version;
- verify SHA-256 and expected length; confirm identical inputs produce identical metrics within explicit numeric tolerance;
- partial/corrupt raw or mismatched config/calibration must produce `INVALID`/`INCOMPLETE`.

### 14.3 Six physical evidence gates (all currently OPEN)

| Gate | Required evidence to close | Current status |
|---|---|---|
| G1 | Actual NUCLEO-F446RE build and physical execution; measured 40 kS/s timer/ADC/DMA sequence, zero overrun in declared duration, protocol and reset/feedback behavior | **OPEN** |
| G2 | Physical R/X/L/DPF/PF_true characterization for declared states with reference instrument and sense-point ID | **OPEN** |
| G3 | Declared repeated-run study (source blueprint suggests 10 runs) with spread/residual calculations | **OPEN** |
| G4 | Reference calibration residual and uncertainty budget for complete AFE + shunt + ADC path | **OPEN** |
| G5 | Physical low-energy safety/permit/selector fault injection with measured cutoff/decay timing and pass/fail evidence | **OPEN** |
| G6 | Frozen RAW + calibration/config + exact analyzer version reproduce the result/report; partial/corrupt data correctly invalidates | **OPEN** |

Passing G1–G6 means only that the declared **project gates** passed. It does not grant an IEC 60898-1 compliance verdict, accredited-lab approval, SIL/PL certification or authorization to perform a high-current test.

---

## 15. BOM RECONCILIATION AND BUDGET CONTROL

### 15.1 Visible rows from the source BOM

The prices below are copied from the supplied blueprint's priced rows; they are **budgetary/source values, not independently verified quotations**. Divider specification is aligned to the canonical target in this master. Missing source row `#3` is shown as unknown, not invented. `K0` is added because the permit schematic requires it, but exact pricing is pending.

| # | Component | Specification / target | Qty | Source budget ₹ | Status |
|---:|---|---|---:|---:|---|
| 1 | K1 source contactor | 25–32 A, 24 V coil, suitable main/aux contacts | 1 | 600 | Verify inrush/contact ratings and coil |
| 2 | K2 heartbeat relay | 24 V DPDT | 1 | 150 | Exact part/ratings required |
| 3 | **Missing source BOM row** | Description unknown; do not infer | 1? | **TBD** | **OPEN** |
| 4 | E-stop | Mushroom, 2×NC, twist release | 1 | 350 | Verify contacts and mechanical mounting |
| 5 | Guard switch | 1 NO + 1 NC | 1 | 120 | Confirm actual guard interlock arrangement |
| 6 | Thermal monitor | 10 kΩ NTC + LM393 stage | 1 | 120 | Comparator/open-short and trip calibration required |
| 7 | Enclosure | ABS + DIN rail + terminals | 1 | 800 | Safety/heat/segregation review |
| 8 | AMC1301 | Isolated current amplifier | 1 | 700 | Vendor part/package and authentic source |
| 9 | AMC1311 | Isolated voltage amplifier | 1 | 700 | Vendor part/package and authentic source |
| 10 | SOIC-8 adapters | Prototype breakout | 2 | 120 | Layout/isolation distances must be reviewed |
| 11 | 20 mΩ shunt | Four-terminal Kelvin, 5 W | 1 | 220 | Calibrate actual part and wiring |
| 12 | Precision divider | **100 kΩ / 2.00 kΩ, 0.1% target** | 1 lot | 250 | Supersedes conflicting 4.995 kΩ / 100 Ω BOM line; verify thermal/noise and part values |
| 13 | H11AA1 | AC detector/zero-cross optocoupler | 2 | 100 | Input resistor/threshold/diagnostics missing |
| 14 | OC latch | LM311 + 74HC74 + RC | 1 lot | 120 | Threshold/circuit/timing not yet specified |
| 15 | Heartbeat | 74HC123 + driver parts | 1 lot | 60 | Timeout/tolerance analysis needed |
| 16 | Bulk/auxiliary passives | Capacitors, bridge, regulators, ferrites, fuse | 1 lot | 250 | Full part-level list missing |
| 17 | Secondary fuse | 5 A fuse + holder candidate | 1 | 100 | Coordinate with transformer/secondary wiring |
| 18 | R trim bank | 10/20/40/80 Ω, nominal 100 W each | 4 | 800 | Contact bypass and resistor part ratings to verify |
| 19 | R relay driver | Opto-isolated 4-channel + ULN2003 | 1 | 250 | Coil polarity/pulse/suppression details needed |
| 20 | L choke bank | 15 × **10 mH nominal candidate**; DCR/L(f,I,T) measurement required | 15 | 1,600 | Price/current rating not verified; physically characterize |
| 21 | L relay driver | Opto-isolated 4-channel + ULN2003 | 1 | 250 | As above |
| 22 | Fixed ballast | 30 Ω / 100 W aluminum chassis resistor | 1 | 104 | **Price strongly unverified**; thermal mount required |
| 23 | Primary fuse | 1 A time-delay candidate + holder | 1 | 100 | Must be coordinated with transformer nameplate/inrush |
| 24 | Isolated AFE supply | Isolated 12 V → 5 V, 1 W class | 1 | 84 | Isolation/clearance and ripple verify |
| 25 | AFE decoupling | 100 nF + 1 µF class | 1 lot | 20 | Exact layout and values to verify |
| 26 | Wiring/lugs | 1.5–2.5 mm² prototype conductors + ferrules/lugs | 1 lot | 350 | Final current/thermal requirements to determine |
| 27 | DUT mount | Insulated fixture + lever/clamp | 1 | 400 | Mechanical review |
| 28 | DUT samples | Sacrificial research MCBs | 4 | 880 | Not used to claim breaking-capacity test |
| 29 | Control PCB | 2-layer control PCB | 1 lot | 520 | Prototype layout review |
| 30 | Additional PCB | Driver/AFE/support PCB | 1 lot | 520 | Isolation/grounding review |
| 31 | Isolated USB-UART | 3.3 V logic side | 1 | 350 | Verify isolation and baud support |
| 32 | ST-LINK | Programming/debug | 1 | 250 | Confirm already owned vs budgeted |
| 33 | Buzzer | Fault annunciator | 1 | 30 | Not a protective device |
| 34 | Headers/passives/filter | Connector/AFE filter allowance | 1 lot | 350 | Part-level list missing |
| 35 | Guard panel | Transparent polycarbonate local guard | 1 | 400 | Guard design/retention review |
| 36 | K3 OC-permit relay | 24 V coil, healthy NO contact in permit chain | 1 | 80 | Contact ratings/coil polarity required |
| 37 | K4 source-off selector permission relay | Coil/contact configuration to be redesigned fail-safe | 1 | 80 | **Existing design not approved** |
| 38 | Thermal NC switch | 90 °C class, normally closed | 1 | 60 | Verify temperature location and rating |
| 39 | Driver parts | SS8050/2N7002 + flyback diodes + resistors | 1 lot | 80 | Exact schematic/BOM required |
| 40 | MCP6002 | Dual rail-to-rail 1 MHz op-amp | 1 | 95 | Verify exact AFE role and layout |
| 41 | Bias/coupling lot | 20 kΩ + 5 kΩ precision pair + 10 µF film | 1 lot | 60 | Measure 1 V reference and phase response |
| 42 | **K0 MCU-permit interposing relay** | 24 V coil; NO contact in K1 permit loop, driver and feedback as reviewed | 1 | **TBD** | **Required by diagram; absent from original BOM** |

### 15.2 Reconciliation arithmetic

- Sum of all 40 visible priced rows: **₹12,473**.
- Stated source total: **₹14,069**.
- Unexplained delta: **₹1,596**.
- Missing original row number: **#3**; item and price are unknown.
- K0 is additionally required by the drawn coil chain and has no source price.
- Therefore **₹14,069 is not a verified total** and `₹15,000 ceiling met` is not an approved budget conclusion yet.

A current RS India listing for an Arcol HS100 30 Ω / 100 W chassis resistor displayed approximately ₹1,302.93 including GST per unit but with a box quantity of 45 and stock temporarily unavailable ([listing](https://in.rsdelivers.com/product/arcol/hs100-30r-f/arcol-30%CF%89-100w-aluminium-chassis-mount-resistor-f/1623476)). This is not a directly purchaseable one-unit quote and does not establish the only possible market price; it does show the source BOM's ₹104 for this exact class/value must not be treated as vendor-verified. Reprice with a real supplier or approved alternative. Budget status remains **OPEN** until all items, taxes, delivery, MOQ, hardware already owned and K0/row #3 are reconciled.

### 15.3 User-declared owned hardware (cost ₹0 in project budget)

Raspberry Pi 3B+, STM32 NUCLEO-F446RE, Pi PSU, 32 GB endurance microSD, 12 V industrial PSU, 24 V industrial PSU, 18 V / 5 A isolation transformer and workshop/lab tools are listed as owned in the source blueprint. Confirm each item physically, record exact model/nameplate and remove any item from the owned list if not actually available.

---

## 16. SIX-SLIDE PDF CLAIM AUDIT — REQUIRED PRESENTATION CORRECTIONS

The submitted six-page PDF was rendered and inspected. The following statements should be replaced before presenting to judges, mentors or potential lab partners.

| PDF page/claim | Problem | Approved replacement language |
|---|---|---|
| Page 2: “18V prototype safely proves the entire digital control concept” | Overstates evidence and implies verified safety | “Phase-A is designed to demonstrate local control, acquisition and evidence workflow on a bounded low-energy source; physical commissioning and gates remain open.” |
| Page 2: “SHA-256 manifests, guaranteeing tamper-proof IEC certification” | SHA-256 alone is not authentication/tamper-proof storage; Phase-A cannot certify IEC | “SHA-256 manifests support artifact-integrity comparison and provenance. They do not provide authentication or tamper-proof storage, and reports do not certify IEC compliance.” |
| Page 3: “Zero-Latency DAQ” | At 40 kS/s each frame is 25 µs apart; processing, AFE and contactor delays remain | “Target: timer-triggered 40 kS/s acquisition (25 µs sample interval), subject to on-board timing validation.” |
| Page 3: “microsecond spike detection” / “extremely precise spike detection” | 40 kS/s does not substantiate arbitrary microsecond transient capture; no bandwidth/uncertainty evidence | “The 40 kS/s channel is intended for the declared low-frequency waveform/impedance workflow. Fast transient capture would require a separately specified bandwidth and sampling design.” |
| Page 3: “galvanic isolation completely isolates the digital brain from dangerous high-voltage transients” | Device isolation does not certify whole PCB/system | “The design uses isolated AFE devices and an isolated AFE supply; system-level creepage, clearance, transients and safety need design review and testing.” |
| Page 3: “instant hardware lockouts” | No measured response time; original K4 fail-state needs redesign | “A hardwired permit/interlock design is intended to remove the source permit on defined faults; latency and failure modes remain subject to physical validation.” |
| Page 3: “error-free COBS encoding” / “tamper-proof data” | COBS is framing; CRC detects accidental corruption; hashes are not auth | “COBS framing and CRC-32C provide framing and accidental-error detection; SHA-256 helps verify artifact equality against a trusted manifest.” |
| Page 4: “RMS current below safe 0.68 A limit” | 0.68 A is not a proven physical bound; an independently defined +10% voltage/−5% ballast corner calculates to 0.6894 A | “The nominal first-order model gives about 0.593 A RMS. A physical upper bound is not verified; measure the source and actual circuit before energization.” |
| Page 4: “5,000-run model with <0.022% current error” | Original simulation source and method not supplied; percentage could confuse model error with measurement accuracy | Remove unless its model, seed, uncertainty inputs, outputs and independent validation are provided. Our new sensitivity run is not a current-accuracy validation. |
| Page 4: “direct plug-in adapter for future 10 kA sources” | No electrical/protection/mechanical design approval or high-current validation | “The automation architecture is intended to inform a future separately engineered high-current source adapter; no direct plug-in or 10 kA capability is claimed.” |
| Page 5: “guarantees 100% tamper-proof MCB certifications” | False security and certification claim | “Produces traceable engineering data packages with raw artifacts, versioned metadata and integrity checks. Certification requires a qualified test setup and authorized assessment.” |
| Page 5: “removes human operators from dangerous arc-blast radius” | Not supported by the low-energy prototype; future high-current setup not built | “Remote observation/localized operation may reduce operator exposure only after a future high-current installation's risk assessment, containment and control validation.” |
| Page 5: “instant compliance reporting / ready-to-submit IEC compliance documents” | A report is not a certification decision or evidence of a compliant high-current test | “Generates project-format engineering reports and evidence bundles for review; no compliance verdict is produced by Phase-A.” |
| Page 5: “direct plug-in 10kA industrial power source / certified lab compliance” | Future concept incorrectly phrased as proven, and lab accreditation cannot be promised from design | “Future work would require independent high-current source, fixture, containment, safety, calibration and qualified-lab approval.” |
| Page 6: “literature gap eliminated / guaranteed mathematical precision” | Unsupported broad literature claim and unsupported absolute accuracy claim | Present as a project hypothesis/motivation; report the measured uncertainty and repeatability results once available. |
| Page 6: “bypassed CPU entirely / immune to software crashes” | DMA offloads data transfer but CPU still configures/controls state, and failures can still affect the system | “DMA transfers samples without per-sample CPU copying. Independent hardware permits and fault-injection tests are required; software faults are not ruled out.” |
| Page 6: “error-free COBS / tamper-proof compliance reporting” | Incorrect protocol/data-security statements | Use the corrected COBS/CRC/hash wording above. |

### 16.1 Recommended short project statement

> “We separate the low-energy automation/metrology demonstrator from the expensive, hazardous high-current source. Phase-A focuses on deterministic acquisition, impedance configuration, supervised interlocks and reproducible raw-data evidence. A future high-current source adapter is a separate engineering and qualification effort; this prototype does not establish MCB short-circuit breaking capacity or IEC conformity.”

---

## 17. SOURCE-SECTION TRACEABILITY — LINE-BY-LINE DISPOSITION SUMMARY

This matrix maps every major numbered section of `FINAL_COMPLETE_RND_BLUEPRINT(3).md` to the audit action. The canonical specifications above replace conflicting source wording rather than silently preserving it.

| Original section | Subject reviewed | Disposition in this master |
|---|---|---|
| 0 | Executive release position | Keep low-energy vs future-source separation; replace blanket “architecture PASS” with evidence-class distinctions; physical gates remain OPEN |
| 1.1 | Direct low-ohm R-bank overload | Keep mandatory 30 Ω ballast concept; do not call a current ceiling proven until source and ballast are measured |
| 1.2 | Choke assumption | Resolve target to 10 mH/unit for this document; retire 2.2 mH from intended baseline; exact procurement part remains a hard gate |
| 1.3 | Current shunt | Keep 20 mΩ four-terminal shunt as prototype candidate; measurement accuracy remains OPEN |
| 1.4 | Raw ring memory | Arithmetic verified: 8,192 × 8 = 65,536 bytes and 204.8 ms at 40 kS/s |
| 1.5 | F103/F446 mapping | Keep F446 target only; verify real board pins, board revision and alternate functions |
| 1.6 | Differential AFE outputs | Keep P/N sampling and differential reconstruction as target; calibration/ADC timing required |
| 1.7 | AMC1311 bipolar input | Keep AC-coupled/bias concept as target; canonical divider in this master is 100 kΩ/2 kΩ, loaded transfer still needs review |
| 1.8 | Isolated AFE supply | Keep isolated AFE supply requirement; system-level isolation compliance not claimed |
| 1.9 | SIL-3 claim removal | Keep formal SIL/PL certification explicitly NOT CLAIMED |
| 1.10 | Software sequencing fixes | Keep as stated requirements; original source tests not reproduced due missing source tree |
| 2 | System architecture | Keep Pi orchestration + STM32 acquisition + independent hardwired permit; qualify physical authority and evidence boundaries |
| 3 | Domain separation | Keep functional domains; require physical creepage/clearance/grounding review |
| 4 | Prototype power path | Correct to series R/L target; explicitly define relay insert/bypass and continuous all-zero path |
| 5 | Safety/permit logic | Add missing K0; redesign K4 selector permission to fail inhibited on unknown/loss of power; no instantaneous/SIL claim |
| 6 | F446 pin map | Preserve candidate pins; physically verify board/pin mux and all I/O electrical properties |
| 7 | Timer/ADC | Arithmetic passes under stated clock; on-board clock, overdrive, ADC/DMA and rank skew remain G1 work |
| 8 | AFE | Keep component choices as candidates; align divider BOM; calibrate amplitude/phase/noise/headroom |
| 9 | R+XL characterization | Fix sense boundary to V_RL across R/L module; use same terminals for any fixture baseline; eligibility based on measured uncertainty |
| 10 | Metrics | Separate true PF from displacement PF; use documented trapezoidal I²t and declared analysis interval |
| 11 | Raw data | Keep ring size; precisely specify head/start/freeze anchors and frame alignment |
| 12 | State machine | Keep fail-safe state order; `RESULT_VALID` is acquisition/data validity, not standard compliance |
| 13 | Protocol | Retire duplicate active `SET_RL` vs `SET_R`/`SET_L` semantics; define CRC coverage, byte order, chunk protocol and lost-ACK handling |
| 14 | Data schemas | Add explicit mode, quality, calibration/config/sense-point provenance and state timestamps; avoid plausible-looking physical placeholder values |
| 15 | Network | Keep offline-first/export-only cloud; no cloud ARM/TEST/fault clear/calibration writes |
| 16 | Software stack | Keep modular monolith + one DeviceActor + simulator/physical adapters; source tree must be supplied before prior PASS claims can be repeated |
| 17 | BOM | Fix missing #3, total mismatch, divider mismatch and missing K0; quote exact parts and costs |
| 18 | Owned hardware | Treat as user-declared inventory until model/nameplate and physical availability confirmed |
| 19 | Compatibility rules | Keep fuse, contactor, choke and isolation compatibility checks; add selector bypass and fail-state check |
| 20 | Software build/tests | Prior document logs are SOURCE-CLAIMED; reproduce from delivered source/commit/logs before moving to VERIFIED |
| 21 | Calibration provisioning | Keep no-calibration-no-ARM rule; never invent calibration constants |
| 22 | Physical commissioning | Keep staged commissioning; insert revised K4/K0 review and voltage/rank-skew calibration gates |
| 23 | G1–G6 physical evidence | Keep all six gates OPEN until signed/dated physical data exist |
| 24 | Numerical simulation | Do not copy model accuracy percentage without source; include independent model results/assumptions in Section 10 |
| 25 | Software regression claims | Mark as source-claimed until original code/toolchain/logs arrive |
| 25A | Industrial software rules | Keep provenance, CRC/hash semantics and measured timing rules; clarify true PF and V/I rank skew |
| 26 | Judge/SIH positioning | Use corrected short project statement in Section 16.1 |
| 27 | Future IEC-scale source adapter | Retain as reference-only future scope, not a direct adapter/capability claim |
| 28 | Final score | Remove unsupported “10/10 design baseline target met”; use current open evidence status |
| 29 | File manifest | Source file manifest must correspond to an actual delivered repository/artifact; prior document-only ZIP is not a code release |
| 30 | Release boundary | Keep R&D/low-energy boundary; no certification release claim |

---

## 18. RELEASE DECISION AND NEXT GATES

### 18.1 What may be done now

- finish the approved schematic and exact BOM;
- develop the simulator-only frontend/backend workflow;
- implement protocol/core logic on host with test vectors;
- develop synthetic waveforms and analyzer golden tests;
- render/report UI and iterate through the contained Stitch workflow in Part II;
- prepare a low-energy commissioning procedure and calibration plan;
- collect supplier quotes and exact component datasheets.

### 18.2 What must remain disabled

- physical ARM/TEST in production configuration until a documented commissioning authorization;
- relay select/clear whenever source-off permission is unknown/stale/faulted;
- result validity when raw, calibration, config, sense point or timing evidence is missing;
- any `IEC_COMPLIANT`, `10_KA_TESTED`, `SIL_CERTIFIED`, `PL_CERTIFIED`, `TAMPER_PROOF` or `ZERO_LATENCY` output label;
- any cloud-originated source/ARM/TEST/abort/fault-clear/calibration-write command.

### 18.3 Release-gate summary

| Gate | Current status | Documentary release condition |
|---|---|---|
| Circuit/topology freeze | **OPEN** | Approved series-RL schematic + relay truth table + source-off/K4 fail-state review |
| BOM/budget | **OPEN** | Missing row #3 resolved; K0 included; exact current quotes; total ≤ ₹15,000 or approved scope revision |
| Firmware reproducibility | **OPEN** | Actual source repository and commit supplied; target build/test reproducible |
| Software reproducibility | **OPEN** | Exact frontend/backend source and lockfiles; host/API/integration logs reproduced |
| Analog calibration | **OPEN** | Dated gain/offset/phase/residual and uncertainty report |
| Physical operation | **OPEN** | G1–G6 and all safety/commissioning records passed for the defined Phase-A setup |
| IEC/high-current conformity | **NOT CLAIMED** | Out of Phase-A; requires separate engineered high-current test installation and qualified assessment |

---

## 19. RESEARCH AND PRIMARY REFERENCE REGISTER

1. **IEC 60898-1 consolidated edition** — scope/rated short-circuit capacity of applicable household/similar AC circuit-breakers. The published consolidated edition is IEC 60898-1:2015 + AMD1:2019. The low-energy Phase-A source is not a high-current compliance setup. https://webstore.iec.ch/en/publication/66269
2. **Texas Instruments AMC1301 product/datasheet** — ±250 mV input and nominal 8.2 V/V differential gain. https://www.ti.com/product/AMC1301 and https://www.ti.com/lit/ds/symlink/amc1301.pdf
3. **Texas Instruments AMC1311 datasheet** — differential output and linear input range −0.1 V to +2 V. https://www.ti.com/product/AMC1311 and https://www.ti.com/lit/ds/symlink/amc1311.pdf
4. **ST STM32F446 documentation / RM0390** — ADC modes, DMA, timer and MCU configuration. https://www.st.com/en/microcontrollers-microprocessors/stm32f446/documentation.html
5. **ST NUCLEO-F446RE board documentation (UM1724, MB1136 schematic)** — clock input, board revisions, pin mapping and MCO/HSE options. https://www.st.com/en/evaluation-tools/nucleo-f446re.html
6. **NIST SP 800-82 Rev. 3** — final OT-security guidance; supports defense-in-depth and explicit OT operational constraints. https://csrc.nist.gov/pubs/sp/800/82/r3/final
7. **SQLite WAL and PRAGMA documentation** — journaling and power-loss durability tradeoffs. https://www.sqlite.org/wal.html and https://www.sqlite.org/pragma.html
8. **WCAG 2.2** — contrast, focus and interface accessibility requirements/criteria. https://www.w3.org/TR/WCAG22/
9. **OWASP ASVS** — web security verification framework. https://owasp.org/www-project-application-security-verification-standard/
10. **Google Stitch `DESIGN.md` announcement** — reusable design rules format. https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/
11. **Google Stitch 2026 updates** — iterative canvas/prototype/export flow. https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-updates/
12. **RS India listing for Arcol HS100 30 Ω / 100 W chassis resistor** — budgetary price cross-check only; MOQ/stock make it unsuitable as a direct one-unit quote. https://in.rsdelivers.com/product/arcol/hs100-30r-f/arcol-30%CF%89-100w-aluminium-chassis-mount-resistor-f/1623476

Research sources establish component/standard facts where specified; they do not validate this implementation. Design details, thresholds, uncertainty targets, hardware behavior and pass criteria are project-specific and must be measured or approved.

---

## Appendix A — Compact reproducible numerical checks (Python 3)

This snippet independently reproduces the nominal current, ring memory/time and exhaustive 256-state calculation for the canonical 10 mH-unit series model. It does **not** simulate the physical transformer, ADC, analog front end, relay dynamics, protection response or firmware.

```python
import math

V_RMS = 18.0
R_SOURCE = 0.35      # assumed model term, not measured
R_BALLAST = 30.0
R_SHUNT = 0.020
R_BITS = (10.0, 20.0, 40.0, 80.0)
L_GROUPS = (1, 2, 4, 8)
L_UNIT_H = 0.010

rows = []
for r_mask in range(16):
    r_trim = sum(v for bit, v in enumerate(R_BITS) if r_mask & (1 << bit))
    for l_mask in range(16):
        l_units = sum(v for bit, v in enumerate(L_GROUPS) if l_mask & (1 << bit))
        L = l_units * L_UNIT_H
        for f_hz in (50.0, 60.0):
            R = R_SOURCE + R_BALLAST + R_SHUNT + r_trim
            X = 2.0 * math.pi * f_hz * L
            Zmag = math.hypot(R, X)
            I_rms = V_RMS / Zmag
            rows.append((r_mask, l_mask, f_hz, r_trim, L, R, X, Zmag, I_rms))

assert len(rows) == 16 * 16 * 2
nominal_current = V_RMS / (R_SOURCE + R_BALLAST + R_SHUNT)
ring_bytes = 8192 * 8
ring_ms = 8192 / 40000 * 1000
sample_us = 1e6 / 40000
adc_sequence_us = 2 * (84 + 12) / 22.5e6 * 1e6

print(f"unique_selector_states={16 * 16}")
print(f"frequency_specific_model_evaluations={len(rows)}")
print(f"nominal_current_rms_A={nominal_current:.6f}")
print(f"ring_bytes={ring_bytes}, ring_ms={ring_ms:.1f}")
print(f"sample_interval_us={sample_us:.1f}")
print(f"two_rank_adc_time_us={adc_sequence_us:.3f}")
print(f"max_X_50Hz_ohm={max(r[6] for r in rows if r[2] == 50.0):.3f}")
print(f"max_X_60Hz_ohm={max(r[6] for r in rows if r[2] == 60.0):.3f}")
```

---

## Appendix B — Change-control rule

Any change to topology, resistor/choke value, AFE divider, shunt, board revision, pin map, timer clock, ADC rank order, DMA frame schema, safety circuit, protocol, calibration method, source voltage, acquisition window or report metric requires:

1. a new hardware/configuration revision ID;
2. updated schematic/BOM/protocol/schema and this master revision;
3. rerun unit/model/integration tests applicable to the change;
4. regression of all 256 R/L bitmaps and raw-to-report analysis where applicable;
5. requalification of any affected calibration and physical gates;
6. a changelog explaining why the previous revision remains or no longer remains valid.

Never overwrite historical raw artifacts or rewrite an old result under a new calibration/configuration. Generate a new result and link it to the new revision.

---

## END OF PART I — ENGINEERING BASELINE AND AUDIT

# PART II — SOFTWARE ARCHITECTURE, HMI, DESIGN SYSTEM AND STITCH PROMPT PACK

The following software/HMI specification is carried forward from the prior research-grounded master. It remains subordinate to Part I for all physical circuit, safety, capability, BOM and release-boundary questions. Where a prompt or legacy sentence conflicts with Part I, Part I takes precedence.

## MCB SIH 2026 — Research-Grounded Software Architecture v2.0

**Project:** Automated High-Current Short-Circuit Test Automation Platform for IEC 60898-1:2015 MCB Compliance  
**Team:** Wried Wonders · **Team ID:** 161530 · **Problem Statement:** 26029  
**Architecture baseline date:** 15 October 2026  
**Intended software mode:** offline-first local engineering HMI, simulation first  
**Status:** design proposal; not a certification or physical verification report

---

### 0. Executive decision

Build a **local-first web HMI with a deterministic embedded controller**, not a cloud product and not an AI-driven control system.
