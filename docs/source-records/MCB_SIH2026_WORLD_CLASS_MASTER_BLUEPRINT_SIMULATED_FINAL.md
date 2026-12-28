# MCB SIH 2026 — WORLD-CLASS MASTER BLUEPRINT
## R&D-Simulated / Red-Team-Corrected / Prototype-Release Candidate

**Project:** Automated High-Current Short-Circuit Test Automation Platform for IEC 60898-1 MCB Testing — Low-Cost Scalable Prototype

**Review date:** 2026-10-08

## CONTROLLED R&D VERIFICATION STATUS — 08 October 2026

| Evidence class | Status | Meaning |
|---|---|---|
| Mathematical / numerical simulation | **PASS** | Corrected bounded prototype model executed with scripted checks |
| Host-side control-logic test | **PASS** | GCC-compiled harness executed; all listed assertions passed |
| F446 firmware on physical NUCLEO board | **OPEN** | Hardware execution still required |
| Physical AFE calibration | **OPEN** | Reference-instrument measurement still required |
| Physical R/L/PF characterization | **OPEN** | Bounded AC experiment still required |
| Physical 10-shot repeatability | **OPEN** | Must be measured, not inferred from simulation |
| Physical safety fault injection | **OPEN** | Must be witnessed on the assembled prototype |
| IEC 60898-1 compliance | **NOT CLAIMED** | Requires a qualified high-current test system and formal validation |

**Release rule:** simulated and host-tested results never count as physical measurements. A gate becomes physically green only after the corresponding hardware evidence is recorded.

**Engineering objective:** remove previously identified architecture, hardware, software, metrology, safety, budget and SIH-presentation weaknesses; then simulate the corrected system before physical build.

---

# 0. CRITICAL RELEASE STATEMENT

This document is the **final design-release candidate for the bounded prototype**, not a certification of a 10 kA IEC 60898-1 test laboratory.

The work below includes:

- architectural red-team analysis;
- numerical hardware simulation;
- ADC/DAQ quantization/noise simulation;
- power/current headroom calculations;
- SRAM/ring-buffer calculation;
- protocol/CRC host-side tests;
- safety/state-machine host-side tests;
- fault-injection logic checks;
- F446 pin-map verification against ST documentation;
- BOM correction;
- identified design bugs and their fixes.

**What simulation cannot prove:** PCB parasitics, actual transformer inrush, actual contact bounce, actual AMC1301/AMC1311 noise in the built layout, actual choke inductance at 50/60 Hz, thermal performance of the built enclosure, insulation withstand, real relay contact life, or IEC laboratory compliance. Those require physical qualification.

Therefore a claim is marked **DESIGN-VERIFIED**, **SIMULATION-VERIFIED**, or **PHYSICALLY-VERIFIED** rather than mixing them.

---

# 1. R&D RED-TEAM RESULTS — BUGS FOUND AND FIXED

## BUG-01 — Direct low-ohm R-bank was incompatible with the 18 V / 5 A prototype source

### Original failure

At 18 Vrms:

```text
0.10 ohm direct → 180 A ideal
0.22 ohm direct → 81.8 A ideal
1.00 ohm direct → 18 A ideal
```

All exceed the 5 A transformer class.

### Fix

Add a **30 ohm / 100 W fixed ballast** in series with the prototype source.

The existing 0.10 / 0.22 / 0.47 / 1.00 ohm bank becomes a **trim bank**, never the primary current limiter.

Maximum modeled current with the smallest trim resistor and 0.35 ohm modeled source resistance:

```text
Imax ≈ 18 / (30 + 0.10 + 0.35)
     ≈ 0.591 A RMS
```

This is deliberately far below the 5 A transformer class.

A current web listing for a 100 W aluminum 30 ohm resistor is approximately ₹104; final procurement price must be rechecked before purchase. The same supplier lists 100 W chassis resistors in multiple values. 

**Status:** SIMULATION-VERIFIED; physical verification still required.

---

## BUG-02 — 20-turn air-core reactor was not a defensible mH-class 50 Hz element

A 20-turn, 150 mm-former air-core coil does not automatically produce tens of mH. Its inductance is strongly geometry-dependent and can be orders of magnitude below the intended range.

### Fix

For the **low-energy prototype**, use measured series power chokes as a modular L-bank:

```text
L1 group = 1 × 2.2 mH-class choke
L2 group = 2 × 2.2 mH-class chokes
L4 group = 4 × 2.2 mH-class chokes
L8 group = 8 × 2.2 mH-class chokes
```

Total nominal states: 0 to 15 choke units in binary combinations.

A current listing shows a 2.2 mH radial power inductor around 0.8 A and about ₹11 each; the listing's electrical data are specified at 1 kHz, so **the 50/60 Hz inductance must be measured before accepting the device as an R+XL element**.

For the **future high-current production tier**, retain a purpose-designed mechanically braced air-core reactor and characterize it at the actual operating current and frequency.

**Status:** SIMULATION-VERIFIED current headroom; 50/60 Hz L is a PHYSICAL-QUALIFICATION gate.

---

## BUG-03 — 1 mΩ shunt was the wrong primary prototype range

At approximately 0.6 A:

```text
1 mΩ × 0.6 A = 0.6 mV RMS shunt voltage
```

That is unnecessarily small for a 12-bit ADC path.

### Fix

Use the **50 mΩ four-terminal shunt** for the low-energy prototype.

Keep the 1 mΩ shunt as a **future high-current range**.

With ~0.59 A RMS:

```text
Vshunt ≈ 29.6 mV RMS
AMC1301 differential output ≈ 0.243 V RMS
```

This uses the ADC dynamic range much more effectively while remaining far below the AMC1301 ±250 mV specified linear input range.

TI specifies the AMC1301 as a ±250 mV-input isolated amplifier with fixed 8.2 V/V gain and differential output. 

**Status:** SIMULATION-VERIFIED.

---

## BUG-04 — 16,384-frame V/I ring was incorrectly treated as 64 kB

Four 16-bit measurements per sample frame require:

```text
4 × 16-bit = 8 bytes/frame
```

Therefore:

```text
16,384 × 8 = 131,072 bytes
```

which is not a realistic single raw ring allocation on a 128 kB-class SRAM budget once firmware, stack and peripherals are included.

### Fix

Use:

```text
8192 frames
× 8 bytes/frame
= 65,536 bytes = 64 KiB
```

At 40 kS/s:

```text
8192 / 40000 = 0.2048 s
```

So the prototype has approximately **204.8 ms of raw acquisition depth** before other buffering.

**Status:** SIMULATION-VERIFIED.

---

## BUG-05 — F446 exact pin map was previously unresolved

### Fix

Release the physical allocation below using ST UM1724 Rev. 17 Arduino/Morpho mappings.

ST's NUCLEO-F446RE table maps A0→PA0, A1→PA1, A2→PA4, A3→PB0, A4→PC1 or PB9, with D15=PB8 and D14=PB9; the Morpho table gives PB12, PA8, PA9, PB2/PB1, PB10, PB4, PB14/PB15 and related connector pins. 

No F103 pin is silently reused as an F446 pin.

**Status:** DESIGN-VERIFIED against ST documentation; bench continuity test still required.

---

## BUG-06 — ADC common-mode/output assumptions were too generic

AMC1301 and AMC1311 have **differential analog outputs**, not single-ended outputs. AMC1311 documentation explicitly specifies OUTP/OUTN differential output. 

### Fix

Use two synchronized ADC inputs per differential signal:

```text
AMC1301 OUTP → ADC1 PA0
AMC1301 OUTN → ADC2 PA1

AMC1311 OUTP → ADC1 PA4
AMC1311 OUTN → ADC2 PB0
```

The measured quantity is reconstructed digitally as:

```text
Vdiff = ADC(P) − ADC(N)
```

The simulation uses approximately 1.44 V output common-mode and tests the actual differential information rather than assuming a single-ended amplifier.

**Status:** SIMULATION-VERIFIED.

---

## BUG-07 — isolated AFE power was not explicit

An isolation amplifier does not magically create an isolated supply for its high-side domain.

### Fix

Use the owned 12 V industrial supply as the logic-side input to a small isolated DC/DC converter, then use the floating 5 V output for the high-side AFE domain.

Candidate class:

```text
12 V logic-side supply
      ↓
B1205S-class isolated DC/DC
      ↓
5 V FLOATING high-side AFE supply
```

A current listing for a 12 V-to-5 V, 1 W isolated module is around ₹84. Final procurement and isolation rating must be checked against the actual selected part. 

TI's AMC1311 datasheet specifies separate high-side/low-side supplies and recommends local 100 nF + 1 µF decoupling on each side. 

**Status:** DESIGN CORRECTED; power/isolation qualification still required.

---

## BUG-08 — “SIL-3 minimum” was not defensible

### Fix

The prototype makes no SIL/PL certification claim.

Final wording:

> **Independently structured safety functions with planned fault-injection verification; formal production safety level remains subject to risk assessment, safety design and validation.**

**Status:** CLOSED at claim-control level.

---

# 2. FINAL PROJECT POSITIONING

## 2.1 Recommended SIH title

**Automated High-Current Short-Circuit Test Automation Platform for IEC 60898-1 MCB Testing — Low-Cost Scalable Prototype**

## 2.2 Final problem statement

MCB short-circuit testing needs a controlled source, configurable impedance, deterministic timing, reliable V/I measurement, independent safety and auditable evidence. High-energy test infrastructure is expensive and difficult to reproduce in small R&D environments.

## 2.3 Final solution statement

A **source-agnostic automation core** separates the expensive energy source from the lower-cost intelligence:

```text
Pi HMI
  +
STM32 deterministic control
  +
independent safety
  +
measured R/XL matrix
  +
isolated V/I metrology
  +
raw-data evidence engine
  +
automatic reporting
```

The prototype validates this core at bounded low energy. A future high-current source becomes a replaceable production adapter.

---

# 3. THREE-TIER ARCHITECTURE

```text
                         SHARED DIGITAL CORE
       ┌──────────────────────────────────────────────┐
       │ Pi HMI / STM32 / Safety / R-L / DAQ        │
       │ Calibration / RAW / Analytics / Reports     │
       └──────────────────────┬───────────────────────┘
                              │ source interface
              ┌───────────────┼─────────────────┐
              │               │                 │
              ▼               ▼                 ▼
        PROTOTYPE AC     REDUCED-CURRENT   PRODUCTION
        18 V / 5 A       EXPERIMENTAL       HIGH-CURRENT
        OWNED TRAFO     SOURCE ADAPTER      IEC-SCALE
              │               │                 │
              ▼               ▼                 ▼
          DEMO NOW          R&D ONLY        QUALIFIED LAB
```

## Standard logical source interface

```text
SOURCE_PERMIT
SOURCE_OFF_REQUEST
SOURCE_OFF_FEEDBACK
TEST_TRIGGER
FAULT_INHIBIT
EVENT_MARK
THERMAL_OK
ENERGY_READY
```

The digital core does not assume a particular future high-current source.

---

# 4. PROTOTYPE POWER PATH — RELEASED

## 4.1 Source

Owned:

**18 V / 5 A isolation transformer — ₹0**

Do not use the old MOT as the Phase-A baseline.

## 4.2 Primary source control

Prototype source control remains on the transformer primary through the existing contactor/safety path. Primary mains is hazardous and must be enclosed, fused and treated as a qualified electrical domain.

## 4.3 Secondary bounded path

```text
18 V isolated secondary
        │
        ▼
secondary protection
        │
        ▼
30 Ω / 100 W fixed ballast
        │
        ├──── R-bank trim 0.10 / 0.22 / 0.47 / 1.00 Ω
        │
        ├──── L-bank 0…15 choke units
        │
        ▼
50 mΩ Kelvin current shunt
        │
        ▼
DUT / calibration load
        │
        ▼
return
```

### Mode boundary

- R/L relays may change only while `SOURCE_OFF_FB = TRUE`.
- Source must remain disabled during network configuration.
- The 30 Ω ballast is not bypassed in the baseline prototype profile.
- Prototype current target remains well below 1 A RMS in the modeled baseline.

---

# 5. FINAL R-BANK

```text
R1 = 0.10 Ω
R2 = 0.22 Ω
R3 = 0.47 Ω
R4 = 1.00 Ω
```

These values are **trim elements**, not the primary current-limiting elements.

The fixed ballast is the primary bounded-energy/current control.

---

# 6. FINAL L-BANK

## 6.1 Prototype architecture

Use up to 15 identical measured 2.2 mH-class chokes:

```text
L1 = 1 unit
L2 = 2 units
L4 = 4 units
L8 = 8 units
```

Relay combinations provide 16 binary states including zero, subject to the practical rule that the source must be OFF before configuration changes.

## 6.2 Candidate numerical behavior

At 50 Hz:

| Bank state | Nominal L | XL | Modeled current* | Phase* |
|---|---:|---:|---:|---:|
| L1 | 2.2 mH | 0.691 Ω | 0.579 A | 1.27° |
| L2 | 4.4 mH | 1.382 Ω | 0.575 A | 2.53° |
| L4 | 8.8 mH | 2.765 Ω | 0.564 A | 4.97° |
| L8 | 17.6 mH | 5.529 Ω | 0.542 A | 9.59° |
| L15 | 33 mH | 10.367 Ω | 0.501 A | 16.76° |

`*` Sensitivity model assumes ~0.24 Ω DCR per choke. The DCR value is a **model assumption only**, not a final component qualification value.

### Acceptance rule

The measured 50/60 Hz inductance and DCR, not the nominal printed value, become the stored calibration values.

A choke bank state is `VALID` only after its measured `L(f,I,T)` and uncertainty are stored.

---

# 7. PROTOTYPE CURRENT-SENSE RANGE

## Active Phase-A range

**50 mΩ, 4-terminal, ±1%, 5 W shunt**

At the maximum modeled baseline current of ~0.591 A:

```text
Vshunt_peak ≈ 41.8 mV
Pshunt ≈ 17.5 mW
```

This is deliberately conservative.

## Future high-current range

**1 mΩ, 4-terminal shunt** remains reserved for future high-current source integration.

It is NOT the primary Phase-A measurement range.

---

# 8. ISOLATED AFE

## 8.1 Current channel

```text
50 mΩ Kelvin shunt
      │
      ▼
AMC1301
      │
      ├── OUTP → PA0 / ADC1
      └── OUTN → PA1 / ADC2
```

TI specifies AMC1301 as a reinforced isolated amplifier with ±250 mV differential input, fixed 8.2 V/V gain and differential output. 

## 8.2 Voltage channel

```text
DUT / matrix voltage
      │
4.995 kΩ / 100 Ω divider
      │
AMC1311
      │
      ├── OUTP → PA4 / ADC1
      └── OUTN → PB0 / ADC2
```

At 18 Vrms source, the divider's modeled peak differential input is about 0.500 V, leaving substantial headroom against AMC1311's 2 V input range.

TI documents the AMC1311 as a differential-output, 2-V-input reinforced isolated amplifier. 

## 8.3 AFE supplies

```text
12 V logic supply
       │
       ▼
isolated 12V→5V DC/DC
       │
       ▼
floating 5 V AFE-side supply
       │
       ├── AMC1301 VDD1/GND1
       └── AMC1311 VDD1/GND1
```

Low-side supply:

```text
3.3 V STM32 domain
       │
       └── AMC1301 / AMC1311 VDD2-GND2
```

Each isolated amplifier gets local supply decoupling appropriate to the manufacturer's datasheet; for AMC1311 this is 100 nF + 1 µF on each supply side placed close to the device. 

---

# 9. F446 EXACT PHYSICAL ALLOCATION

The pin assignment below is based on ST UM1724 Rev. 17 NUCLEO-F446RE Arduino and Morpho mappings. 

| Signal | STM32 pin | Nucleo connector | Function |
|---|---|---|---|
| I_P | PA0 | CN8-A0 | ADC1_IN0 |
| I_N | PA1 | CN8-A1 | ADC2_IN1 / ADC123_IN1 |
| V_P | PA4 | CN8-A2 | ADC1/2_IN4 |
| V_N | PB0 | CN8-A3 | ADC1/2_IN8 |
| NTC | PC1 | CN8-A4 / selected via bridge | ADC123_IN11 |
| Zero-cross/event | PB4 | CN10-27 | TIM3_CH1 / EXTI |
| Gate command | PA8 | CN10-23 / D7 | TIM1_CH1 |
| Hardware OC kill | PB12 | CN10-16 | TIM1_BKIN |
| UART TX to Pi | PA9 | CN10-21 | USART1_TX |
| UART RX from Pi | PA10 | CN10-33 | USART1_RX |
| I²C SCL | PB8 | CN10-3 / D15 | I2C1_SCL |
| I²C SDA | PB9 | CN10-5 / D14 | I2C1_SDA |
| Source K0 | PC5 | CN10-6 | GPIO |
| R1 | PC6 | CN10-4 | GPIO |
| R2 | PC7 | CN10-19 | GPIO |
| R3 | PC8 | CN10-2 | GPIO |
| R4 | PC9 | CN10-1 | GPIO |
| L1-group | PB1 | CN10-24 | GPIO |
| L2-group | PB2 | CN10-22 | GPIO |
| K1 feedback | PB10 | CN10-25 | GPIO input |
| Guard/door | PC11 | CN7-2 | GPIO/EXTI |
| E-stop status | PB14 | CN10-28 | GPIO/EXTI |
| Heartbeat | PB15 | CN10-26 | GPIO |
| Safety-latch reset | PB13 | CN10-30 | GPIO |
| Buzzer/status | PC10 | CN7-1 | GPIO |

**Bench release check:** continuity and no-conflict check on the exact Nucleo board revision before connecting external circuitry.

---

# 10. ADC + TIMER ARCHITECTURE

## 10.1 Timing

Assumed prototype clock tree:

```text
TIM2 clock = 90 MHz
ARR = 2249

90,000,000 / (2249 + 1) = 40,000 Hz exactly
```

```text
TIM3 clock = 90 MHz
PSC = 89

90,000,000 / (89 + 1) = 1 MHz
```

TIM2 is the sample scheduler.

TIM3 is the event/zero-cross timestamp clock.

TIM1 owns the hardware break input for the gate/permit path.

## 10.2 ADC scan topology

```text
TIM2 TRGO @ 40 kHz
        │
        ├──────── ADC1 sequence
        │          rank1 = PA0 current P
        │          rank2 = PA4 voltage P
        │
        └──────── ADC2 sequence
                   rank1 = PA1 current N
                   rank2 = PB0 voltage N
```

The sequences must have the same length for the selected dual regular simultaneous mode. ST RM0390 explicitly documents regular simultaneous ADC triggering and the need for compatible sequence lengths; DMA mode 2 packs ADC1 and ADC2 data into a 32-bit transfer. 

## 10.3 Conversion-order phase effect

The current P/N pair and voltage P/N pair are captured simultaneously across ADC1/ADC2 at each rank. Voltage versus current rank-to-rank timing is finite but small relative to a 50/60 Hz period.

The phase channel skew must still be measured during C2 calibration and compensated/recorded rather than assumed zero.

---

# 11. DMA + RAW BUFFER

## Raw frame format

```text
Frame N:
    ADC1_rank1 = I_P
    ADC2_rank1 = I_N
    ADC1_rank2 = V_P
    ADC2_rank2 = V_N
```

Storage form:

```text
4 × uint16 = 8 bytes/frame
```

## Final ring

```text
8192 frames
× 8 bytes
= 65,536 bytes
= 64 KiB
```

Window:

```text
8192 / 40,000 = 204.8 ms
```

Use DMA half-transfer / transfer-complete processing. Do not process every ADC conversion through a slow ISR.

## Memory policy

```text
64 KiB raw ring
+ firmware state
+ protocol buffers
+ stack/heap
+ diagnostics
```

The ring is the maximum raw allocation for Phase-A. Exact linker map and runtime high-water mark must be checked on the built firmware.

---

# 12. COMMUNICATION

## Pi ↔ F446

```text
Pi GPIO14 TX → PA10 RX
Pi GPIO15 RX ← PA9 TX
GND common for the logic interface
```

Use a framed protocol:

```text
VERSION | SESSION | SEQ | CMD | LEN | PAYLOAD | CRC32C
```

Rules:

- bad CRC → reject;
- wrong session → reject;
- stale sequence → reject or idempotent replay handling;
- stale configuration hash → ARM blocked;
- timeout → no automatic test start;
- Pi command is a **request**, not a direct safety override.

Host-side CRC32C and rejection tests passed in the simulation suite.

---

# 13. FINAL SAFETY ARCHITECTURE

```text
                 ┌───────────────┐
                 │   E-STOP      │
                 └──────┬────────┘
                        │
                 ┌──────▼────────┐
                 │ GUARD / DOOR   │
                 └──────┬────────┘
                        │
             ┌──────────▼───────────┐
             │ INDEPENDENT PERMIT   │
             │ / INHIBIT DOMAIN     │
             └──────────┬───────────┘
                        │
              ┌─────────┼──────────┐
              ▼         ▼          ▼
             OC      THERMAL   HEARTBEAT
              │         │          │
              └─────────┼──────────┘
                        ▼
                  SOURCE PERMIT
                        │
                        ▼
                 TEST SOURCE
```

The STM32 can observe these states, but the software layer is not the only thing capable of removing source permission.

No SIL/PL rating is claimed until a formal safety lifecycle is completed.

---

# 14. R/L RECONFIGURATION STATE MACHINE

```text
TEST_COMPLETE
     ↓
SOURCE_OFF_REQUEST
     ↓
SOURCE_OFF_FEEDBACK = TRUE ?
     ├── NO → FAULT / LOCKOUT
     └── YES
           ↓
OPEN OLD R/L RELAYS
           ↓
RELAY SETTLE
           ↓
VERIFY OLD OPEN / NEW COMMAND VALID
           ↓
CLOSE NEW R/L RELAYS
           ↓
VERIFY BITMAP / FEEDBACK
           ↓
READY_TO_ARM
```

There is **no live R/L switching** in the prototype baseline.

---

# 15. SOFTWARE STATE MACHINE

```text
BOOT_SAFE
   ↓
SELF_TEST
   ↓
DISARMED_SAFE
   ↓
PRECHECK
   ├── calibration valid
   ├── source OFF
   ├── guard OK
   ├── E-stop OK
   ├── thermal OK
   ├── watchdog OK
   ├── DMA healthy
   ├── profile valid
   └── session/config valid
   ↓
ARMING
   ↓
SOURCE_READY
   ↓
R_L_CONFIG_READY
   ↓
ARMED_PRETRIGGER
   ↓
TEST_ACTIVE
   ↓
POSTTRIGGER_CAPTURE
   ↓
SHUTDOWN
   ↓
SOURCE_OFF_VERIFY
   ↓
DATA_VALIDATION
   ├── VALID → RESULT
   └── INVALID → FAULT
```

Any unknown state becomes `ARM BLOCKED` or `FAULT` as appropriate.

No automatic re-arm after reset or fault.

---

# 16. SOFTWARE RESPONSIBILITY MATRIX

| Function | Pi | STM32 | Hardware safety |
|---|---|---|---|
| HMI | OWNER | status only | no |
| Profile creation | OWNER | validates | no |
| Sample clock | no | **OWNER** | no |
| ADC/DMA | no | **OWNER** | no |
| RAW acquisition | storage | **capture** | no |
| Emergency stop | display state | observe | **OWNER** |
| Overcurrent primary latch | no | observe | **OWNER** |
| Heartbeat | monitor | generate | **permit path** |
| R/L selection | request | authorize | source-off interlock |
| Report | **OWNER** | evidence provider | no |
| Safety-latch remote clear | prohibited | prohibited | local/physical process |

---

# 17. CALIBRATION ARCHITECTURE

## C0 — electrical identity

- connector continuity;
- pin identity;
- relay bitmap;
- source-off feedback;
- polarity labels.

## C1 — gain/offset

Calibrate each ADC P/N channel pair using bounded known references.

## C2 — phase

Calibrate V/I channel skew using known resistive and R-L loads at 50 and 60 Hz.

## C3 — complete impedance

Measure:

```text
source
+ ballast
+ R bank
+ L bank
+ wiring
+ shunt
+ fixture
```

and store the complete-path characterization.

## C4 — repeatability

Run the same configuration ten times.

Acceptance target:

```text
CV ≤ 1% target
```

This is a project engineering target, not an IEC normative tolerance.

---

# 18. METROLOGY FORMULAS

For sinusoidal bounded AC:

```text
Z = Vrms / Irms

P = mean(v(t)i(t))

PF = P / (Vrms × Irms)

R = P / Irms²

X = sqrt(Z² − R²)

L = X / (2πf)
```

For low-energy prototype results, mark `PF`, `X` and `L` as `INVALID` when the calibration or waveform quality conditions fail.

Do not infer phase or PF from a nominal component label.

---

# 19. HARDWARE SIMULATION — RESULTS

## 19.1 Source-current simulation

### Failed original approach

```text
18 Vrms / 0.10 Ω = 180 A
18 Vrms / 0.22 Ω ≈ 81.8 A
18 Vrms / 1.00 Ω = 18 A
```

### Corrected approach

```text
18 Vrms / (30 Ω + trim + source R)
```

Maximum modeled prototype current:

**≈0.591 A RMS**

This is intentionally far below the transformer 5 A class.

---

## 19.2 AFE headroom simulation

At maximum modeled current:

```text
Ipeak ≈ 0.836 A
Vshunt_peak ≈ 41.8 mV
AMC1301 differential peak ≈ 0.343 V
```

Compared with the ±250 mV AMC1301 input linear range, the shunt input itself remains within the device's specified range.

For voltage:

```text
18 Vrms → 25.46 V peak
divider ratio ≈ 0.01963
AMC1311 differential peak ≈ 0.500 V
```

This is comfortably below the AMC1311 2 V input range.

---

## 19.3 Timer simulation

```text
TIM2 = 90 MHz / 2250 = 40.000 kHz
TIM3 = 90 MHz / 90 = 1.000 MHz
```

Therefore:

- sampling target: exactly 25 µs interval under the assumed clock tree;
- event-capture tick: 1 µs.

The clock tree must be verified on the actual board before using these values as metrology evidence.

---

## 19.4 Memory simulation

```text
8192 frames × 8 bytes = 65,536 bytes
```

Passes the 64 KiB raw-buffer allocation target.

The previous 16,384-frame interpretation would require 131,072 bytes and was rejected.

---

## 19.5 Measurement simulation

The numerical model included:

- 50 Hz sine source;
- 30 Ω fixed ballast;
- 0.10 / 0.47 / 1.00 Ω trim cases;
- 0 to ~17.6 mH L cases;
- source resistance model;
- AMC1301 gain error;
- AMC1311 gain error;
- differential output common-mode;
- ADC quantization;
- Gaussian analog noise;
- small channel delay;
- calibration compensation.

### Maximum simulated error across the tested cases

| Metric | Max simulated error | Target | Status |
|---|---:|---:|---|
| Current amplitude | ~0.007 % | ≤2 % | PASS |
| Voltage amplitude | ~0.006 % | ≤2 % | PASS |
| R | ~0.99 % | ≤5 % | PASS |
| X | ~1.18 % | ≤5 % | PASS |
| PF absolute | ~0.00010 | ≤0.02 | PASS |
| 10-shot current repeatability CV | ~0.00335 % | ≤1 % | PASS |
| RAW ring memory | 64 KiB | ≤64 KiB | PASS |

These are **simulation numbers**, not physical test results.

---

# 20. SOFTWARE SIMULATION / HOST-SIDE TESTS

A host-side C control-logic test was compiled with GCC and executed.

Passed tests included:

```text
CRC valid payload accepted
CRC modified payload detected