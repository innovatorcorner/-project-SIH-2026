<!-- Text extraction from user-provided source. Original binary workbook/presentation is not included in this commit. Verify against original before procurement/release. -->

<PARSED TEXT FOR PAGE: 1 / 6>
    SIH 2026 · HARDWARE                                                                                                                                                  SMART INDIA
                                                                                                                                                                      HACKATHON 2026



                                         THE PROBLEM & OUR SOLUTION

    THE CHALLENGE                                                                                 PHASE-A · BOUNDED PROTOTYPE

       High-energy MCB breaking-capacity tests require a qualified                                    18 VAC isolated source; permanent 30 Ω / 100 W ballast
       source, controlled R+X impedance, waveform measurement                                         remains in the current path.
       and containment.

       Reproducing the complete high-energy test installation is                                      Selectable R trim, a modular L-bank and a 20 mΩ four-
       outside the scope of this student prototype.                                                   terminal Kelvin shunt.

                                                                                                      Raspberry Pi 3B+: local HMI, storage, analysis and reports.
       The automation challenge remains: safe sequencing,
       synchronized V/I capture, measured impedance and traceable
       results.                                                                                       STM32F446: timer-driven acquisition, DMA, state machine
                                                                                                      and watchdog.

      REAL NEED      Validate the automation layer before high-energy
                     integration.                                                                       Modelled nominal current: ≈0.59 A RMS — not a physical test result.




 POWER PATH              18 VAC isolated source                 30 Ω ballast                   R trim + measured L                     DUT + 20 mΩ shunt


 EVIDENCE PATH             Isolated V/I sensing                 40 kS/s RAW                 Freeze + integrity checks                    Metrics + report


                                            Scope boundary: does not generate 10 kA prospective current or establish IEC Icn/Ics compliance.

AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION | PHASE-A BOUNDED PROTOTYPE                                                                                                        2
<PARSED TEXT FOR PAGE: 2 / 6>
    SIH 2026 · HARDWARE                                                                                                                                                             SMART INDIA
                                                                                                                                                                                 HACKATHON 2026



                SYSTEM ARCHITECTURE & TECHNICAL APPROACH
        LOCAL HMI / DATA          Raspberry Pi 3B+
                                  Browser HMI · profile manager · FastAPI · SQLite audit · RAW store · analyzer · reports

                                                                 Isolated USB-UART · 1 Mbps · COBS framing + CRC-32C


        REAL-TIME CONTROL          STM32 NUCLEO-F446RE
                                   Local state machine · timer trigger · dual ADC/DMA · raw ring · watchdog · UART protocol




                           MEASUREMENT DOMAIN                                                                        INDEPENDENT PERMIT / SAFETY PATH
            AMC1301 current · AMC1311 voltage · MCP6002 bias/buffer                                                    E-stop · guard · thermal · heartbeat · OC latch
             Differential P−N reconstruction · isolated floating 5 V AFE supply                                 Source-off feedback · no automatic re-arm · validation pending



     BOUNDED AC POWER PATH
                                       18 VAC               30 Ω ballast              R trim + L                 DUT                 20 mΩ shunt                       Return




               40 kS/s                                            25 µs                                       64 KiB                                        204.8 ms
               sampling design                                 sample interval                            8,192 × 8-byte frames                           ring duration at 40 kS/s


                                       180 MHz / 90 MHz timer clock is the configured plan; target-board execution and timing measurement remain OPEN.

AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION | PHASE-A BOUNDED PROTOTYPE                                                                                                                   3
<PARSED TEXT FOR PAGE: 3 / 6>
    SIH 2026 · HARDWARE                                                                                                                                                            SMART INDIA
                                                                                                                                                                                HACKATHON 2026



                               FEASIBILITY, SAFETY & RISK MITIGATION
                                                                       KEY RISKS & REQUIRED RESPONSES
     FEASIBILITY

       TECHNICAL                                                              SELECTOR INTERLOCK                     RESPONSE
                                                                                                                                   Redesign or verify fault-safe disable under source-
       STM32 deterministic capture, isolated V/I                           Detector/relay failure could restore                    present faults.
       channels, selectable R/L and local analysis.                                  selector power.



                                                                             CHOKE VALUE CONFLICT                    RESPONSE
       ECONOMIC
                                                                                                                                   Lock specification; measure L, DCR and temperature;
       Targets < ₹15,000 in external parts; line-item                      2.2 mH vs 10 mH per unit in source                      rerun model.
       total still needs reconciliation.                                               sections.



                                                                               AFE / ADC ACCURACY                    RESPONSE
       OPERATIONAL                                                                                                                 Calibrate against reference instruments; check
       Offline-first HMI, frozen RAW, calibration                           Gain, bias, phase, headroom and                        differential ADC mapping.
                                                                                  noise are unverified.
       traceability and fault-latched states.


                                                                             IEC-SCALE SOURCE GAP                    RESPONSE
           SAFETY STATUS: UNDER VALIDATION                                                                                         Future source, firing device, containment and recorder
                                                                          Phase-A is a low-energy demonstrator                     need separate qualification.
                 No SIL/PL certification claimed.                                         only.




                                    Permit chain concept: E-stop + guard + thermal + heartbeat + OC permit + MCU request. Physical fault-injection is still OPEN.

AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION | PHASE-A BOUNDED PROTOTYPE                                                                                                                     4
<PARSED TEXT FOR PAGE: 4 / 6>
    SIH 2026 · HARDWARE                                                                                                                                                                          SMART INDIA
                                                                                                                                                                                              HACKATHON 2026



                            IMPACT, DIFFERENTIATION & SCALABILITY

     TARGET USERS & IMPACT                                                                               ENGINEERING DIFFERENTIATORS

         TEST ENGINEERS                                                                                    SOURCE-INDEPENDENT CORE         Control, acquisition and reporting are developed
         Controlled profiles, V/I capture and repeatable analysis.                                                                         apart from the future high-energy source.


         LABS & MANUFACTURERS                                                                                 MEASURED IMPEDANCE           R/X/L/PF are based on measured fundamental
         Low-energy platform for validating measurement and reporting workflows.                                                           phasors and characterized baseline.


         QUALITY / RESEARCH TEAMS                                                                           EVIDENCE-FIRST RECORDS         RAW binary + metadata/result JSON + calibration
         Calibration-linked records, raw-waveform retention and reproducible reports.                                                      ID + hashes.


         FUTURE INTEGRATORS                                                                                        OFFLINE-FIRST           No cloud dependency for normal local operation;
         A possible interface to a separately qualified high-current source.                                                               telemetry is export-only.




                                                             ENGINEERING STATUS — NOT PHYSICAL VALIDATION


                        40 kS/s                                                   256 R/L bitmaps                                                        6 GATES OPEN
                      acquisition design                              model coverage reported; rerun after choke spec is locked            target run · metrology · repeatability · calibration · faults ·
                                                                                                                                                                 reproducibility



                                              External-parts ceiling: < ₹15,000 target; final priced BOM total is unresolved in the supplied document.

AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION | PHASE-A BOUNDED PROTOTYPE                                                                                                                                      5
<PARSED TEXT FOR PAGE: 5 / 6>
    SIH 2026 · HARDWARE                                                                                                                                                                       SMART INDIA
                                                                                                                                                                                           HACKATHON 2026



                                      RESEARCH & TECHNICAL REFERENCES
  OPEN THE PRIMARY DOCUMENTATION
                                                                                                                                                 CLAIMS & EVIDENCE BOUNDARY
         IEC        IEC 60898-1 + A1:2019                                   MCU        STM32F446 · RM0390
                                                                                                                                                  DESIGN
    Official scope/edition reference; verify which edition the         ADC multimode, DMA packing and peripheral reference
    PS requires.                                                       manual.                                                              Architecture, pin map and sample timing are the stated
                                                                                                                                            design.

                                                                                                                                                SIMULATION
       BOARD        ST UM1724 · Nucleo-64                               FIRMWARE       STM32CubeF4 package
                                                                                                                                            Model results only; rerun after the inductor value is
    Board variants and HSE clock paths; inspect the                    Official MCU package and patch release information.                  locked.
    physical revision.

                                                                                                                                              SOFTWARE TESTS


                                                                                                                                            Host/core and fake-HAL tests are reported as passing.
        AFE-I       TI AMC1301 datasheet                                   AFE-V       TI AMC1311 datasheet

    ±250 mV input range; differential output; gain and                 Linear input range −0.1 V to +2 V; differential output.
    isolation specs.                                                                                                                             PHYSICAL

                                                                                                                                            F446 execution, calibration, real R/X/L/PF, repeatability,
                                                                                                                                            fault injection and reproducibility remain OPEN.


                                                                                                                                                          NO IEC Icn/Ics OR SIL/PL CLAIM




                                                         Direct links are embedded in the reference titles. Links should be rechecked after PDF export.

AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION | PHASE-A BOUNDED PROTOTYPE                                                                                                                                  6
<PARSED TEXT FOR PAGE: 6 / 6>
    SIH 2026 · HARDWARE                                                                                                     SMART INDIA
                                                                                                                         HACKATHON 2026



                                                                 THANK YOU



                                                        THANK YOU
                                                     VALIDATE LOW-ENERGY FIRST.
                                  Scale only through a separately qualified high-current source and test installation.




                                       Current status: bounded prototype design; physical evidence gates remain open.



                                                      MCB SHORT-CIRCUIT TEST AUTOMATION · SIH 2026




AUTOMATED MCB SHORT-CIRCUIT TEST AUTOMATION | PHASE-A BOUNDED PROTOTYPE                                                           7