<!-- Text extraction from user-provided source. Original binary workbook/presentation is not included in this commit. Verify against original before procurement/release. -->
























MCB Test Automation — Slides 2–7

SIH 2026  ·  HARDWARE
SMART INDIA
HACKATHON 2026
THE PROBLEM & OUR SOLUTION
2
THE CHALLENGE
High-energy MCB breaking-capacity tests require a qualified source, controlled R+X impedance, waveform measurement and containment.
Reproducing the complete high-energy test installation is outside the scope of this student prototype.
The automation challenge remains: safe sequencing, synchronized V/I capture, measured impedance and traceable results.
REAL NEED
Validate the automation layer before high-energy integration.
PHASE-A · BOUNDED PROTOTYPE
18 VAC isolated source; permanent 30 Ω / 100 W ballast remains in the current path.
Selectable R trim, a modular L-bank and a 20 mΩ four-terminal Kelvin shunt.
Raspberry Pi 3B+: local HMI, storage, analysis and reports.
STM32F446: timer-driven acquisition, DMA, state machine and watchdog.
Modelled nominal current: ≈0.59 A RMS — not a physical test result.
POWER PATH
18 VAC isolated source
30 Ω ballast
R trim + measured L
DUT + 20 mΩ shunt
EVIDENCE PATH
Isolated V/I sensing
40 kS/s RAW
Freeze + integrity checks
Metrics + report
Scope boundary: does not generate 10 kA prospective current or establish IEC Icn/Ics compliance.

AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION  |  PHASE-A BOUNDED PROTOTYPE

Slide 2. Content prepared from the user-provided MCB R&D blueprint. Simulation and design figures are labelled as such; physical validation is not claimed.
1

SIH 2026  ·  HARDWARE
SMART INDIA
HACKATHON 2026
SYSTEM ARCHITECTURE & TECHNICAL APPROACH
3
LOCAL HMI / DATA
Raspberry Pi 3B+
Browser HMI · profile manager · FastAPI · SQLite audit · RAW store · analyzer · reports
Isolated USB-UART  ·  1 Mbps  ·  COBS framing + CRC-32C
REAL-TIME CONTROL
STM32 NUCLEO-F446RE
Local state machine · timer trigger · dual ADC/DMA · raw ring · watchdog · UART protocol
MEASUREMENT DOMAIN
AMC1301 current · AMC1311 voltage · MCP6002 bias/buffer
Differential P−N reconstruction · isolated floating 5 V AFE supply
INDEPENDENT PERMIT / SAFETY PATH
E-stop · guard · thermal · heartbeat · OC latch
Source-off feedback · no automatic re-arm · validation pending
BOUNDED AC POWER PATH
18 VAC
30 Ω ballast
R trim + L
DUT
20 mΩ shunt
Return
40 kS/s
sampling design
25 µs
sample interval
64 KiB
8,192 × 8-byte frames
204.8 ms
ring duration at 40 kS/s
180 MHz / 90 MHz timer clock is the configured plan; target-board execution and timing measurement remain OPEN.

AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION  |  PHASE-A BOUNDED PROTOTYPE

Slide 3. Content prepared from the user-provided MCB R&D blueprint. Simulation and design figures are labelled as such; physical validation is not claimed.
2

SIH 2026  ·  HARDWARE
SMART INDIA
HACKATHON 2026
FEASIBILITY, SAFETY & RISK MITIGATION
4
FEASIBILITY
TECHNICAL
STM32 deterministic capture, isolated V/I channels, selectable R/L and local analysis.
ECONOMIC
Targets < ₹15,000 in external parts; line-item total still needs reconciliation.
OPERATIONAL
Offline-first HMI, frozen RAW, calibration traceability and fault-latched states.
SAFETY STATUS: UNDER VALIDATION
No SIL/PL certification claimed.
KEY RISKS & REQUIRED RESPONSES
SELECTOR INTERLOCK
Detector/relay failure could restore selector power.
RESPONSE
Redesign or verify fault-safe disable under source-present faults.
CHOKE VALUE CONFLICT
2.2 mH vs 10 mH per unit in source sections.
RESPONSE
Lock specification; measure L, DCR and temperature; rerun model.
AFE / ADC ACCURACY
Gain, bias, phase, headroom and noise are unverified.
RESPONSE
Calibrate against reference instruments; check differential ADC mapping.
IEC-SCALE SOURCE GAP
Phase-A is a low-energy demonstrator only.
RESPONSE
Future source, firing device, containment and recorder need separate qualification.
Permit chain concept: E-stop + guard + thermal + heartbeat + OC permit + MCU request. Physical fault-injection is still OPEN.

AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION  |  PHASE-A BOUNDED PROTOTYPE

Slide 4. Content prepared from the user-provided MCB R&D blueprint. Simulation and design figures are labelled as such; physical validation is not claimed.
3

SIH 2026  ·  HARDWARE
SMART INDIA
HACKATHON 2026
IMPACT, DIFFERENTIATION & SCALABILITY
5
TARGET USERS & IMPACT
TEST ENGINEERS
Controlled profiles, V/I capture and repeatable analysis.
LABS & MANUFACTURERS
Low-energy platform for validating measurement and reporting workflows.
QUALITY / RESEARCH TEAMS
Calibration-linked records, raw-waveform retention and reproducible reports.
FUTURE INTEGRATORS
A possible interface to a separately qualified high-current source.
ENGINEERING DIFFERENTIATORS
SOURCE-INDEPENDENT CORE
Control, acquisition and reporting are developed apart from the future high-energy source.
MEASURED IMPEDANCE
R/X/L/PF are based on measured fundamental phasors and characterized baseline.
EVIDENCE-FIRST RECORDS
RAW binary + metadata/result JSON + calibration ID + hashes.
OFFLINE-FIRST
No cloud dependency for normal local operation; telemetry is export-only.
ENGINEERING STATUS — NOT PHYSICAL VALIDATION
40 kS/s
acquisition design
256 R/L bitmaps
model coverage reported; rerun after choke spec is locked
6 GATES OPEN
target run · metrology · repeatability · calibration · faults · reproducibility
External-parts ceiling: < ₹15,000 target; final priced BOM total is unresolved in the supplied document.

AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION  |  PHASE-A BOUNDED PROTOTYPE

Slide 5. Content prepared from the user-provided MCB R&D blueprint. Simulation and design figures are labelled as such; physical validation is not claimed.
4

SIH 2026  ·  HARDWARE
SMART INDIA
HACKATHON 2026
RESEARCH & TECHNICAL REFERENCES
6
OPEN THE PRIMARY DOCUMENTATION
IEC
IEC 60898-1 + A1:2019
Official scope/edition reference; verify which edition the PS requires.
MCU
STM32F446 · RM0390
ADC multimode, DMA packing and peripheral reference manual.
BOARD
ST UM1724 · Nucleo-64
Board variants and HSE clock paths; inspect the physical revision.
FIRMWARE
STM32CubeF4 package
Official MCU package and patch release information.
AFE-I
TI AMC1301 datasheet
±250 mV input range; differential output; gain and isolation specs.
AFE-V
TI AMC1311 datasheet
Linear input range −0.1 V to +2 V; differential output.
CLAIMS & EVIDENCE BOUNDARY
DESIGN
Architecture, pin map and sample timing are the stated design.
SIMULATION
Model results only; rerun after the inductor value is locked.
SOFTWARE TESTS
Host/core and fake-HAL tests are reported as passing.
PHYSICAL
F446 execution, calibration, real R/X/L/PF, repeatability, fault injection and reproducibility remain OPEN.
NO IEC Icn/Ics OR SIL/PL CLAIM
Direct links are embedded in the reference titles. Links should be rechecked after PDF export.

AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION  |  PHASE-A BOUNDED PROTOTYPE

Slide 6. Content prepared from the user-provided MCB R&D blueprint. Simulation and design figures are labelled as such; physical validation is not claimed.
5

SIH 2026  ·  HARDWARE
SMART INDIA
HACKATHON 2026
THANK YOU
7
THANK YOU
VALIDATE LOW-ENERGY FIRST.
Scale only through a separately qualified high-current source and test installation.
Current status: bounded prototype design; physical evidence gates remain open.
MCB SHORT-CIRCUIT TEST AUTOMATION  ·  SIH 2026

AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION  |  PHASE-A BOUNDED PROTOTYPE

Slide 7. Content prepared from the user-provided MCB R&D blueprint. Simulation and design figures are labelled as such; physical validation is not claimed.Closing statement: we separated the expensive high-energy source from automation intelligence. The bounded prototype is for validating control, measurement and traceable reporting. IEC-scale performance and compliance are not claimed.
6
