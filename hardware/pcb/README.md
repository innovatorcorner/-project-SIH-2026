# PCB Design and Fabrication

Store native PCB design files and reviewed fabrication/assembly outputs. Preserve revision-paired source packages; never mix a schematic, board, netlist and BOM from different revisions.

## Board register

| Board ID | Supplied reference | Purpose / status | Native files |
|---|---|---|---|
| PCB-01 | `PCB1_DA_v8_0_CERTIFIED_2L.kicad_pcb` | Board file previously reported parsed; complete schematic/netlist context remains required | Not present in current repository tree |
| PCB-02 | Not yet inventoried | Isolated analog front-end / selector functions appear in project BOM references; exact final allocation must follow approved source revision | Awaiting source package |

See [PCB-01 intake review](PCB-01/INTAKE-REVIEW.md) for the previously recorded board metadata and outstanding checks. The schematic preview image is not the editable native schematic.

## Identified PCB-01 BOM source workbooks

The following files were found in the user's ChatGPT Library, but are **not yet committed to this repository**:

- `PCB1_PreSchematic_BOM_RevH.xlsx` — BOM-first, pre-schematic workbook; planned RefDes are not actual schematic references.
- `PCB1_BOM_RevG_Provisional.xlsx` — provisional workbook with explicit open blockers and older working assumptions.

These workbooks are not interchangeable and must not be merged into a single procurement BOM without an approved revision decision. The Rev-H workbook describes a 50 mΩ shunt / 0.7 A prototype ceiling / 1.2 A OC setting as its Rev-G config v6 baseline, while older source material contains different shunt/current figures. Treat these as configuration conflicts requiring closure, not as interchangeable values. The 1.2 A OC threshold is not yet clearly defined as peak, RMS or instantaneous in the source workbook.

## Required package per board

Retain the native KiCad board, matching native schematic, `.kicad_pro` project and design-rule files, custom symbol/footprint libraries, revision-matched BOM, exported netlist, Gerbers, drill files, pick-and-place, assembly drawings, DRC/ERC reports and bring-up evidence.

For each board record its ID/revision, KiCad version, stack-up/material/copper details, manufacturer process limits and exact source hashes. Record whether each result is calculated, simulated, physically measured or independently reviewed.

A DRC pass alone does not establish electrical safety or standards compliance. Power and protection-related layouts require competent engineering review.
