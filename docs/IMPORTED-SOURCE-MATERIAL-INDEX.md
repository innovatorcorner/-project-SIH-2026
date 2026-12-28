# Imported Source Material Index

This index lists source records imported from the user's available project materials into this repository. Some entries are text extractions from binary source files; those entries are explicitly marked and are not substitutes for the original editable/binary files.

## Engineering and architecture
- `docs/source-records/MCB_SIH2026_World_Class_Master_Blueprint_COMPLETE_WITH_RAW.md`
- `docs/source-records/MCB_SIH2026_MASTER_ARCHITECTURE_UI_STITCH_SPEC_v3.md`
- `docs/source-records/MCB_SIH2026_WORLD_CLASS_MASTER_BLUEPRINT_SIMULATED_FINAL.md`
- `docs/source-records/MCB_SIH2026_10_10_RND_CLOSURE_RELEASE.md`
- `docs/source-records/ENGINEERING_MODE_CONTEXT_SIH_MCB_2026-11-15.md`
- `docs/source-records/README_MASTER.md`

## PCB-01 engineering records
- `hardware/pcb/PCB-01/source-records/PCB1_PastedText8_Engineering_Analysis_2026-11-15.md`
- `hardware/pcb/PCB-01/source-records/PCB1_Design_Review_Notes.md`
- `hardware/pcb/PCB-01/source-records/PCB1_Review_Prompt_2026-11-13.md`

## BOM extracts (not original Excel binaries)
- `engineering-data/bom/source-extracts/PCB1_PreSchematic_BOM_RevH_EXTRACT.md`
- `engineering-data/bom/source-extracts/PCB1_BOM_RevG_Provisional_EXTRACT.md`

These are text exports of the worksheets. The original .xlsx files have not been uploaded as binary GitHub assets. Treat Rev-H as pre-schematic and Rev-G as provisional; do not merge or procure until configuration and design conflicts are formally resolved.

## Operator console / HMI
- `software/operator-console/source-records/MCB_Test_Setup_UI_UX_Specification.md`
- `software/operator-console/source-records/MCB_SIH2026_WEB_HMI_RESEARCH_AND_INTERFACE_SPEC.md`

## SIH presentation and video production
- `media/presentations/MCB_SIH2026_Slides_2-7_CrossChecked_TEXT_EXTRACT.md`
- `media/presentations/MCB_SIH2026_Slides_2-7_CrossChecked_PDF_TEXT_EXTRACT.md`
- `media/video-production/SIH_26029_DEEP_EDIT_BLUEPRINT.md`
- `media/video-production/VIDEO_EDIT_AUDIT.md`
- `media/video-production/SIH_26029_MASTER_AI_EDIT_PROMPT.md`

The slide extracts preserve extracted text only. The original PPTX/PDF binaries and dashboard/video image/video binaries are not included in this commit.

## Not imported as binary assets yet
- Dashboard source ZIP / React-TypeScript app files.
- Native KiCad PCB and schematic/project files.
- Original Excel BOM workbooks.
- Original PPTX and PDF presentation files.
- Dashboard recording and project demonstration video.
- Dashboard/architecture/poster PNG images.
- STM32 firmware and Raspberry Pi deployable software.

## Handling rule
The source documents contain conflicting historical values and alternative architectures. Preserve them as source records, not as a single approved design baseline. The selected hardware platform remains Raspberry Pi 3B+ and STM32 NUCLEO-F446RE. For high-energy hardware, safety, protection, isolation and IEC conformity, only reviewed, evidence-backed released design data may be treated as authoritative.
