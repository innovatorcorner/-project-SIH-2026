```
PCB-1 CORRECTIVE RED-TEAM AUDIT AND BOM RECOVERY
SIH 2026 — PS 26029 — Automated MCB Short-Circuit Test System
Board: PCB-1 Master Control / Hardware Permit / Metrology Receiver

ROLE
Perform an independent, evidence-based engineering audit of the supplied
PCB-1 report and any attached design files. The report is unverified input,
not a source of truth. Do not defend its “Agree,” “APPROVED,” “PASS,” or
“datasheet-verified” labels without checking the underlying evidence.

OBJECTIVE
Correct the report’s demonstrable errors, identify unresolved design inputs,
and produce the most complete BOM that the available evidence supports.

Do NOT promise a “100% perfect BOM.” The acceptable objective is a traceable
BOM with no known unresolved blockers, with all assumptions and unverified
items explicitly shown.

PROJECT CONTEXT
- Automated high-current MCB short-circuit test system; IEC 60898-1:2015 is
  stated as the intended reference, but exact edition, clauses, test waveforms,
  and acceptance limits must be verified.
- PCB-1: nominally 100 × 100 mm, two-layer FR-4 motherboard.
- STM32 NUCLEO-F446RE, Raspberry Pi 3B+, PCB-2 isolated signal-conditioning
  board, shunts, relays/contactors, R/L network, remote chamber, E-stop, guard,
  and field wiring are part of the wider system.
- Intended current modes are described as 3 A and 100 A, but the shunt mapping,
  RMS/peak definitions, test waveform, and trip limits are not locked.
- Stated environment is 0–55 °C ambient and up to about 65 °C inside the cabinet;
  actual humidity, condensation, and enclosure thermal conditions are missing.
- The system is safety-critical. PCB-1 alone is not a certified safety system.

EVIDENCE RULES
1. Use the exact manufacturer datasheet, package drawing, application note,
   safety certificate, or official product specification for the exact MPN.
2. Cite document title/number, revision/date, page/table/figure, direct official
   URL, and the operating conditions for every material claim.
3. Mark each value as one of:
   DATASHEET-VERIFIED, CALCULATED, SIMULATED, PHYSICALLY TESTED,
   UNVERIFIED, or BLOCKED — NEEDS MORE DATA.
4. Do not claim a simulation or physical test occurred unless its actual inputs
   and results are supplied.
5. Typical curves, rules of thumb, search snippets, and distributor text are not
   guaranteed limits.
6. If an official source cannot be accessed, say NOT VERIFIED and request the
   document. Do not invent a datasheet value.
7. A user waiver/ASM may support a provisional calculation only. It does not
   close a safety, requirements, BOM, or release gate.
8. Do not ask the user to perform energized, high-current, mains, or hazardous
   measurements. Prefer exact MPN/nameplate photos and official documents.
   Any future physical test must be planned for qualified personnel with an
   approved safety procedure.
9. No PCB layout, Gerbers, firmware, hardware bring-up, live MCB testing, or
   production-release claims in this task.

FIRST: INPUT INVENTORY
Inspect what files are actually attached. List each present or missing:
- Native PCB-1 KiCad schematic/project and exported netlist.
- Full BOM CSV with unique references and exact selected MPNs.
- PCB-2 schematic and signal specification.
- Full system wiring diagram: current path, permit chain, K1 contacts, K1 coil,
  E-stop, chamber interlock, feedback, supplies, and grounding.
- Exact test requirements/waveforms, operating current, RMS/peak definitions,
  shots, durations, and pass/fail limits.
- Shunt MPN, resistance, tolerance, TCR, pulse/energy rating, Kelvin wiring,
  and switching topology.
- Exact PCB-2 isolator/amplifier parts, gains, input/output ranges, offsets,
  common-mode limits, and isolation ratings.
- Exact MPNs for K0–K4, K1, supplies, NTC, transformer, connectors, cables,
  PTCs, TVS parts, buck converter/module, and isolation interface.
- Applicable safety, insulation, EMC, thermal, and mechanical requirements.

If only the pasted report is available and the schematic/netlist are absent,
stop short of a final BOM. Produce a corrected provisional audit and the
minimum blocking-input list. Do not fabricate connections or reference
designators.

MANDATORY REPORT CORRECTIONS
Independently revisit every claim below; do not merely repeat the prior report.

A. K1 identity and load
- Verify the exact Schneider K1 MPN, coil voltage/type/frequency, coil power,
  contacts, and intended function from Schneider’s official documents.
- Resolve the apparent conflict between CA2KN22B7 as a 24 V AC-coil item and
  the proposed DC economizer/flyback design.
- State exactly what current each K1 contact switches. Distinguish a control
  relay/coil-permit path from the 100 A test-current path.
- Do not infer exact coil DCR or inductance from VA and heat figures.
- If the coil is AC, do not approve a plain DC flyback diode across it.
- Recalculate D9, D11, C_ECON, R50, release time, and contact ratings only from
  the verified circuit and exact coil data.

B. IC pinout and logic
- Re-check every pin of TI CD74HC123E against its exact official DIP-16 pinout.
  The earlier report appears to interchange channel-1 and channel-2 pins.
  Produce a pin-to-net matrix from schematic and netlist.
- Re-check TI SN74HC74N. In the standard device pinout, flip-flop-1 /CLR is
  pin 1 and /PRE is pin 4; explicitly confirm against the exact datasheet.
  Correct E-09 and check the actual netlist before proposing a POR correction.
- Do not call the 74HC74 “clear-dominant” in a way that hides the invalid or
  unspecified condition when both asynchronous preset and clear are asserted.
- Re-check Vishay H11AA1 pinout. The supplied report calls pin 6 both NC and
  the phototransistor base. Do not choose a footprint or terminate that pin
  until the official pinout is verified.

C. Overcurrent chain and range
- Reconstruct the complete +OC and −OC paths from the actual schematic.
- Calculate thresholds from exact shunt value, PCB-2 gain, reference,
  common-mode voltage, comparator offset, resistor tolerances, temperature,
  range-switch state, and hysteresis.
- Use guaranteed worst-case limits over the required temperature range.
- Resolve the actual relation between the 3 A and 100 A modes and the trip
  thresholds. Do not use RMS-to-peak conversion as a substitute for the actual
  short-circuit waveform, DC offset, source impedance, or test requirement.
- Verify that the hardware does not trip during the required test shot but
  trips within the defined fault envelope.
- Check missing/loose range jumpers, asymmetric thresholds, invalid mode,
  range readback, and reset behavior.
- Check the supplied resistor values: 20 kΩ || 15.4 kΩ is about 8.70 kΩ; for
  the simple stated 3.3 V / 20 kΩ / 4.99 kΩ divider the node changes from about
  0.659 V to 1.203 V, a ratio about 1.826, not 2.01. State whether the real
  topology changes this result and show the complete equations.
- Do not reuse the stated ±7.5%, ±8.8%, 50.3 A, or 101.1 A bounds without
  independently deriving them.

D. Safety/fail-safe architecture
Trace each fault through sensor, logic/latch, driver, relay contact, K1 coil,
and actual energy interruption:
- Overcurrent; E-stop; guard/chamber open; NTC open/short; 24 V UVLO;
  AC-source loss; watchdog timeout; MCU reset/hang; UART failure; loss of
  +3.3 V; loss of +5 V comparator power; loss of PCB-2 power; stuck driver;
  welded relay/contactor contact; and failed feedback wiring.
- Determine whether U4 NTC/UVLO faults directly remove a hardware permit or
  only reach an MCU GPIO.
- Determine the actual state of LM2903 open-collector outputs and permit logic
  when the comparator supply is absent.
- Do not treat ordinary DPDT relay poles as forced-guided contacts unless the
  exact manufacturer document proves it.
- Do not claim “three-relay redundancy” without common-cause, welded-contact,
  feedback, reset, and safety-requirement analysis.
- Check whether an RC snubber across a permit contact delays release or leaves
  an unintended current path.
- A prototype-only label or Stop Category 0 statement does not establish a
  required safety performance level or compliance.

E. Power protection
- Recalculate the exact source min/max, diode drops, TVS breakdown/clamping,
  source impedance/current limit, PTC temperature derating/trip time, pulse
  energy, and load transients.
- Resolve SMAJ15A clamping/breakdown versus MP1495 recommended/absolute input
  limits and SMAJ28A protection versus 35 V capacitors.
- Do not assume a TVS is guaranteed to fail short or that a PTC will protect it.
- Verify whether MOD_BUCK1 is an actual module or the bare MP1495DJ-LF-Z IC.
  MP1495DJ-LF-Z must not be described as a ready-made 4-pin module.
- If a module is intended, provide its exact orderable module MPN and data.
  If an IC converter is intended, provide the complete inductor, capacitors,
  feedback, diode/switching network, layout, and thermal design.
- Verify Nucleo E5V/USB power OR-ing and the effect of SS34 forward drop against
  the exact NUCLEO-F446RE board revision and ST documentation.
- Include rail-by-rail load, inrush, fault, and temperature budgets.

F. ADC/metrology and communications
- Derive the complete filter transfer function from the actual schematic.
  Check attenuation at the Nyquist frequency and expected arc/transient
  frequencies; a 64.43 kHz pole alone does not establish anti-aliasing at
  40 kS/s.
- Define whether 40 kS/s is per channel or aggregate and verify ADC clock,
  sample time, source impedance, settling, ADC reference, and calibration.
- Verify exact NUCLEO-F446RE VREF+/VDDA routing from the correct board revision;
  do not assume a CN pin or board modification.
- Recalculate SAR charge sharing from the real RC topology and ADC settings.
- Check 20 cm I2C ribbon capacitance, pull-up values, rise time, and 400 kHz
  limits. S-G-S routing reduces coupling; it does not eliminate it.
- Identify the exact isolated 1 Mbps UART hardware. A connector or an
  unspecified external “Iso-Bridge” is not an isolation component.

G. H11AA1, NTC, EMC, thermal and insulation
- Recalculate H11AA1 input current/resistor power at min/max AC voltage,
  frequency, source impedance, and resistor tolerance.
- Do not treat a 50% CTR-aging factor or CTR extrapolation below the datasheet
  test current as a guaranteed limit.
- Analyze zero-cross threshold delay and polarity asymmetry with supported
  worst-case limits.
- Check NTC curve, tolerance, thermal lag, wiring faults, and hardware trip path.
- Do not present generic 90% RH, surface-resistance, or fretting numbers as
  project facts without a source or requirement.
- For every isolation boundary, identify working voltage, transient category,
  altitude, pollution degree, material group/CTI, insulation type, clearance,
  and creepage requirement. A 2 mm slot or optocoupler isolation rating alone
  does not prove PCB creepage/clearance.
- Verify C22’s exact safety-capacitor class and R51’s effect across the same
  boundary.
- Calculate resistor, diode, relay, TVS, capacitor, and off-board R50
  temperature rise at the stated local ambient.

H. BOM and manufacturing integrity
- Reconcile every reference between schematic, netlist, and BOM.
- Resolve duplicate C22, capacitor quantity mismatch, missing references,
  repeated references, inconsistent values, package conflicts, and all “or”
  entries.
- A sequence-number gap is not automatically an electrical defect; classify
  it correctly.
- Every selected BOM line must have one exact orderable MPN. Put alternatives
  in a separate unapproved-alternate table.
- Reconcile the report’s “H11AA1 pin 6 NC/base” contradiction.
- Verify actual connector manufacturer MPN, pole count, body dimensions,
  mating part, cable, terminal and crimp accessory.
- Check whether the claimed 100 × 100 mm placement is physically possible using
  manufacturer CAD and actual mounting-hole keepouts. For N poles at pitch p,
  center-to-center span is (N−1)p; do not substitute Np for actual body length.
- Keep PCB-1 BOM, PCB-2 BOM, off-board control items, high-current system items,
  and excluded/customer-supplied equipment in separate sections.
- Treat the ₹15,000 target, if mentioned, as unverified until the user confirms
  scope and dated supplier quotes are supplied. Never sacrifice safety to meet
  a budget.

REPORT COMPLETENESS CHECK
The supplied report claims to cover E-01 through E-28, but E-05 is truncated,
E-18 and E-19 are absent, and E-20 through E-28 are grouped together. State
that the audit is incomplete until those items are supplied or explicitly
marked not applicable with a reason. The IG-01 row is also malformed/truncated.
Do not claim those missing items were independently audited.

OUTPUT
1. Executive disposition and exact project/BOM status.
2. Source-file inventory: present, missing, and unusable.
3. S0/S1 stop-ship findings with affected refs, evidence, consequence,
   correction, and release condition.
4. Item-by-item audit of E-01 through E-28. Use CONFIRMED, REJECTED,
   PARTLY SUPPORTED, UNVERIFIED, or BLOCKED — NEEDS MORE DATA.
5. Corrected calculations with equations, units, assumptions, tolerance
   corners, and cross-checks.
6. Missing-input register ranked by priority.
7. Schematic/netlist-to-BOM reconciliation.
8. Corrected BOM only to the level supported by evidence. Use one exact selected
   MPN per line and include unique refs, quantity, function, manufacturer,
   package/footprint evidence, operating condition, guaranteed ratings,
   calculated margin, official source/revision/page, evidence status,
   alternatives separately, and unresolved notes.
9. If the schematic/netlist is absent, label any component list
   PROVISIONAL / NOT RELEASED and do not call it a final or fabrication BOM.
10. Change log and open verification gates.

STATUS RULE
Use only:
NOT STARTED
IN PROGRESS
BLOCKED — NEEDS MORE DATA
DESIGN DEFINITION COMPLETE
READY FOR PCB LAYOUT
READY FOR PROTOTYPE FABRICATION
READY FOR PRODUCTION RELEASE

Do not declare DESIGN DEFINITION COMPLETE, READY FOR PCB LAYOUT, READY FOR
PROTOTYPE FABRICATION, or READY FOR PRODUCTION RELEASE while any blocking
requirements, pinout conflicts, safety-chain questions, or BOM/netlist
mismatches remain open.
```