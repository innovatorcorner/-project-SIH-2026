# Project engineering source index

Team Wried Wonders · SIH 2026 · Team ID 161530 · Problem Statement 26029.

## Primary hardware/software platforms
- Raspberry Pi 3B+ — host/HMI/data computer.
- STM32 NUCLEO-F446RE — embedded controller.

## Bill of Materials
The current BOMs have been exported as CSV files in [engineering-data/bom](../engineering-data/bom/README.md). The complete source register contains current PCB-1, PCB-2, system/off-board lists plus historical Rev-G and Rev-H tabs. Historical candidates are not merged into the current BOM.

## Original KiCad schematic available
[MCB Test Rig — Isolated V/I AFE, revision A, 2026-11-03](../hardware/schematics/reference/MCB-Short-Circuit-Test-Platform.kicad_sch). This is preserved as a reference file; do not assume it is the exact matching schematic for both PCB fabrication revisions.

## Original archive review
[Complete source review](PROJECT-SOURCE-REVIEW.md) records the original archive inventory and file-integrity check: 185 source files with matching SHA-256 entries. The original ZIP itself was not returned in the current Library search. Native PCB layout files, the matching per-board schematic/project files, manufacturing PDFs, board PNG renders, STM32 and Raspberry Pi source folders, dashboard source and simulations still need to be copied from that archive.

## Dashboard preview
[Google AI Studio interactive app](https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859?fullscreenApplet=true). The saved dashboard PNGs remain in the project Library and should be copied as binary media assets; they are not recreated here.

## Team-confirmed verification
The team confirms that physical hardware testing and simulation work were completed, including a 12 V / 5 A bench test reference. This is not a 10 kA output claim or IEC product certification.
