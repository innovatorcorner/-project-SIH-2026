# PCB-1 Engineering Analysis — Pasted text (8)

**Review date:** 15 November 2026  
**Source:** `Pasted text(8).txt` (829 physical lines; complete text inspected)  
**Scope of this review:** specification/architecture audit, official-source component checks, first-order calculations, provisional architecture and release gates.  
**Not performed:** schematic/netlist review, exact MPN BOM sign-off, SPICE simulation, thermal FEA, PCB layout, firmware implementation, physical test, calibration, or safety validation. The uploaded file is an engineering instruction/specification, not a complete schematic or a complete manufacturer-backed BOM.

---

## 1. Executive verdict

**Status: IN PROGRESS — REQUIREMENTS / ARCHITECTURE NOT YET LOCKED.**

The file defines a single-phase 50 Hz MCB current-injection demonstrator with a 3–100 A AC RMS operating range, 8–15 V AC secondary, up to 20 V AC no-load provisional, 230 V AC primary, external high-current power compartment, external Kelvin shunt + AMC1301 metrology, independent CT protection, AMC1311B voltage sensing, hardware comparator/latch, dedicated watchdog, two series power contactors with mirror-NC feedback, and a hardwired safety permit chain.

The overall separation of low-voltage control from the high-current test assembly is sound as a system-level direction. The specification is not yet design-ready because several decisions are internally ambiguous or depend on missing source, transformer, load, sensor, contactor and safety data.

**Do not label this apparatus an IEC 60898-1 short-circuit breaking-capacity tester.** An 8–15 V, 100 A source is a low-voltage current-injection / trip-pickup demonstrator for selected devices and test conditions. It does not reproduce the MCB rated-voltage short-circuit test circuit or demonstrate a 6 kA / 10 kA / 25 kA breaking capacity. IEC 60898-1's published scope covers AC MCBs up to 440 V between phases, 125 A rated current and 25,000 A rated short-circuit capacity; those scope limits are not capabilities conferred on this prototype. Official scope: https://webstore.iec.ch/en/publication/66269

---

## 2. Source requirements captured without changing their meaning

### 2.1 Locked decisions in the uploaded specification

| ID | Requirement | Source lines | Treatment |
|---|---|---:|---|
| R-01 | Single-phase, 50 Hz for Rev-A; three-phase later | 126–128 | Locked |
| R-02 | Current range 3–100 A AC RMS | 129, 136 | Locked as system requirement; current sensor implementation open |
| R-03 | 8–15 V AC secondary; up to 20 V AC no-load | 130–131 | Locked/provisional boundary |
| R-04 | 230 V AC, 50 Hz primary | 132 | Locked |
| R-05 | Transformer tap selection | 134 | Required function |
| R-06 | R-L impedance bank for current / PF control | 135 | Required function; values/topology open |
| R-07 | External four-terminal Kelvin shunt + AMC1301 | 137 | Locked sensor approach; shunt value/MPN/open |
| R-08 | Separate CT, permanent burden, independent hardware OC | 138, 140 | Locked approach; CT/threshold/latch details open |
| R-09 | AMC1311B + external divider for isolated voltage measurement | 139 | Locked approach; divider topology/value open |
| R-10 | Configurable trip reference, readback and safe-start validation | 141 | Required; implementation open |
| R-11 | Dedicated HW watchdog; CD74HC123 alone prohibited | 142 | Locked constraint |
| R-12 | Two series power contactors in test-current path | 143 | Locked architecture |
| R-13 | Each contactor must provide built-in mirror-NC feedback | 144–145 | Locked constraint; exact contactor MPN open |
| R-14 | CA2KN22B7 prohibited as main current contactor | 146 | Locked exclusion |
| R-15 | No ordinary flyback diode on 24 V AC coil; no DC economizer for AC coil | 147–148 | Locked constraints |
| R-16 | Transformer-specific threshold, fuse and contactor sizing | 149–151 | Locked constraints |
| R-17 | Isolated voltage waveform is the zero-cross source; H11AA1 only source-present if needed | 152–154 | Locked constraint |
| R-18 | No high-current shunt path on PCB-1; high-current heat/magnetic field kept away | 155–156 | Locked board boundary |
| R-19 | Do not use XPSUAF13AP unless justified | 157 | Locked exclusion condition |
| R-20 | Do not merge old Rev-G 18 V / 5 A / 50 mΩ / 1.2 A settings | 160 | Locked exclusion |
| R-21 | Do not use old 3 A / 100 A dual-range shunt architecture | 161 | Locked exclusion |

### 2.2 Provisional defaults

The file labels these as provisional, not verified design inputs: 50 Hz single-phase; 3–100 A RMS; 8–15 V AC secondary and up to 20 V no-load; unknown transformer impedance/regulation and test load; generic 10 A MCB; ambient 0 to +55 °C; enclosure up to +65 °C; altitude up to 1000 m; pollution degree 2; 24 V DC control; separate 24 V AC contactor-coil supply; 12/5/3.3 V rails as needed; 1–5 s test duration; 60 s cooling interval; 10 shots/hour; ±2% current and voltage accuracy target; 110% of selected test current as a default configurable OC threshold; no PL e / SIL 3 claim. Source lines 166–202.

**Important distinction:** a “locked design decision” locks the requirement, not the engineering proof. A 100 A target does not establish that a transformer, contactor, resistor bank, CT, shunt, cable or enclosure can safely support it.

---

## 3. Critical specification conflicts and corrections needed

### F-01 — “50 Hz only” conflicts with “microwave/inverter-type transformer”

The source says the first revision is single-phase 50 Hz but also says to use a “microwave/inverter-type step-down transformer” (lines 127–133). This phrase conflates two different source arrangements:

- A conventional laminated microwave oven transformer (MOT) is a line-frequency transformer and could potentially be rewound, subject to core, copper, insulation, VA and thermal limits.
- An inverter microwave oven uses an electronic inverter supply; its transformer is not automatically a 230 V / 50 Hz transformer. Panasonic describes inverter technology as replacing the conventional transformer/capacitor arrangement with an inverter circuit board: https://www.panasonic.com/mea/en/support/frequently-asked-questions/microwave-ovens.html

**Required design correction:** Rev-A must specify a conventional 50 Hz laminated transformer with a documented primary/secondary rating, or explicitly define the inverter's output waveform/frequency and redesign the measurement, control, protection and test method for that source. Do not connect an inverter transformer to 50 Hz mains by assumption.

### F-02 — The shunt rule is internally incomplete

The spec requires a 3–100 A current-range selection system (lines 129, 136, 362–369) but explicitly prohibits the old dual-range shunt architecture (line 161). These statements can coexist only if the current range is implemented without reusing the prohibited two-shunt arrangement.

**Proposed direction for evaluation, not yet approved:** one external universal Kelvin shunt, with two simultaneous low-voltage signal-gain paths after the AMC1301 (low gain for high current; high gain for low current), or a verified programmable-gain stage on the isolated amplifier output side. This avoids switching the high-current shunt itself. It still requires a shunt value, pulse/thermal rating, offset/error budget, gain-path linearity, overrange behavior and range-selection interlock. No shunt value is locked by this file.

### F-03 — PCB-1 board boundary is ambiguous

The file describes PCB-1 as the hardware controller but also asks PCB-1 to contain current/voltage measurement modules, isolation barrier, signal conditioning and ADC inputs (lines 273–317). It simultaneously says the shunt/high-current path must remain off-board (lines 110–115, 155–156).

**Required correction:** issue a formal board-boundary drawing. Recommended allocation for a two-board implementation:

- **PCB-1:** STM32 carrier, hardware permit logic, OC latch interface, watchdog, reset supervision, low-voltage relay/contactor drivers, feedback inputs, ADC input receiver/filtering, Pi isolated communications, status/test points.
- **External power compartment:** transformer, secondary busbars, current shunt, CT, R/L bank, tap switching, main contactors, protective devices and DUT wiring.
- **Measurement front-end:** AMC1301/AMC1311B high-side circuits and isolated power on a dedicated analog module/PCB-2 if required by physical segregation. Its isolation-domain and connector mapping must be explicit.

This is a proposed boundary, not a hidden change to the source requirements. If the project is intentionally one-board-only, the source must say so and define all isolation and physical segregation zones.

### F-04 — “Current range selection” does not specify how 3–100 A is physically produced

A test-current setpoint is not achieved by setting a digital number. It depends on loaded transformer secondary voltage, transformer winding resistance/leakage reactance, external wiring, R/L bank, shunt, DUT impedance and the selected tap. The source has no transformer impedance, regulation, R/L values or source curve (lines 176–180).

**Required correction:** calculate each test recipe from measured/approved transformer profile and measured R/X states; inhibit operation where the requested current cannot be achieved with the allowed voltage/current/thermal envelope. Use measured current for closed-loop or verified open-loop control as the architecture allows. Do not use nominal no-load voltage as the operating voltage.

### F-05 — Dual contactor requirement has no defined switching location or duty

The source requires two series power contactors in the test-current path (lines 143–145, 376–403), but does not say whether they are on transformer primary or 8–15 V secondary, nor whether they must open while the full 100 A current is still flowing during an abort.

This decision changes the contactor utilization category, coil, making/breaking duty, mirror-contact product variant, wiring, transient suppression and protection coordination. Transformer switching is AC-6a under IEC 60947-4-1; resistive/slightly inductive duty is AC-1. Schneider's published utilization-category guide explicitly defines AC-6a as transformer switching: https://productinfo.se.com/tesysgigainstallationguide/tesys-giga-series-giga-contactors-and-giga-thermal-overload-relays-installation-guide/English/TeSys%E2%84%A2%20Giga%20Series%20Giga%20Contactors%20and%20Giga%20Thermal%20Overload%20Relays%20Installation%20Guide_0000447511.xml/%24/PanGu_LoadsCPT_0000507717

**Required correction:** define primary/secondary location, continuous current, make current, break current, PF/X/R, normal opening sequence, fault-abort duty, number of operations/hour and short-circuit coordination before selecting contactors.

### F-06 — Safety relay, contactor feedback and safety level are not a finished safety design

Two series contactors and mirror-NC feedback are appropriate design requirements, but do not automatically create a certified PL/SIL safety function. Siemens defines a mirror contact as an auxiliary NC contact that cannot be closed simultaneously with an NO main contact, and distinguishes this from positively guided relay contacts: https://support.industry.siemens.com/cs/attachments/109807687/109807687_Contactors_in_safety_applications_V11_en.pdf

**Required correction:** exact contactor order codes must have manufacturer-confirmed mirror-NC contacts. E-stop, guard, thermal cut-out, watchdog, OC latch, reset and contactor feedback must be represented in a hardwired truth table and fault-response analysis. Do not substitute a generic relay NC contact for mirror feedback.

### F-07 — A 110% threshold cannot be applied without a waveform/peak definition

The source gives a default of 110% of selected test current (lines 198–200) but the comparator sees an instantaneous AC waveform. It must not compare a peak waveform directly to 110% of RMS.

For a current waveform with crest factor `CF = Ipeak / Irms`:

`Itrip_peak = CF × 1.10 × Itest_rms`

Example only: if `Itest = 100 A RMS` and the validated waveform crest factor is 1.5, the nominal trip peak is 165 A. This is a calculation example, not an approved limit. CT ratio error, burden error, CT saturation, comparator offset, hysteresis, reference tolerance, temperature, fault asymmetry and response time must be included. A single fixed threshold for all transformers is expressly prohibited (line 149).

### F-08 — “Independent” OC is only independent if the reference and trip path fail safe

A separate CT and hardware comparator/latch provide a distinct sensing/trip path from metrology. However, if the trip threshold is generated by the STM32 DAC, the setting authority still depends on MCU-controlled hardware. A corrupted DAC code, wrong transformer profile or analog reference fault could weaken protection.

**Required correction:** use a bounded threshold architecture. The programmable setting may select a validated profile limit, but a separately defined hardware absolute ceiling / invalid-reference inhibit must prevent an unsafe threshold. DAC readback, power-up default, profile CRC/version and invalid-state behavior must be specified. MCU firmware must not be able to mask/reset an active hardware OC condition.

### F-09 — Transformer VA and winding data are essential to any 100 A claim

At the stated secondary operating envelope:

- `S = V2 × I2` gives 8 V × 100 A = **800 VA**.
- 15 V × 100 A = **1,500 VA**.
- Ideal primary current at 230 V is approximately 3.48–6.52 A, before transformer losses, magnetizing current, regulation and inrush.

This is not a claim that the proposed transformer can supply 100 A. The transformer must be explicitly rated for the selected duty and test pulse repetition. If its 100 A rating is short-time only, its time-current and cooling curve must be documented.

### F-10 — 24 V AC coil suppression must be device-specific

The specification correctly prohibits a plain flyback diode across a 24 V AC coil and prohibits a DC economizer on an AC coil (lines 147–148). The final solution must use the contactor manufacturer's recommended RC/MOV/suppressor intended for the exact AC coil voltage and frequency. The coil's inrush VA, sealed VA, pickup/dropout voltage and release-time effect must be measured or datasheet-verified.

---

## 4. First-order electrical calculations

### 4.1 Source power envelope

| Secondary voltage | Secondary current | Apparent power |
|---:|---:|---:|
| 8 V RMS | 100 A RMS | 800 VA |
| 15 V RMS | 100 A RMS | 1,500 VA |
| 8 V RMS | 3 A RMS | 24 VA |
| 15 V RMS | 3 A RMS | 45 VA |

The 100 A capability therefore implies a transformer/source in the 0.8–1.5 kVA class for those tap voltages, unless 100 A is explicitly a short-time pulse rating with a justified duty curve. The source file does not supply a transformer model, VA rating, winding data or duty curve.

### 4.2 Ideal primary-current estimate

`I1_ideal = S / V1`

At 230 V primary:

- 800 VA → 3.48 A ideal.
- 1,500 VA → 6.52 A ideal.

Real primary current and fuse/contactor size cannot be finalized from this calculation. Magnetizing inrush, transformer regulation, efficiency, winding temperature and fault current remain unknown.

### 4.3 Required load impedance envelope

Ignoring transformer impedance and other series elements:

`|Ztotal| = Vsecondary / Itest`

Examples:

- 8 V / 100 A = 0.080 Ω.
- 15 V / 100 A = 0.150 Ω.
- 8 V / 3 A = 2.667 Ω.
- 15 V / 3 A = 5.000 Ω.

Thus the idealized impedance envelope from these extreme combinations is 0.08–5 Ω. The real R/L selector must account for transformer winding impedance, leads, shunt, contactors and DUT. This calculation alone does not choose R or L.

For a specified PF:

`R = |Z| × PF`  
`XL = |Z| × sqrt(1 − PF²)`  
`L = XL / (2πf)`

At 50 Hz, the exact R/L values are profile-dependent. The source does not specify target PF bands, transformer X/R, actual test waveform or available selector steps, so a final R/L bank cannot be calculated yet.

### 4.4 Current protection threshold

For a sinusoidal current, `CF ≈ 1.414`; for a non-sinusoidal/asymmetric waveform the actual crest factor must be measured or specified. Using the provisional 110% RMS setting:

`Itrip_peak = 1.10 × Itest_rms × CF`

At 100 A RMS and CF = 1.5, the example threshold is 165 A peak. The CT and comparator must remain accurate and unsaturated through the legitimate test waveform and still trip on the defined fault waveform. CT first-cycle DC offset and X/R data are therefore mandatory.

### 4.5 Sampling and phase

The uploaded specification does not lock a sample rate, ADC filter, ADC channel map or timing error budget. A final design must define:

- synchronous sampling of voltage and current;
- sample frequency and anti-alias filter;
- ADC sample time/source impedance and settling;
- AMC1301 versus AMC1311B delay/phase matching at 50 Hz;
- zero-cross interpolation and phase calibration;
- raw sample retention and dropped-sample detection.

A numerical sample rate must not be copied from the old Rev-G baseline without a formal change-control decision.

---

## 5. Official component checks — verified facts and limits

### 5.1 TI AMC1301 — current metrology

Official datasheet: https://www.ti.com/lit/ds/symlink/amc1301.pdf (Rev. G, April 2023).

Verified from TI:

- ±250 mV linear input range.
- Fixed gain 8.2 V/V.
- Maximum input offset ±0.2 mV at 25 °C; maximum offset drift ±3 µV/°C.
- Maximum gain error ±0.3%; maximum nonlinearity 0.03%.
- 3.3 V operation on high and low sides.
- Reinforced isolation component certifications; working-voltage conditions must be checked in the exact datasheet and not inferred from the 5 kV dielectric test figure.
- Differential analog output (OUTP/OUTN), not a single-ended output.

**Integration implication:** a 4-terminal shunt and Kelvin wiring are necessary; the shunt value and pulse rating are not yet selected. OUTP/OUTN must be processed as a differential pair, either by matched analog subtraction or by simultaneous ADC sampling and digital subtraction. Do not connect the two output pins together or assume one pin is ground.

### 5.2 TI AMC1311B — voltage metrology

Official datasheet: https://www.ti.com/lit/ds/symlink/amc1311.pdf (Rev. C, June 2022).

Verified from TI:

- High-impedance input linear range is −0.1 V to +2 V; fixed gain 1.
- AMC1311B maximum offset ±1.5 mV, maximum gain error ±0.2%, maximum offset drift ±10 µV/°C and maximum nonlinearity 0.04%.
- AMC1311B supports 3.3 V high-side supply and minimum CMTI 100 kV/µs.
- OUTP/OUTN provide a differential output proportional to the input; at 2 V input the differential output is nominally 2 V, and at 0 V input both output pins equal their common-mode voltage.
- The device has an identifiable negative differential failsafe output when its high-side supply is missing/undervoltage or shutdown is asserted.

**Integration implication:** a 1 V biased AC input can fit within the 0–2 V linear span only after worst-case divider, bias, no-load voltage and waveform crest-factor tolerances are included. The differential output needs an actual ADC interface. Include high-side isolated power and detect the device failsafe output.

### 5.3 TI TPS3431 — watchdog candidate

Official datasheet: https://www.ti.com/lit/ds/symlink/tps3431.pdf (Rev. A, October 2021).

Verified from TI:

- Supply range 1.8–6.5 V; active-low open-drain WDO; programmable timeout; WDI is triggered on falling edge.
- For a capacitor-connected CWD pin: `tWD(ms) = 77.4 × C_CWD(nF) + 55`.
- A 560 pF capacitor gives nominal `77.4 × 0.56 + 55 = 98.344 ms`.
- TI's ideal-capacitor min/max calculation is ±9.5% around the nominal equation result; actual capacitor tolerance/temperature must also be included.
- TI warns that the CWD pin option is sampled at power-up; SET1/CWD combinations can disable the watchdog.

**Integration implication:** tie/configure enable and SET pins so operational firmware cannot silently disable the watchdog. Define pull-up and power-loss states so missing watchdog power removes the safety permit. WDI pulses must reflect progress of the main application health check, not only a timer ISR that can continue running while the application is hung. The total trip time includes watchdog, safety relay, contactor coil release and contactor opening; it is not established by the 98 ms watchdog figure alone.

### 5.4 Comparator — LM393B family limitation

TI datasheet: https://www.ti.com/lit/ds/symlink/lm393b.pdf (revised April 2025).

The LM393 family input common-mode upper limit is constrained relative to VCC (datasheet note: VCC − 2 V for the cited variant conditions). If a CT/burden scheme creates comparator trip nodes near 2.97 V while operating from a 5 V rail, the trip point has very little nominal common-mode margin and may leave the valid region at low rail tolerance. Both comparator inputs near the threshold must be checked, not only the signal at idle.

**Correction direction:** shortlist a genuine rail-to-rail-input comparator and calculate max offset, hysteresis and response time against the CT signal at the lowest and highest trip settings. TI TLV1805 is one possible single-channel candidate (3.3–40 V supply, rail-to-rail inputs, built-in 14 mV hysteresis, max offset ±6.5 mV over −40 to +125 °C): https://www.ti.com/lit/ds/symlink/tlv1805.pdf. It is not selected; its offset/hysteresis may be too large for the lowest CT signal unless the CT/burden scaling is designed accordingly. Another family must be compared before selecting an exact dual-channel MPN.

### 5.5 STM32F446RE / NUCLEO-F446RE

Official ST sources:

- https://www.st.com/en/microcontrollers-microprocessors/stm32f446re.html
- https://www.st.com/resource/en/reference_manual/rm0390-stm32f446xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- https://www.st.com/resource/en/user_manual/um1724-.pdf

Verified capabilities: three 12-bit ADCs, two 12-bit DACs, timer-triggered conversions and DMA modes. DAC channel outputs are on PA4/PA5. The NUCLEO-F446RE Morpho pin map includes PA0, PA1, PA4, PB0, PC1 and PC0, among others.

**Pin conflict to resolve:** if PA4 is reserved for an AFE ADC signal, it cannot simultaneously be used as DAC_OUT1. If both DAC channels are used for positive/negative programmable thresholds, the voltage-sense ADC input must be moved to another available ADC-capable pin or another reference-generation architecture chosen. A new full pin table must check physical board revision and solder bridges, not only MCU alternate-function tables.

### 5.6 ISO7721 — isolated UART candidate

TI product data: https://www.ti.com/product/ISO7721

Verified headline characteristics include 1-forward/1-reverse channels suitable for UART, up to 100 Mbps, up to 5 kV RMS isolation variants and 85 kV/µs minimum CMTI. The isolator does **not** provide isolated DC/DC power. The isolated-side supply, ground, default output state and exact package/order suffix must be included in the interface design.

### 5.7 Contactor utilization and mirror-NC evidence

- Schneider's utilization-category guide defines AC-6a as transformer switching and AC-1 as non-inductive/slightly inductive loads. Exact category must follow the actual contactor location and switching duty.
- Siemens' safety guide defines a mirror contact as an auxiliary NC contact that cannot close simultaneously with an NO main contact. A generic relay NC contact is not equivalent.

Do not select an exact contactor solely from its nominal “100 A” label. Confirm exact coil suffix, rated operational current at the actual voltage/category, making/breaking current, fault coordination, life, thermal derating and manufacturer-confirmed mirror-NC contact arrangement.

---

## 6. Provisional architecture — do not treat as a released schematic

```text
                 OPERATOR / RASPBERRY PI 3B+
              HMI • Transformer profile • Reports
                              |
                        Isolated UART
                              |
+----------------------------- PCB-1 ------------------------------+
|  STM32 NUCLEO-F446RE                                              |
|  • Test sequencer / profile validation / data capture             |
|  • ADC + timer/DMA acquisition                                    |
|  • DAC threshold request + readback                               |
|                                                                   |
|  Hardware protection / control                                    |
|  • CT comparator -> hardware fault latch -> permit removal        |
|  • TPS3431 watchdog -> permit removal                             |
|  • UVLO / power-good / thermal diagnostic                         |
|  • Safety-relay interface / monitored manual reset               |
|  • K1/K2 mirror-NC feedback inputs                                |
|  • Relay/contactor coil drivers (not MCU pin drive)               |
|  • ADC filtering / isolated AFE receiver / test points            |
+-------------------------------|-----------------------------------+
                                | low-voltage control / isolated feedback
                                v
+------------------------- EXTERNAL POWER COMPARTMENT ----------------+
|  230 V AC isolated/guarded primary system                          |
|       -> transformer primary protection                            |
|       -> 50 Hz transformer with documented taps and VA             |
|       -> secondary protection                                      |
|       -> K1 + K2 series power contactors                            |
|       -> source-off interlocked voltage-tap and R/L selection       |
|       -> MCB under test                                             |
|       -> external Kelvin shunt / CT / busbars                       |
|       -> return to transformer                                      |
+---------------------------------------------------------------------+

Measurement:
  Kelvin shunt -> AMC1301 high-side + isolated supply -> differential ADC path
  Secondary voltage -> protected divider + AMC1311B high-side + isolated supply
  CT -> permanent burden at CT terminals -> bipolar comparator -> hardware latch
  Isolated voltage waveform -> phase/zero-cross estimation (not H11AA1 alone)
```

The exact order of the MCB, shunt, CT and contactors must be frozen in the power schematic. The diagram is functional only and does not define electrical wiring or clearances.

---

## 7. Test and state-sequence requirements

A test request must be inhibited unless all of these are known-good and mutually consistent:

1. Approved transformer profile and exact transformer hardware ID.
2. Verified voltage-tap feedback and measured secondary voltage.
3. Approved R/L configuration and selector feedback.
4. Selected current measurement range/gain path valid.
5. CT profile, permanent burden and OC threshold valid.
6. Metrology calibration within validity period.
7. Hardware watchdog healthy and not disabled.
8. OC latch clear; CT sensor and burden continuity valid.
9. Hardwired E-stop/guard/thermal safety chain healthy.
10. Both K1 and K2 proven open before configuration changes.
11. Correct contactor coil supply and feedback present.
12. Test chamber/enclosure/guard closed and monitored reset completed.

**Configuration rule:** voltage taps, R/L states and current range must only change when source is isolated, current is verified zero, and both main contactors are proven open. The Raspberry Pi may request a configuration or test; it must never be able to bypass the hardwired safety permit.

**MCB trip-detection limitation:** if the MCB has no auxiliary trip contact, a current-collapse event is not conclusive evidence of an MCB trip. It may also be a manual opening, source loss, contactor opening or wiring fault. Record it as “current interruption event” unless an independent signal confirms a protective trip.

---

## 8. Required power-domain definition

| Domain | Intended loads | Status |
|---|---|---|
| 230 V AC primary | Transformer primary and primary protection | External compartment only; details missing |
| 8–15 V AC / up to 20 V no-load | Test secondary and voltage-sense source | Transformer MPN/VA/impedance missing |
| 24 V DC | Safety logic / control supply / selected relay drivers | Exact PSU range/capacity missing |
| 24 V AC | Contactor coils if the final selected coils require it | Separate supply assumed; coil VA missing |
| 12 V DC | Only if selected components require it | Do not add by default |
| 5 V DC | Peripheral / analog or interface rails if required | Load budget missing |
| 3.3 V logic | STM32, comparator, watchdog, ADC/AFE low-side | Regulator/source and load budget missing |
| Isolated high-side supply | AMC1301 / AMC1311B input-side domains | Exact domain sharing and current budget missing |
| Pi supply | Raspberry Pi 3B+ dedicated 5.1 V supply | Must remain separate from relay coils and analog supply |

Every rail needs min/max voltage, ripple/transient, inrush, current budget, brownout threshold, protection, sequencing and return-path definition. The source currently does not provide these values.

---

## 9. Provisional BOM buckets — no procurement authorization

| Block | Candidate / requirement | Status | Why not locked |
|---|---|---|---|
| Controller | Existing ST NUCLEO-F446RE | REUSE / SELECTED PLATFORM | Physical board revision and connector/solder-bridge checks remain |
| Current metrology | External 4-terminal Kelvin shunt + TI AMC1301 | ARCHITECTURE LOCKED, PART VALUE OPEN | Single-shunt range strategy, exact resistance, pulse energy and thermal rating unresolved |
| Voltage metrology | TI AMC1311BDWVR + external divider | CANDIDATE | Exact divider/bias/RC/protection and tolerance stack-up not frozen |
| Analog conditioning | TI TLV9064 family | CANDIDATE | Need actual differential amplifier gains, resistor matching, filter and error budget |
| CT protection | Separate CT with permanently fitted burden | BLOCKED | Exact ratio/class/ALF/knee point/winding R/insulation/asymmetric transient data absent |
| Comparator | Rail-to-rail input dual comparator candidate | BLOCKED | Exact MPN not selected; offset/hysteresis at min CT signal must be proved |
| OC latch | Hardware latch with POR fault state and reset inhibit | REQUIRED / MPN OPEN | Exact logic truth table, reset gating and fault behavior absent |
| Watchdog | TI TPS3431 candidate | CANDIDATE | WDI/EN/SET configuration and permit fail-safe behavior not defined |
| Isolation | TI ISO7721 candidate for UART | CANDIDATE | Exact suffix and isolated-side power/ground architecture missing |
| Safety relay | Certified dual-channel safety relay, exact part TBD | BLOCKED | Risk assessment, safety category/PLr, stop category, ambient and inputs not specified |
| K1/K2 | Two power contactors with manufacturer-confirmed mirror NC | BLOCKED | Location, duty, coil, fault current and exact load category unresolved |
| Tap/R-L selectors | External current-rated switching devices | BLOCKED | Tap topology, current/voltage/PF, making/breaking duty missing |
| Transformer | Conventional 50 Hz laminated unit for Rev-A, exact MPN/rewind design TBD | BLOCKED | VA, core, winding, insulation, regulation, impedance and temperature data absent |
| Power supply | 24 V DC control PSU + separate coil supply as required | BLOCKED | Exact loads, coil voltage and power budget absent |
| E-stop / guard / thermal | Dual-channel E-stop, guard switch and NC thermal cut-out | BLOCKED | Exact manufacturer part numbers and mechanical/thermal installation absent |
| Fuses / protection | Transformer-profile-specific primary and secondary protection | BLOCKED | Transformer fault current, impedance and coordination missing |

No total cost is provided because exact MPNs and dated Indian supplier quotations are not available. The ₹15,000 target must not be claimed as achievable until the transformer, two suitable contactors, safety relay, sensors, protection and power supplies are costed.

---

## 10. P0/P1 missing-data register

### P0 — blocks architecture and safety decisions

1. Transformer type: conventional 50 Hz laminated MOT or inverter-fed transformer. This must be an explicit choice.
2. Exact transformer manufacturer/model or rewind drawing; primary/secondary winding data; VA or short-time current curve; no-load and loaded voltage at each tap.
3. Transformer percentage impedance, X/R, winding resistance, leakage reactance, regulation and measured/prospective secondary fault current.
4. Confirm whether 100 A is continuous rated, short-time rated, or only a target; define 1–5 s duty and shots/hour for each range.
5. Define test duty for each MCB type/rating/pole and distinguish low-voltage trip demonstration from standard conformity testing.
6. Define K1/K2 location (primary or secondary), exact opening sequence, emergency break current and manufacturer's mirror-NC evidence.
7. Define actual 24 V AC/DC coil voltage(s), exact coil suffix, pickup/hold VA, pickup/dropout limits and release time.
8. Define current shunt value/MPN, tolerance, TCR, pulse energy, thermal mounting and a **single-shunt** range/gain approach consistent with line 161.
9. Define CT ratio, class, core, ALF/knee point, winding resistance, insulation, burden and first-cycle asymmetric fault performance.
10. Define target PF and permissible waveform/crest factor for each current range.
11. Define safety risk assessment, required performance level (if any), stop category and exact safety relay model.
12. Define hardwired safety/permit truth table and power-loss/MCU-reset/firmware-hang/relay-weld/contactor-weld behavior.

### P1 — blocks component and BOM values

13. Exact voltage-divider topology, values, tolerances, TCR, voltage rating, surge protection, bias source, AC coupling and input filter.
14. Analog signal-chain allocation: high-side power domain(s), OUTP/OUTN return, ADC differential conversion, gain ranges and fail-safe detection.
15. ADC sample rate, timer trigger, DMA topology, sample window, filter corner, phase error budget and raw-data size.
16. Complete STM32 pin map including PA4/PA5 DAC usage, ADC channels, I2C/UART, watchdog, interlock inputs and board connector pins.
17. Exact 24 V PSU voltage tolerance and current capability, 5 V/3.3 V current budget, isolated DC/DC specifications and allowed ground references.
18. Relay/selector coil MPNs, current, inductance, release time and manufacturer-approved AC/DC suppression.
19. Exact safety E-stop, guard switch and thermal cut-out MPNs, mounting and opening temperature tolerances.
20. Cable length/type, connector MPN/mating parts, shielding, expected ESD/EFT/surge environment and enclosure dimensions.
21. Calibration equipment, traceability, uncertainty budget, calibration intervals and acceptance criteria.
22. Production volume, supplier sourcing/availability region, approved BOM budget and alternates policy.

---

## 11. Verification plan before any physical MCB test

1. **Requirements and drawing audit:** single signed source-of-truth revision; transformer profile; board boundary; connector pinout; control/safety truth tables.
2. **Datasheet audit:** exact MPN suffix, pinout, ratings, temperature range, coil characteristics, contact utilization category, mirror-NC statement, isolator working voltage and creepage/clearance.
3. **Worst-case calculations:** transformer VA/regulation/short-circuit current; current shunt pulse and thermal; CT saturation and burden; comparator threshold/error/response; resistor pulse rating; contactor make/break duty; coil suppression; PSU/ripple/UVLO; enclosure thermal rise.
4. **Analogue simulation:** CT burden and input protection; bipolar comparator thresholds/hysteresis; latch POR; shunt/AMC1301 scaling; AMC1311B divider/bias; amplifier gain/settling; ADC anti-alias and phase matching.
5. **Digital/safety verification:** watchdog timeout bounds; watchdog disabled state; hardware permit default OFF; OC latch cannot be reset while fault persists; contactor feedback truth table; manual reset; all power-loss and wire-break conditions.
6. **Source-off selector verification:** voltage taps, R/L bank and current-gain configuration cannot change while source is present/current flows or either contactor is not proven open.
7. **Isolated low-energy bench test:** verify measurement channel transfer, CT signal, comparator/latch and watchdog with safe isolated signals before connecting the transformer power stage.
8. **Calibration:** four-wire shunt resistance; full-range current calibration; voltage calibration; threshold calibration; channel phase calibration; repeatability and temperature checks.
9. **Fault injection:** open/short sensor, open CT burden lead detection, failed watchdog, bad DAC/readback, brownout, MCU reset, UART loss, relay/contactor welded feedback, E-stop/guard/thermal wire break.
10. **Only after approved safety review:** controlled low-voltage current injection in a guarded setup, increasing ranges stepwise under a documented test plan. No energized exposed wiring or live MCB tests during development bring-up.

---

## 12. Final status and next engineering action

| Deliverable | Status |
|---|---|
| Uploaded specification fully read | COMPLETE |
| Requirements extracted | COMPLETE |
| Critical source conflicts identified | COMPLETE |
| First-order VA/impedance/OC calculations | COMPLETE (provisional examples only) |
| AMC1301 official datasheet check | COMPLETE |
| AMC1311B official datasheet check | COMPLETE |
| TPS3431 official datasheet check | COMPLETE |
| Comparator common-mode issue identified | COMPLETE |
| NUCLEO DAC/ADC pin conflict identified | COMPLETE |
| Contactor utilization/mirror-contact requirements checked | COMPLETE |
| Exact transformer selection | BLOCKED — NEEDS MORE DATA |
| Exact CT and burden | BLOCKED — NEEDS MORE DATA |
| Single-shunt selection | BLOCKED — NEEDS MORE DATA |
| Comparator MPN | BLOCKED — NEEDS MORE DATA |
| Safety relay / safety level | BLOCKED — NEEDS MORE DATA |
| K1/K2 exact MPN and location | BLOCKED — NEEDS MORE DATA |
| Power budget | BLOCKED — NEEDS MORE DATA |
| Final BOM | NOT STARTED / NOT LOCKED |
| Schematic / PCB layout | NOT AUTHORIZED BY THIS SPECIFICATION AT THIS STAGE |
| Physical testing / calibration | NOT PERFORMED |

**Next step:** freeze the transformer class and the single-shunt/current-gain architecture, then draw the system power circuit and safety-permit truth table. Only after those two items are consistent should exact contactor, CT, shunt, comparator and PSU MPN selection proceed.

**Release rule:** this report does not approve fabrication, procurement, live MCB testing, IEC conformity claims, PL/SIL claims or production release.