# Safety, Risk and Compliance Boundary

**Document ID:** SIH-MCB-SAF-001 · **Revision:** A · **Status:** Mandatory review before hardware operation

## Warning
Electrical fault testing can cause fatal electric shock, arc flash, fire, stored-energy release and equipment rupture. This document is a repository governance baseline, not a project-specific risk assessment, safety certification or operating procedure.

Do not energize a circuit based only on this repository. Hazardous testing requires competent authorization, an appropriate facility, engineered containment and independently reviewed protective systems.

## Design principles
- Identify energy sources and hazards before design or testing.
- Prefer inherently safer design and physical risk-reduction measures.
- Use appropriately rated independent protection; do not rely solely on software.
- Define safe-state response to power loss, MCU reset, communication loss and sensor faults.
- Control access to the test area and define emergency arrangements.
- Record inspection, maintenance and proof-test requirements.
- Review residual risks through a competent engineering process.

## Initial hazard register

| ID | Hazard | Example concern | Required response |
|---|---|---|---|
| H-001 | Electric shock | Accessible live parts / insulation failure | Enclosure, guarding, insulation coordination and qualified review |
| H-002 | Arc / thermal event | Fault energy, hot or ejected material | Containment, suitable facility controls and protection |
| H-003 | Unexpected energization | Reset, software fault or operator error | Independent isolation/protection and verified safe-state behavior |
| H-004 | Stored energy | Capacitors or inductive energy after shutdown | Energy analysis and verified absence-of-energy procedure |
| H-005 | Measurement failure | Sensor saturation, incorrect scale or sensor fault | Range analysis, diagnostics and calibration |
| H-006 | Mechanical failure | Fixture or enclosure failure | Mechanical assessment and inspection |
| H-007 | Data integrity | Incomplete or incorrect test record | Sequence checks, raw-data retention and report validation |

This is an initial checklist, not an exhaustive risk assessment. Add severity, likelihood, owner, mitigation, verification and residual risk after formal review.

## Compliance terminology
- **Design target:** intended objective, not demonstrated.
- **Implemented:** present in design/prototype with artifact reference.
- **Tested:** procedure executed and result recorded.
- **Verified:** evidence demonstrates a stated requirement is met.
- **Compliant / certified:** use only when the applicable conformity route and required competent/authorized assessment support the claim.

IEC 60898-1:2015 is the project reference. Obtain and review the applicable official edition, amendments and national adoption. Do not reproduce copyrighted standard text; maintain a clause-to-requirement mapping without premature conformity claims.

## Review gates
Concept/hazard review; calculations and component-rating review; schematic/layout/enclosure/protection review; controlled low-energy interface verification; independent protection and safe-state validation; formal authorization before hazardous-energy testing.

A classroom demonstration, simulation, successful software test or SIH presentation does not replace these gates.
