# MCB SIH 2026 — World-Class Master Blueprint
## Source-constrained synthesis of the 10-parameter winners

**Project:** Automated High-Current Short-Circuit Test System for IEC 60898-1:2015 MCB testing

**Owned core assets:** Raspberry Pi 3B+ and STM32 NUCLEO-F446RE — **₹0 budget input**.

**External peripheral ceiling:** **≤ ₹15,000**.

**Source rule:** This master blueprint uses only the ten blueprints and source documents already supplied in the conversation. No outside parts, brands, prices, exchange rates, or technical claims have been added.

**Critical engineering disposition:** A fully powered 10 kA IEC-compliance installation cannot honestly be represented as a ≤₹15,000 build from the supplied material. Blueprint 9 is the highest-scored overall architecture and Blueprint 8 is the strongest safety/firing subsystem, but their critical source, firing, recorder, protection, containment and validation elements are not enclosed by the ₹15,000 INR cap. Blueprint 2 is the only supplied blueprint with a complete INR BOM below the cap, but it is explicitly a reduced-current demonstrator (≈183 A peak bolted) and does **not** establish 500 A–10 kA prospective-current compliance.

**Safety boundary:** This document is an engineering architecture and evidence ledger. It does not authorize live high-energy construction, mains fault testing, or 10 kA commissioning. The supplied documents themselves contain unresolved blockers and explicitly state that source-disabled validation must precede powered work.

---

# 1. WINNER MATRIX & BUDGET EXTRACTION REPORT

## 1.1 Parameter winner matrix

The conversation contains reliable **overall** blueprint scores, but no recoverable 10×10 numerical parameter-score matrix. Therefore the “Highest Rating Score” column is not fabricated. The winner IDs below are the evidence-backed parameter winners from the prior cross-review; the score shown in parentheses is the winner blueprint's **overall** score, not an invented parameter score.

| Core Parameter | Winning Blueprint ID | Highest Rating Score | Extracted Data Status (100% Verified) | Estimated INR Peripheral Cost |
|---|---|---:|---|---:|
| Problem fit | **B9** | **NR parameter score; overall 8.9/10** | Source-backed winner; full README extracted | **Not budget-closed** |
| Source | **B9** | **NR parameter score; overall 8.9/10** | Source-backed winner; 230 V / 2.3 MVA reference architecture | **Not budget-closed** |
| R-XL | **B7** | **NR parameter score; overall 8.8/10** | Source-backed engineering basis; exact final bank depends on source characterization | **Not separately costed** |
| Safety | **B8** | **NR parameter score; overall 8.1/10** | Source-backed safety/firing architecture; several sign-off blockers remain | **Not INR-closed; source gives $2,500 control/firing/safety/HMI subtotal excluding critical items** |
| Metrology | **B9** | **NR parameter score; overall 8.9/10** | Source-backed capture/analytics design; critical hardware costs outside cap | **Not budget-closed** |
| Control SW | **B2** | **NR parameter score; overall 7.7/10** | Full source text available; Pi/STM32 supervisor + firmware evidence | **₹13,799 committed including 15% contingency** |
| Mechanical | **B9** | **NR parameter score; overall 8.9/10** | Full mechanical concept in README | **Not budget-closed** |
| Feasibility | **B2** | **NR parameter score; overall 7.7/10** | Full INR BOM and explicit capability limits | **₹13,799 committed** |
| Innovation | **B4** | **NR parameter score; overall 6.2/10** | Full HIL/AI + frugal/research methodology extracted | **≈₹3,910 frugal HIL subset in source; not additive to B2 BOM** |
| Validation | **B2** | **NR parameter score; overall 7.7/10** | FAT, simulator, calibration, audit and commissioning framework in source | **Included in B2 ₹13,799 build estimate; external instruments excluded** |

### Overall score order used for audit

1. B9 — 8.9/10
2. B7 — 8.8/10
3. B8 — 8.1/10
4. B2 — 7.7/10
5. B6 — 7.6/10
6. B1 — 6.6/10
7. B4 — 6.2/10
8. B3 — 6.1/10
9. B5 — 4.4/10
10. B10 — **NR / BLOCKED / not part of numeric scorecard**

B10 is not silently promoted into the winner set: its own release status is BLOCKED and its powered-build cost/schematic/measurement route are unresolved.

## 1.2 Budget closure verdict

### Complete supplied INR budget that actually closes

**B2:**
- Subtotal: **₹11,999**
- Contingency: **₹1,800**
- Committed: **₹13,799**
- Cap: **₹15,000**
- Headroom: **₹1,201**
- Owned Pi + STM32 excluded from cost in the source.

This arithmetic is explicitly checked in the B2 source.

### Why the literal 10 kA winner stack does not fit

**B9** requires, at minimum, a 230 V / 2.3 MVA source architecture, fault-rated making system, high-energy resistor bank, air-core reactor, blast cell, high-current shunt, press-pack thyristor system and high-speed recorder. Its own unified BOM is a production-reference architecture and is not a ₹15,000 INR build.

**B8** gives a control/firing/safety/HMI reference subtotal of **$2,500**, and explicitly states that this headline excludes the transient recorder, current sensor, voltage probe, SCR stack, source, cabinet and validation. Therefore it cannot be honestly translated into a ≤₹15,000 complete project under the user's source-only rule.

**Conclusion:** the only truthful ≤₹15,000 deliverable is a **source-limited, source-disabled-to-powered-phase prototype architecture based on B2's INR-closed reduced-current hardware, while retaining B7/B8/B9 design principles and B4 validation/innovation methods.** It must not be presented as a 10 kA certification machine.

---

# 2. INTEGRATED SYSTEM ARCHITECTURE

## 2.1 Master synthesis — what each winner contributes

| Winner | Function retained in master architecture |
|---|---|
| **B9** | The target/reference architecture: real short-circuit laboratory structure, blast containment, source impedance model, high-speed recorder, event-oriented analytics, 180 s interval floor, compliance-grade data philosophy |
| **B7** | R/L engineering method: pulse-qualified passive R, mechanically braced air-core L, dead-circuit selection, source+fixture+bank complete-path calibration |
| **B8** | Independent safety authority, dedicated firing/event-master concept, hardware inhibit, external trigger, safety relay + backup interruption philosophy, PLC/sequence authority separated from microsecond path |
| **B2** | The ₹13,799 INR-closed demonstrator implementation: MOT-derived low-voltage/high-current source, 50 kS/s acquisition, isolated current/voltage measurement, R-bank selection, watchdog, FAT, Pi supervisor and audit trail |
| **B4** | Research layer: golden twin, independent measurement cross-check, multimodal degradation analysis, uncertainty budget, repeatability study, simple ML for small tabular data, honest compliance map |

## 2.2 Four authority domains

### Domain A — Operator / Pi supervisory plane

Raspberry Pi 3B+ owns:

- local browser/HMI;
- profile/configuration;
- sequencing request;
- SQLite metadata;
- waveform storage;
- analytics;
- report generation;
- diagnostics;
- audit/hash trail.

The Pi does **not** own sample timing or the independent safety cutoff.

### Domain B — STM32 deterministic plane

The owned NUCLEO-F446RE / STM32F446RET6 is the intended real-time core:

- local finite-state machine;
- timer-triggered acquisition;
- ADC/DMA;
- input capture timestamps;
- watchdog;
- pre/post-trigger raw buffer;
- fault-reason latch;
- protocol parsing;
- bounded data transfer.

The source-constrained F446 blueprint does not contain a released exact physical GPIO pin allocation. Therefore no F103 pin is silently renamed as an F446 pin. The exact F446 port/pin assignment remains a controlled implementation task.

### Domain C — Independent hardware safety

Retain the B8/B2 philosophy:

- E-stop and guard/interlock;
- hardware overcurrent comparator/latch;
- watchdog/heartbeat;
- independent source-inhibit path;
- independent thermal cutoff;
- hardware output disable;
- no automatic re-arm;
- unknown/saturated/invalid data blocks the next test.

### Domain D — Fault/source/R-XL plane

For the ₹15k demonstrator, the physical source remains the B2 low-voltage MOT concept and must be treated as reduced-current only.

For the production reference, B9/B7 define the intended architecture:

`qualified source → purpose-rated making device → passive R bank + mechanically braced air-core L bank → DUT → calibrated current/voltage measurement`

R and L are selected only with the fault path de-energized.

---

## 2.3 Integrated operational flow

1. Operator opens the Pi local HMI.
2. The operator selects a versioned profile: DUT rating, R/L state, acquisition range, capture window and validation mode.
3. Pi validates required metadata and sends a bounded command to STM32.
4. STM32 enters `BOOT_SAFE / DISARMED_SAFE` after reset and refuses any test with unknown safety state.
5. Hardware safety chain proves E-stop/door/overcurrent/thermal state is healthy.
6. R/L selection is permitted only while the source is disabled/de-energized; mechanical or hardwired position feedback proves the selected state.
7. Current and voltage acquisition chains are zeroed/checked; calibration status is verified.
8. STM32 arms its deterministic timer/ADC/DMA acquisition and pre-trigger ring.
9. A hardware trigger/event edge, not a Pi packet-arrival timestamp, defines the record origin.
10. The source-specific firing/making layer produces the test event.
11. Independent hardware protection can terminate/disable the source without waiting for the Pi.
12. STM32 records raw samples, timer ticks, state transitions and fault flags.
13. The Pi receives the frozen raw record and writes immutable RAW data first.
14. Analytics computes Ip, I²t, RMS, PF where the source/measurement chain supports it, event/trip time and validity.
15. B4 golden-twin comparison produces a theory-vs-measurement residual rather than silently declaring a pass.
16. The result object stores measurement validity, configuration ID, firmware/software version, calibration IDs and audit hash.
17. A report is generated; any unverified or out-of-scope test is explicitly marked `INVALID`, `NOT_EXECUTABLE`, `SIMULATED`, `DEMO-ONLY` or equivalent rather than converted into a compliance pass.
18. No automatic re-arm occurs after reset/link loss/fault. A human-authorized new run starts only after all interlocks are re-proven.

---

# 3. ULTIMATE COMPONENT LIST & BILL OF MATERIALS

## 3.1 Master BOM rule

The B2 bill is the only supplied full INR BOM that closes under ₹15,000. The B9/B8 components below are kept as **reference-architecture requirements**, not silently included in the B2 budget.

## 3.2 B2 INR-closed demonstrator BOM — source extracted

| # | Component | Exact source specification | Qty | INR total |
|---:|---|---|---:|---:|
| 1 | Microwave oven transformer | MOT 800–1200 VA class; HV winding removed; LV high-current source; ~4.5 V tap | 1 | 400 |
| 2 | Triac | BTA41-800B, TO-3P, 800 V, 40 A RMS, ITSM 400 A, I²t 880 A²s | 2 | 210 |
| 3 | Optotriac | MOC3052, DIP-6, 600 V, random-phase | 3 | 75 |
| 4 | Discrete semiconductor lot | 2N7002 + 5.1 Ω + 1 kΩ; 2×SS8050; 4×1N4148; 2×470 Ω; 3×PC817 | 1 lot | 64 |
| 5 | Heatsink + fan | 100×60×25 mm extrusion + 80 mm 12 V fan | 1 | 350 |
| 6 | Triac snubber | 0.1 µF 630 V polypropylene + 100 Ω 5 W wirewound | 2 | 120 |
| 7 | DUT snubber | 0.22 µF 250 V + 47 Ω 2 W + 275 V MOV | 1 set | 120 |
| 8 | Fuse + holder | 63 A gG fuse + DZ47-style holder | 1 | 450 |
| 9 | Contactor K1 | 25–32 A, 230 V coil, 2 NO + 2 NC auxiliary | 1 | 550 |
| 10 | Relay K0 | 5 V SPDT, 10 A contacts | 1 | 60 |
| 11 | Relay K2 | 12 V DPDT | 1 | 150 |
| 12 | E-stop | Mushroom head, 2×NC, twist release | 1 | 350 |
| 13 | Door interlock | Micro switch, 1 NO + 1 NC | 1 | 120 |
| 14 | NTC + thermal cut-out | 10 k NTC ×3 + LM393 comparator board, 90 °C set | 3 | 120 |
| 15 | Wiring/lugs | 10 mm² and 16 mm² flexible copper, 3 m + lugs | 1 lot | 700 |
| 16 | Enclosure | 300×200×150 mm ABS + 35 mm rail + 20 terminals; touch-safe assembly/strain relief | 1 lot | 800 |
| 17 | Isolated current amplifier | AMC1301DWVR, SOIC-8, ±250 mV input, 8.2× gain, 7 kVPK, 210 kHz | 1 | 700 |
| 18 | Isolated voltage amplifier | AMC1311DWVR, SOIC-8, ±2 V input, unity gain | 1 | 700 |
| 19 | SOIC-8 breakout | SOIC-8 to DIP adapter, 2.54 mm | 2 | 120 |
| 20 | Current shunt | 1 mΩ ±1 %, 4-terminal, 10 W (or constantan strip, calibrated) | 1 | 450 |
| 21 | Precision divider set | 4.995 kΩ / 100 Ω, 0.1 %, 25 ppm/°C, 2 W | 1 lot | 250 |
| 22 | Zero-cross optocoupler | H11AA1, AC input, 5 kV | 2 | 100 |
| 23 | Overcurrent latch | LM311 + 74HC74 + RC | 1 lot | 120 |
| 24 | Heartbeat watchdog | 74HC123 + passives | 1 | 60 |
| 25 | Bulk/decoupling/aux supply | 4×2200 µF 25 V; KBU4; 78L05; 100 nF×10; 10 µF; ferrites; 100 mA fuse on auxiliary winding | 1 lot | 250 |
| 26 | Current shunt, range 2 | 50 mΩ ±1 %, 4-terminal, 5 W | 1 | 220 |
| 27 | Range selector S2 | DPDT toggle, ≥10 A 250 V AC, break-before-make, panel mount | 1 | 120 |
| 28 | Range fuse | 6.3 A FF 5×20 mm + holder + 2 spares | 1 lot | 90 |
| 29 | Low-current bank | 2×1 Ω 100 W aluminium-clad wirewound + heatsink compound | 2 | 380 |
| 30 | STM32F103C8T6 | Owned by original B2 source | 1 | 0 |
| 31 | Raspberry Pi 3B+ + 16 GB + 5 V 2.5 A | Owned | 1 | 0 |
| 32 | ESP32-CAM | Owned in original B2 | 1 | 0 |
| 33 | ST-Link V2 clone | Programming/debug tool | 1 | 250 |
| 34 | R bank | 100 W wirewound: 0.10 / 0.22 / 0.47 / 1.0 Ω | 4 | 800 |
| 35 | R-bank driver | 4-channel opto-isolated relay module + ULN2003 | 1 | 250 |
| 36 | Air-core reactor | 6 mm² copper, 20 turns, 150 mm former | 1 | 350 |
| 37 | DUT mount | 35 mm DIN rail, 200 mm + lever clamp + 4 mm posts | 1 | 400 |
| 38 | DUT samples | C6, B16, C16, B32, C32 or similar | 4 | 880 |
| 39 | Consumables | Protoboard, headers, heat-shrink, cable ties, crimp lugs | 1 lot | 350 |
| 40 | Control PCB | 2-layer, 100×100 mm, 1.6 mm FR-4, 1 oz copper, HASL, 6 mil rules, 5 pieces | 1 lot | 520 |

**B2 source budget:** subtotal ₹11,999 + contingency ₹1,800 = **₹13,799 committed**, **₹1,201 headroom**.

### Excluded from the B2 parts budget but explicitly required to trust commissioning measurements

- isolated/differential scope probe;
- true-RMS DMM;
- 500 V megger.

The B2 source explicitly states that without the required commissioning instruments the rig may be built, but its numerical results cannot be trusted.

## 3.3 B8 reference architecture — parts that cannot be hidden inside the ₹15k cap

- AutomationDirect Productivity2000 P2-550/P2-622
- P2-16DD1
- P2-16TD1
- P2-04AD
- P2-04DA
- P2 8-slot base + 24 V supply + filler
- ProductivitySuite
- APS BAP1950A firing board
- per-gate firing pulse transformers
- precision angle-clamp divider + trim
- SCR press-pack stack
- source transformer/generator with defined R/X
- Pilz PNOZ s3 750103 or ≥3 force-guided-NO equivalent
- interposing relay where required
- dual-channel E-stop
- coded guard interlock
- main contactor with mirror contacts
- backup MCCB or gLV HRC fuse
- EDM feedback
- isolated transient recorder ≥1 MS/s, ≥8 channels, hardware external trigger
- ≈20 kA peak current sensor
- HV divider/probe with optical/galvanic isolation
- optical trigger
- Mitac MB2-10ANS-N305, i3-N305, 8 GB DDR5, fanless
- Windows IoT LTSC or Ubuntu LTS
- Python + PyVISA/SCPI
- Jinja2 report template
- 24 V DIN rail supply
- MCB/MPCB distribution, terminals, DIN rail, wire duct, ferrules
- shielded trigger/inhibit cable
- enclosure with control/power separation

The B8 source itself says the $2,500 headline excludes critical recorder/sensor/source/power-mechanical/validation items. These are therefore reference requirements, not part of the ₹13,799 demonstrator budget.

## 3.4 B9 reference hardware requirements

- 10 mm steel blast cell
- 320×220 relief panel with 4×Ø2.5 mm brass shear pins, ≈65 kPa target within 35–70 kPa band
- twin 125-bore pneumatic clamps, ~7 kN at 6 bar, mirror-symmetric
- LM311 window comparator ±200 A
- 74HC221 timing network
- discrete gate driver
- 1:1 ≥2.5 kV pulse transformer
- optical isolation
- 24 V power
- press-pack thyristor class requirement ≥25 kA surge, ≥1.2 kV requirement in verification contract
- 50 µΩ coaxial shunt, ≤12.5 nH target
- air-core reactor
- resistor bank ≥120 kJ/event
- test transformer ≥2.5 MVA, uk ≤4 % in the B9 reference
- synchronized making switch
- Red Pitaya / STEMlab 125-14 family 4-input reference
- required HV/current probes
- PLC/HMI state machine

This is the production reference, not the ₹15k prototype BOM.

---

# 4. PIN-TO-PIN WIRING, GROUNDING & SHIELDING MATRIX

## 4.1 Critical source-integrity rule

The B2 exact pin map is for **STM32F103C8T6**, not the user's STM32F446RET6. It is therefore preserved below as a **source reference only**. It must **not** be physically copied onto the F446 by assuming the same alternate-function mapping.

The B10/B1 source documents explicitly say the exact F446 timer/ADC/DMA/clock/board-bridge configuration is unresolved. Therefore the final F446 physical pin numbers remain **UNASSIGNED in this source-constrained master**.

That is a deliberate zero-hallucination decision.

## 4.2 Verified Raspberry Pi signal mapping from B2

| Raspberry Pi 3B+ | Destination | Source-defined function |
|---|---|---|
| GPIO14 / UART0_TXD | STM32 USART RX | Commands, 921600 8N1, 3.3 V logic |
| GPIO15 / UART0_RXD | STM32 USART TX | Replies, status, results, waveform |
| GND | STM32 GND | UART reference in the original B2 implementation |
| GPIO24 | ULN2003 IN1 | R-bank relay R1, 0.10 Ω |
| GPIO25 | ULN2003 IN2 | R-bank relay R2, 0.22 Ω |
| GPIO23 | ULN2003 IN3 | R-bank relay R3, 0.47 Ω |
| GPIO18 | ULN2003 IN4 | R-bank relay R4, 1.00 Ω |
| ULN2003 COM (pin 9) | K1 auxiliary NC | Bank cannot move while energized; contact-level interlock |
| GPIO17 | ESP32-CAM GPIO13 | Still-frame trigger in original B2 |
| Pi USB | ESP32-CAM USB | Image pull; camera is outside control path |

B2's Pi configuration also states that UART0 console output must be disabled and Bluetooth disabled/configured so Linux boot traffic does not corrupt the 921600-baud instrument protocol.

## 4.3 B2 source-reference STM32F103 map — NOT a F446 wiring map

| Pin in B2 source | B2 F103 function |
|---|---|
| PA0 | ADC_IN0 current sense P / AMC1301 |
| PA1 | ADC_IN1 current sense N / AMC1301 |
| PA2 | ADC_IN2 voltage sense P / AMC1311 |
| PA3 | ADC_IN3 voltage sense N / AMC1311 |
| PA5 | ADC_IN5 NTC 10 k / 10 k divider |
| PA6 | TIM3_CH1 H11AA1 zero-cross capture |
| PA8 | TIM1_CH1 gate drive → 1 k → 2N7002 → MOC3052 |
| PA9 | USART1_TX → Pi GPIO15 |
| PA10 | USART1_RX ← Pi GPIO14 |
| PB0 | EXTI0 ZC trigger |
| PB1 | spare input |
| PB5 | K0 energy-gate output |
| PB6 | I2C1_SCL |
| PB7 | I2C1_SDA |
| PB8 | K1 auxiliary status input; explicitly not the safety input |
| PB9 | door auxiliary status input; explicitly not the safety input |
| PB10 | 100 Hz STM32 heartbeat → 74HC123 |
| PB11 | E-stop status read-back |
| PB12 | TIM1_BKIN hard overcurrent latch input; active LOW |
| PB13 | buzzer output |
| PB14 | latch reset output |
| PB15 | current-range link input |
| PC13 | status LED |
| PA13/PA14 | SWDIO/SWCLK |

**Do not call this the NUCLEO-F446RE pinout.** The source does not justify that substitution.

## 4.4 F446 logical wiring contract — source-supported, physical pin open

| Logical interface | F446 role | Source status |
|---|---|---|
| Timer trigger | sample aperture | Required architecture |
| ADC1/ADC2 dual-simultaneous candidate | V/I acquisition | Candidate route; exact configuration open |
| ADC/DMA | continuous acquisition | Required architecture |
| Input-capture timer | event timestamp | Required architecture |
| UART + DMA | Pi framed transport | Required architecture |
| IWDG | watchdog | Required architecture |
| Hardware fault input | independent fault record | Required architecture |
| Raw ring | 16,384-pair candidate / source-disabled baseline | Calculated architecture, memory/linker verification still required |

## 4.5 Signal/reference/grounding rules extracted from the winning sources

B2 defines three conceptual domains:

- Tier 1: 230 V mains domain, earth referenced, lethal and unlimited-fault-current domain.
- Tier 2: floating low-voltage current loop, dangerous because of current even though voltage is low.
- Tier 3: SELV digital 0–3.3 V logic.

Source rules:

- No component is allowed to silently cross two domains.
- Isolation components have their own insulation role.
- The source design uses a single-point earth/star philosophy.
- The LV loop's earth reference is defined at the shunt low side in the B2 source.
- Enclosure earth, MOT core/screen, instrument earth and the specified star point are kept under controlled single-point bonding.
- Creepage/clearance is treated as a physical dimension, not a software assumption.

B10 additionally states that USB/ST-LINK/oscilloscope ground is **not presumed isolated** on the F446 platform.

## 4.6 High-energy wiring intentionally not released

The supplied documents do not justify a source-constrained, zero-error, live 10 kA pin-by-pin power wiring manual. The safe master therefore gives the **signal/control contract** above and retains the power path as a functional block:

`qualified source → purpose-rated making device → R bank + L bank → DUT → current sensor → source return`

The exact high-current conductor, busbar, termination, arc containment and protective-device interconnection must remain a separately reviewed engineering drawing with measured/rated components before any powered work.

---

# 5. HYBRID SOFTWARE CONTROL FLOW & SYSTEM OVERRIDES

## 5.1 Pi local-first software architecture

Retain the B1/B10 software philosophy:

```text
Local Browser
     │ local HTTP only
     ▼
FastAPI / local service
     ├── HMI / configuration
     ├── STM32 communication manager
     ├── acquisition manager
     ├── RAW storage
     ├── analytics worker
     ├── SQLite repository
     ├── report generator
     ├── diagnostics
     └── append-only audit / hash chain
```

The source-constrained design separates:

- `RAW`
- `PROCESSED`
- `RESULT`
- report/audit metadata.

A report result is never allowed to overwrite the raw measurement.

## 5.2 B2 real-time state machine

The source's firmware/supervisor states are:

`BOOT → FAULT (if OC latch not provable) → IDLE → ARMED → FIRING → TEST → DONE`

Fault causes include:

- `I_OVER`
- `I2T_OVER`
- `V_OVER`
- hardware overcurrent
- door
- E-stop.

The source shows `CMD_DISARM` returning ARMED → IDLE and `CMD_CLEAR_FAULT` returning FAULT → IDLE only after the fault token/gate release conditions.

## 5.3 B8 sequence authority

The B8 PLC sequence is:

`IDLE → SAFETY_CHECK → SOURCE_READY → DAQ_ARMED → FIRING_ARMED → TRIGGER_OPERATION → FAULT_CURRENT_ACTIVE → OPEN_COMMAND → CURRENT_CONFIRMED_ZERO → POST_EVENT_SAVE → WAIT_3_MINUTES → RECHECK_INTERLOCKS → NEXT_OPERATION → TEST_COMPLETE / FAULT_LOCKOUT`

Important: `t ≥ 180 s` is treated as a one-sided floor, not ±10 s. The actual value is recorded.

The firing board is the event master in the B8 reference:

1. FIRE — phase-locked firing
2. INHIBIT — hardwired inhibit
3. TRIGGER — DAQ event mark
4. CONFIRM — fired event back to sequence controller.

The B8 source itself flags the one-shot/single-shot firing capability as not sufficiently documented and therefore a sign-off blocker.

## 5.4 F446 deterministic controller state machine

Use the source-supported B10/B1 F446 architecture:

```text
RESET
  ↓
BOOT_SAFE
  ↓
SELF_TEST
  ↓
DISARMED_SAFE
  ├──fail──> FAULT_LATCHED
  ↓
PRECHECK
  ↓
ARMING
  ↓
ARMED_PRETRIGGER
  ↓
TEST_ACTIVE
  ↓
POSTTRIGGER_CAPTURE
  ↓
SHUTDOWN
  ↓
DISCHARGE_VERIFY
  ↓
SAFE_LOCKOUT
```

Hardware trips act independently/asynchronously; firmware records the event.

## 5.5 DAQ data path

The source-constrained F446 design proposes:

- 40 kS/s/channel;
- 25 µs sample interval;
- 0–2 kHz analog band;
- hardware timer sample edge;
- 150 ms pre-trigger + 150 ms post-trigger proposal;
- 16,384-pair ring candidate;
- raw code + actual timestamp/index + CRC/counts + gap/overrun flags.

B9 supplies the production-reference capture philosophy:

- hardware external trigger;
- 125 MS/s recorder;
- 100 ms records;
- 10 ms pre-trigger;
- CH A ±1 V shunt;
- CH B ±20 V probe;
- binary fetch;
- `.npz + JSON + SHA-256`.

These are not falsely merged into one hardware capability. The F446 low-cost path and B9 high-speed recorder are two evidence tiers.

## 5.6 Protocol

B1/B10 source contract:

- proposed isolated full-duplex UART;
- 1 Mbaud, 8-N-1;
- COBS framing;
- fixed header;
- payload cap;
- CRC-32C;
- session ID;
- sequence / ACK;
- message ID / idempotency;
- bounded chunked transfer.

B2's implemented demonstrator transport instead uses **921600 8N1** and CRC16 framing.

For the master project, the safe rule is: do not silently claim that B2's CRC16 implementation and B10's proposed COBS/CRC32C implementation are the same protocol. Pick one explicitly during implementation and version it.

## 5.7 Analytics and validation

### B2 analytics

- Ip
- I²t
- RMS
- PF
- trip time
- waveform display
- SQLite + hash chain
- HTML report
- commissioning certificate

### B9 analytics

- Ip
- trapezoidal I²t
- prospective PF through lock-in demodulation on steady cycles
- Hilbert diagnostic
- κ inversion cross-check
- arc time
- JSON verdict
- self-test.

### B4 research analytics

Feature vector:

- trip time
- I²t
- peak asymmetry factor
- dI/dt at trip
- AE centroid/rise/energy
- thermal ΔT and decay τ
- arc duration/restrike count.

Model stack:

- Isolation Forest / small PCA autoencoder anomaly gate;
- XGBoost failure-mode classifier;
- linear/Ridge degradation/RUL trend.

Dataset design:

- 10 DUTs × 3 fault modes × 30 shots ≈ 900 labeled samples.

For the SIH budget-constrained prototype, these ML methods should be positioned as a **research overlay**, not as a compliance decision-maker.

## 5.8 System overrides / non-negotiable guards

1. Pi cannot override hardware current/time limits.
2. Pi cannot clear an independent physical fault latch remotely.
3. Pi cannot select R/L while the source is energized.
4. STM32 cannot bypass the independent safety chain.
5. Reset does not auto-rearm.
6. Unknown calibration blocks ARM.
7. Saturated ADC data invalidates the record.
8. Missing samples / overrun / CRC failure invalidates the record.
9. Lost link does not re-enable a test.
10. A UI “green” state is never treated as a safety proof.
11. Simulation PASS is not hardware acceptance.
12. Reduced-current B2 measurements must never be relabeled as 10 kA IEC compliance evidence.

---

# 6. FINAL MASTER COMPREHENSIVE ASCII BLOCK DIAGRAM

```text
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│                                OPERATOR / LOCAL HMI                                          │
│                         browser → Raspberry Pi 3B+                                           │
│                                                                                              │
│  FastAPI / local UI                                                                          │
│  ├─ Test profile / recipe                                                                    │
│  ├─ Device communication                                                                     │
│  ├─ Acquisition manager                                                                      │
│  ├─ SQLite metadata + audit                                                                  │
│  ├─ RAW / PROCESSED / RESULT storage                                                         │
│  └─ Analytics / HTML report                                                                  │
└──────────────────────────────────────┬───────────────────────────────────────────────────────┘
                                       │
                    source-defined Pi UART transport options:
                    B2 = 921600 8N1 + CRC16
                    B10/B1 = proposed 1 Mbaud + COBS + CRC-32C
                                       │
                                       ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│                          OWNED STM32 NUCLEO-F446RE                                            │
│                           STM32F446RET6 deterministic plane                                   │
│                                                                                              │
│  RESET → BOOT_SAFE → SELF_TEST → DISARMED_SAFE → PRECHECK → ARMING                           │
│                                            │                                                 │
│                                            ▼                                                 │
│                                   ARMED_PRETRIGGER                                            │
│                                            │                                                 │
│                 hardware timer ───────────┼──────────► ADC/DMA                               │
│                 input capture ────────────┼──────────► event timestamp                       │
│                 watchdog ─────────────────┼──────────► fault record                          │
│                 bounded parser ───────────┼──────────► status/data                           │
│                                            ▼                                                 │
│                                      TEST_ACTIVE                                              │
│                                            │                                                 │
│                                      POSTTRIGGER                                              │
│                                            │                                                 │
│                     raw codes + ticks + CRC + gap flags                                      │
│                                            │                                                 │
│                                            ▼                                                 │
│                                     SAFE_LOCKOUT                                               │
│                                                                                              │
│  NOTE: exact F446 physical GPIO allocation is intentionally UNASSIGNED in this               │
│  source-constrained master because the supplied winning documents do not provide a           │
│  released F446 pin map. Do not copy the B2 F103 pins onto the F446 by assumption.             │
└───────────────────────────────────────┬──────────────────────────────────────────────────────┘
                                        │
                                        │ measurement/control signals
                                        ▼
                    ┌─────────────────────────────────────────────┐
                    │          INDEPENDENT SAFETY DOMAIN          │
                    │                                             │
                    │ E-STOP ─┐                                   │
                    │ GUARD ──┼──► hardwired safety permit       │
                    │ OC LATCH─┤                                   │
                    │ THERMAL ─┤                                   │
                    │ WATCHDOG ┘                                   │
                    │                                             │
                    │ no Pi-only safety                           │
                    │ no software-only cutoff                     │
                    │ no auto-rearm                               │
                    └──────────────────┬──────────────────────────┘
                                       │ permit / inhibit
                                       ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│                               SOURCE / R-XL / DUT DOMAIN                                      │
│                                                                                              │
│   PROTOTYPE (B2, ₹13,799 committed)                                                         │
│                                                                                              │
│   MOT ~4.5 Vrms / 183 A-class                                                               │
│        │                                                                                     │
│        ▼                                                                                     │
│   purpose-limited making / triac stage                                                       │
│        │                                                                                     │
│        ▼                                                                                     │
│   1 mΩ / 50 mΩ calibrated current shunt                                                      │
│        │                                                                                     │
│        ▼                                                                                     │
│   DUT fixture ──► R-bank (.10/.22/.47/1.0 Ω)                                                  │
│        │                 │                                                                   │
│        │                 └────────► ULN2003 + relay selection                                │
│        │                                  ▲                                                  │
│        │                                  │ B2 Pi GPIO24/25/23/18                            │
│        ▼                                  │                                                  │
│   air-core reactor ───────────────────────┘                                                  │
│                                                                                              │
│   LIMIT: this prototype is explicitly NOT a 500 A–10 kA prospective-current IEC             │
│   compliance source.                                                                          │
│                                                                                              │
│   PRODUCTION REFERENCE (B9/B7)                                                               │
│                                                                                              │
│   qualified 230 V / 2.3 MVA source                                                          │
│        │                                                                                     │
│        ▼                                                                                     │
│   purpose-rated fault-making device                                                         │
│        │                                                                                     │
│        ├────► pulse-qualified passive R bank                                                 │
│        │              +                                                                        │
│        └────► mechanically braced air-core L bank                                            │
│                       │                                                                      │
│                       ▼                                                                      │
│                       DUT                                                                      │
│                       │                                                                      │
│                       ▼                                                                      │
│                 calibrated V/I path                                                          │
└───────────────────────────────────────┬──────────────────────────────────────────────────────┘
                                        │
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│                                  METROLOGY / EVIDENCE                                         │
│                                                                                              │
│   current sensor / shunt ──► isolated AFE ──► F446 ADC/DMA                                  │
│   voltage sensor / probe ──► isolated AFE ──► F446 ADC/DMA                                  │
│                                                                                              │
│   B9 production reference recorder:                                                         │
│      external HW trigger → isolated transient recorder                                      │
│      125 MS/s, CH-A ±1 V, CH-B ±20 V, 100 ms, 10 ms pre-trigger                              │
│      .npz + JSON + SHA-256                                                                    │
│                                                                                              │
│   B4 research overlay:                                                                       │
│      golden twin → measured waveform → residual / uncertainty                               │
│      optional AE / thermal / optical features                                               │
│      small-data anomaly + classifier + degradation trend                                     │
└───────────────────────────────────────┬──────────────────────────────────────────────────────┘
                                        │
                                        ▼
                         ┌──────────────────────────────┐
                         │          PI REPORT           │
                         │                              │
                         │ Ip / I²t / RMS / PF         │
                         │ trip/event time              │
                         │ validity flags               │
                         │ calibration IDs              │
                         │ configuration hash           │
                         │ audit chain / report         │
                         └──────────────────────────────┘

                         SAFETY / DATA AUTHORITY RULE

    HARDWARE SAFETY  ───────────────►  can inhibit source independently
          ▲
          │
          ├──────────── STM32 records it
          │
          └──────────── Pi reports it

    Pi/HMI  ─────────────► REQUEST / DISPLAY / LOGGING ONLY
    STM32  ──────────────► REAL-TIME ACQUISITION + BOUNDED CONTROL
    SAFETY DOMAIN ───────► INDEPENDENT CUT-OFF / INHIBIT
    R/L SELECTOR ────────► DEAD-CIRCUIT / OFF-LOAD ONLY
    REPORT ──────────────► NEVER converts INVALID/SIMULATED into PASS
```

---

# APPENDIX A — COMPLETE RAW SOURCE TEXT FROM THE WINNING BLUEPRINTS

The following source files are preserved verbatim in the companion raw-source directory created with this master blueprint. They are not paraphrased here:

- B2 — `4b34c82b-88d5-47e6-ae25-739dc71d3676.txt`
- B4 — `Pasted text(1).txt`
- B7 — `final_iec60898_impedance_bank_design_hinglish (1).txt`
- B8 — `IEC60898-1_Test_Sequencer_Audit_and_RightSized_Rebuild (1).txt`
- B9 — `README_MASTER.txt`

These files are the complete extracted text of the supplied winning blueprint documents, including their tables, formulas, state machines, BOM rows, validation logs and source excerpts. The files are included separately so no raw technical text is silently truncated by chat rendering.

## Source audit notes

- B2 is the detailed INR-closed demonstrator.
- B4 is the HIL/AI/innovation winner.
- B7 is the R-XL engineering-basis winner.
- B8 is the safety/firing architecture winner.
- B9 is the overall/reference source + mechanical + metrology winner.
- B10 is intentionally excluded from the winner set because its release is BLOCKED and it is not part of the numeric scorecard.

## Final engineering verdict

The strongest technically honest SIH 2026 architecture is therefore a **two-tier master**:

**Tier 1 — ₹15k executable prototype:** B2 physical demonstrator, upgraded to the owned F446RE controller where the source permits, with B7's dead-circuit R-XL methodology, B4's golden-twin/uncertainty/repeatability research layer, and B2's FAT/audit/reporting discipline.

**Tier 2 — future high-power reference:** B9 source/mechanical/metrology architecture plus B8 firing/safety architecture. This tier requires a separately funded, engineered and independently validated high-energy installation; it is not hidden inside the ₹15,000 prototype budget.

This separation preserves judge credibility: the prototype is genuinely buildable within the stated budget, while the 10 kA architecture is presented as the controlled scale-up path rather than a false ₹15k claim.


---

# APPENDIX B — VERBATIM RAW WINNING BLUEPRINT TEXT

The following sections are concatenated directly from the extracted source files. No paraphrase is applied inside the raw sections.


---

# RAW SOURCE 1: README_MASTER.txt

# RUNG B PACKAGE — MASTER README
## Complete production blueprint: 10 kA IEC 60898-1 MCB short-circuit test rig

Revision 3.0 — five modules, every file written to operational end.
No placeholders anywhere in this package; where a vendor or pin detail
could not be verified offline, it is flagged in the verification register
(§R.4) instead of being silently assumed.

---

## R.1 WHAT THIS RIG IS

A test rig for IEC 60898-1 short-circuit behaviour of miniature circuit
breakers, built as a ladder of three rungs:

| Rung | Source | Purpose |
|---|---|---|
| Stage 0 | none | Mechanical, pneumatic, safety infrastructure |
| Stage 1 (LC) | charged capacitor bank, ≤60 V | Cheap, high-volume screening: Ip, I²t, diagnostics |
| **Rung B** | **direct 230 V, 2.3 MVA mains source** | **Compliance-grade testing: real arc voltage stress, real clearing, 0.1 s power-frequency recovery voltage** |

This package delivers Rung B in full: the blast cell and clamps (M1), the
firing/detection PCB (M2), the complete control + acquisition + analytics
software with deployment manual (M3), the 230 V source architecture and its
physics case (M4), and one unified supply-chain BOM with custom-item spec
sheets (M5).

Compliance scope statement: this rig produces compliance-GRADE data. The
formal certification submission is still witnessed by an accredited lab —
the rig removes the "we have never run a real short-circuit" risk before
that submission; it does not replace the lab.

---

## R.2 FILE MAP

```
RungB_Package/
├── README_MASTER.md                      ← this file
├── module1/
│   ├── blastcell_clamp.scad              ← full parametric OpenSCAD model:
│   │                                        10 mm steel blast cell, top-cutout
│   │                                        relief panel (35-70 kPa band,
│   │                                        ≈65 kPa with Ø2.5 brass shear
│   │                                        pins), twin mirror-symmetric
│   │                                        125-bore pneumatic clamps
│   │                                        (7 kN at 6 bar), bolt holes,
│   │                                        duct, bus slots, viewing port
│   └── OPENSCAD_RENDER_GUIDE.md          ← render → STL / DXF / STEP flow,
│                                            shear-pin calibration procedure
├── module2/
│   ├── gate_pcb_revC.net                 ← Gate PCB Rev C complete netlist:
│   │                                        LM311 window comparator ±200 A,
│   │                                        74HC221 (2.0 k / 15 nF → 18 µs
│   │                                        gate pulse), discrete gate drive,
│   │                                        1:1 ≥2.5 kV pulse transformer,
│   │                                        optical isolation, 24 V power
│   └── MODULE2_gate_pcb_build.md         ← schematic narrative, full BOM with
│                                            packages, KiCad v8 build flow,
│                                            Gerber/Drill ZIP guide, bring-up
│                                            and trim procedure
├── module3/
│   ├── plc_state_machine.st              ← complete IEC 61131-3 ST sequencer:
│   │                                        INIT → PNEUMATIC_CLAMP_ENGAGE →
│   │                                        PRESSURE_VERIFICATION → HV_ARMING →
│   │                                        WAIT_FOR_TRIGGER →
│   │                                        SAFETY_BLAST_WINDOW (500 ms) →
│   │                                        FAULT_DUMP_DISCHARGE →
│   │                                        SYSTEM_RELEASE → TEST_COMPLETE,
│   │                                        FAULT_LOCKOUT codes 11-98,
│   │                                        abort chain, output guard rail
│   ├── mcb_acquire.py                    ← Red Pitaya capture driver
│   │                                        (SCPI-over-TCP): ring-buffer
│   │                                        setup, CH A ±1 V shunt / CH B
│   │                                        ±20 V probe, external HW trigger,
│   │                                        125 MS/s, 100 ms records, binary
│   │                                        fetch, .npz + JSON sidecar with
│   │                                        SHA-256, --self-test mode
│   ├── mcb_analytics.py                  ← post-test analytics: Ip, I²t
│   │                                        (trapezoidal), prospective PF by
│   │                                        lock-in demodulation on steady
│   │                                        cycles + Hilbert diagnostic +
│   │                                        κ-inversion cross-check, arc time,
│   │                                        JSON verdicts, --self-test PASSES
│   └── MODULE3_execution_manual.md       ← ProductivitySuite deployment,
│                                            complete ST→ladder rung mapping,
│                                            I/O hardmap, Red Pitaya setup,
│                                            SCPI↔rp equivalence, Python env,
│                                            runbook, acceptance table,
│                                            commissioning checklist
├── module4/
│   └── MODULE4_rungB_architecture.md     ← 230 V / 2.3 MVA architecture:
│                                            arc-voltage physics case vs ≤60 V
│                                            banks, impedance algebra
│                                            (23 mΩ = 63-65 µH + 10.4-11.5 mΩ),
│                                            κ = 1.214, ASCII single-line
│                                            diagram, 0.1 s recovery-voltage
│                                            preservation, link-shot
│                                            verification procedure
└── module5/
    └── MODULE5_supply_chain_bom.md       ← unified BOM: confidence-locked
                                             MPNs, full Gate PCB electronic
                                             BOM with packages, and exact
                                             custom spec sheets (thyristor
                                             press-pack ≥25 kA surge, 50 µΩ
                                             coaxial shunt, air-core reactor,
                                             resistor banks ≥120 kJ/event,
                                             blast-cell fab, Ag pads, pulse
                                             transformer, test transformer,
                                             synchronized making switch)
```

## R.3 BUILD ORDER (critical path)

1. **Week 0:** place long-lead POs — test transformer, synchronized making
   switch, press-pack thyristors, Red Pitaya 4-input (M5 §5.4).
2. **Weeks 1-4:** blast cell fabrication (M1 + SPEC-5.3.5), resistor banks,
   reactor — all custom spec sheets.
3. **Weeks 2-4:** order Gate PCB kit (M5 §5.2), build and bring up per
   Module 2 doc; trim thresholds with the bench procedure.
4. **Week 4:** PLC project per Module 3 manual; dry-run the full state
   machine with no energy (bank emulated by a 24 V lamp load).
5. **Week 5:** integration — cell wiring, optics, Red Pitaya calibration
   (Module 3 §3.5.5), run the commissioning checklist §3.8 top to bottom.
6. **Week 6:** link shots (Module 4 §4.5) until PF 0.45-0.50 and 10.0-10.5 kA
   both PASS, then first DUT screening series.

## R.4 VERIFICATION REGISTER (honesty ledger)

Items verified in this design cycle, and items that MUST be checked against
live documents at order time. Nothing unverified is presented as fact.

| ID | Item | Status | Action owner |
|---|---|---|---|
| V-01 | Clamp force: 125 mm bore @ 6 bar → 7.07 kN gross, ≥7 kN net of seal friction | VERIFIED by calc | — |
| V-02 | Relief panel: 320×220 panel on 4× Ø2.5 brass shear pins → ≈65 kPa, inside mandated 35-70 kPa band | VERIFIED by calc | re-calibrate after fabrication per M1 guide |
| V-03 | 74HC221 pulse width: 2.0 kΩ × 15 nF → ~18 µs (0.45·R·C HC family coefficient per datasheet curve) | VERIFIED by formula | confirm on-scope at bring-up |
| V-04 | 74HC221D pin mapping in netlist | **VERIFY vs datasheet** before layout sign-off | hardware engineer |
| V-05 | LM311 strobe pin left NC | VERIFIED against datasheet convention | — |
| V-06 | INA180A2 has no REF pin; level shift via 2×10 k summing + LM4040 2.5 V | VERIFIED by design | — |
| V-07 | PNOZ 750103 terminal letters in diagrams | **VERIFY vs Pilz manual** at wiring | controls engineer |
| V-08 | ProductivitySuite P2-550 is ladder-first; ST is normative spec + rung mapping supplied | VERIFIED limitation | manual §3.4 is the translation |
| V-09 | Red Pitaya native `rp` binding unreliable across OS images → SCPI-over-TCP used | VERIFIED decision | equivalence table in manual §3.5.6 |
| V-10 | KiCad v8 dropped schematic netlist import → netlist delivered as reference; schematic rebuilt per Module 2 doc | VERIFIED limitation | — |
| V-11 | OpenSCAD cannot export STEP → DXF for steel cutting; STEP via FreeCAD import of STL | VERIFIED limitation | M1 render guide |
| V-12 | Analytics pipeline: PF demodulation recovers 0.475±0.01 with 3 % DC residue; Ip ±0.15 %; κ-inversion cross-check ±0.004; DUT shots correctly N/A | VERIFIED by synthetic self-test (reproducible: `mcb_analytics.py --self-test`) | re-run after any edit |
| V-13 | Impedance budget: 23 mΩ = 230²/2.3 MVA; X 19.8-20.4 mΩ (63-65 µH), R 10.4-11.5 mΩ; transformer uk≤4 % = 0.85 mΩ = 3.7 % of budget | VERIFIED by calc | confirm on-site with link shots |
| V-14 | κ = 1.214 at PF 0.475 → prospective peak 17.17 kA; shunt 50 µΩ → 0.86 V inside ±1 V range | VERIFIED by calc | — |
| V-15 | Resistor bank duty: 10 kA² × 11.5 mΩ × 0.1 s ≈ 115 kJ/event → spec ≥120 kJ | VERIFIED by calc | vendor certificate at goods-in |
| V-16 | Press-pack thyristor family (T389N class) availability | **VERIFY live availability**; requirements (≥25 kA I_TSM, ≥1.2 kV) are the contract | procurement |
| V-17 | L78M12CDT footprint vs board rev | **VERIFY** at layout review | hardware engineer |
| V-18 | STEMlab 125-14 4-input variant stock | **VERIFY** at order | procurement |
| V-19 | PF design band 0.45-0.50 (audited Table 17; the 0.15 value seen in one source document was rejected as contradicted by audited data) | VERIFIED against audited source | — |
| V-20 | TC4427A gate driver (used in Rev B) | **ABANDONED** — pinout uncertainty; replaced by discrete Q11-Q13 stage in Rev C. Do not revert without datasheet. | — |

## R.5 KEY DESIGN NUMBERS (single source of truth)

| Quantity | Value | Where used |
|---|---|---|
| Prospective current | 10 kA RMS (+5 %/-0) | everything |
| Test voltage | 230 V AC, 50 Hz (recovery trim 241.5 V) | M4 |
| Source impedance | 23 mΩ (X 19.8-20.4 mΩ, R 10.4-11.5 mΩ) | M4 |
| Source rating | ≥2.3 MVA (transformer ≥2.5 MVA, uk ≤4 %) | M4, SPEC-5.3.8 |
| Power factor | 0.45-0.50 (design point 0.475) | M3 analytics, M4 |
| κ | 1.214 → peak 17.17 kA | M2 thresholds, M3, M5 shunt |
| Shunt | 50 µΩ, ≤12.5 nH, 0.86 V at peak | M5 SPEC-5.3.2 |
| Zero-detection window | ±200 A, ≥1 ms | M2 (LM311), M3 DI-06 |
| Gate pulse | 18 µs (2.0 kΩ/15 nF), ≥1 A into ≤5 Ω | M2 |
| Blast window | 500 ms; no-zero fault at 150 ms | M3 state 5 |
| Recovery-voltage hold | ≥0.1 s after extinction | M4 §4.4 |
| Shot interval floor | ≥180 s (declared on every report) | M3 state 7 |
| Clamp | 125 mm bore, 6 bar, ≥7 kN/side, twin symmetric | M1 |
| Relief pressure | 35-70 kPa band, ≈65 kPa as built | M1 |
| Capture | 125 MS/s, CH A ±1 V, CH B ±20 V, 100 ms, 10 ms pre-trigger | M3 acquire |
| Record | .npz + JSON sidecar + SHA-256 | M3 acquire |

## R.6 REVISION HISTORY

- **Rev 1.0** — 4-role task-force synthesis of the 7 source documents;
  6-phase architecture with verification blocks (`MASTER_BLUEPRINT.md`).
- **Rev 2.0** — Master Blueprint Pro: 12 audit fixes (F1-F12), pin-to-pin
  wiring level, Word-exportable (`MASTER_BLUEPRINT_PRO.md`).
- **Rev 3.0 (this package)** — Rung B production package: true 230 V /
  2.3 MVA source takes precedence over LV capacitor alternatives for any
  compliance claim; five modules written to operational end; analytics
  pipeline verified by synthetic self-test.

---

# RAW SOURCE 2: final_iec60898_impedance_bank_design_hinglish (1).txt

# Final Cross-Verified Design Basis
## IEC 60898-1 Short-Circuit Test ke liye Automated Passive R + XL Impedance Bank
### Simple Hinglish | Safety-first | Cost-conscious | Concept/Engineering Basis — **Not a certification certificate or DIY live-test instruction**

---

## Sabse pehla aur sabse important conclusion

**Original proposal ki sabse badi problem water-cooled resistor nahi, balki 10 kA fault path ko cheap SCR, ordinary contactor, hobby controller aur nominal R/L values se control karne ki soch hai.**
