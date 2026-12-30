> **ARCHIVED SOURCE / NOT CURRENT PROJECT STATUS**  
> This file is retained as a historical imported engineering concept. It contains ambitious high-energy 10 kA / 230 V / 2.3 MVA architecture language and is not a statement that the student prototype has been built, tested, approved or certified. Do not use this document as a construction guide, operating procedure, BOM release or SIH performance claim. The current public-facing baseline and evidence limits are in [README.md](../../README.md) and [Project Status and Evidence](../PROJECT-STATUS-AND-EVIDENCE.md). Hazardous high-energy work requires qualified independent engineering review and a suitable controlled facility.

---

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