# PCB Design and Fabrication

Store native PCB design files and reviewed fabrication/assembly outputs.

## Board register

| Board ID | Supplied revision | Purpose / status | Native files |
|---|---|---|---|
| PCB-01 | v8.0-CERTIFIED-2L | Measurement conditioning / isolation / NUCLEO interface — functional interpretation pending schematic review | `PCB1_DA_v8_0_CERTIFIED_2L.kicad_pcb` received; not yet committed |

See [PCB-01 intake review](PCB-01/INTAKE-REVIEW.md) for parsed metadata, component inventory and outstanding verification. The supplied schematic preview image is not the editable native schematic.

## Required package per board

Retain the native KiCad board, matching native schematic, `.kicad_pro` project and design-rule files, custom symbol/footprint libraries, revision-matched BOM, Gerbers, drill files, pick-and-place, assembly drawings, DRC/ERC reports and bring-up evidence.

For each board record its ID/revision, KiCad version, stack-up/material/copper details, manufacturer process limits and exact source hashes. Do not mix a schematic from one revision with a PCB from another.

A DRC pass alone does not establish electrical safety or standards compliance. Power and protection-related layouts require competent engineering review.
