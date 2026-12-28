# Project Asset Register — SIH 2026

**Project:** Automated High-Current Short-Circuit Test System for IEC 60898-1:2015 MCB Compliance  
**Team:** Wried Wonders · Team ID 161530 · PS 26029  
**Register revision:** 1.0 · 2026-12-29  
**Hardware baseline:** Raspberry Pi 3B+ + STM32 NUCLEO-F446RE

This register distinguishes (A) material discoverable in the user's ChatGPT Library, (B) files committed to this GitHub repository, and (C) items still required. A Library file is not automatically a repository file. Do not treat an item as committed until its path appears in the repository tree.

## 1. Confirmed repository contents

The `main` branch currently contains the project documentation scaffold, project charter, architecture, safety/compliance boundary, verification strategy, operator-console source review, PCB-01 intake review, BOM templates, STM32/Raspberry Pi README placeholders, media review, project milestones, and GitHub contribution/security templates.

See the live [repository tree](https://github.com/innovatorcorner/-project-SIH-2026/tree/main).

## 2. Existing project source material identified in the Library

| Asset | Identified file | Current evidence/status | Repository status |
|---|---|---|---|
| Consolidated project engineering record | `MCB_SIH2026_FINAL_MASTER_PROJECT_AUDITED_v4.md` | Large project audit/master record; use as a source for cross-checking, not as automatic approval | Not imported |
| System + UI specification | `MCB_SIH2026_MASTER_ARCHITECTURE_UI_STITCH_SPEC_v3.md` | Raspberry Pi 3B+ / NUCLEO-F446RE architecture; explicitly records open physical gates and design inconsistencies | Not imported |
| World-class master blueprint | `MCB_SIH2026_World_Class_Master_Blueprint_FINAL.md` | Engineering design reference; contains assumptions and historical candidate values that require reconciliation | Not imported |
| Raw-data master blueprint | `MCB_SIH2026_World_Class_Master_Blueprint_COMPLETE_WITH_RAW.md` | Larger design/evidence reference | Not imported |
| PCB-01 Rev-H BOM | `PCB1_PreSchematic_BOM_RevH.xlsx` | Pre-schematic BOM-first workbook; planned RefDes only, not a schematic-linked or procurement-frozen BOM | Not imported |
| PCB-01 Rev-G BOM | `PCB1_BOM_RevG_Provisional.xlsx` | Provisional workbook with open blockers and older working baseline | Not imported |
| PCB-01 corrective audit prompt | `Pasted markdown(20261113-183930).md` | Audit instructions/input context; not a released engineering report | Not imported |
| Engineering continuity pack | `ENGINEERING_MODE_CONTEXT_SIH_MCB_2026-11-15.md` | Project context and safety/verification rules | Not imported |
| Web HMI research/specification | `MCB_SIH2026_WEB_HMI_RESEARCH_AND_INTERFACE_SPEC.md` | Software architecture and interface design reference | Not imported |
| SIH video edit blueprint | `SIH_26029_DEEP_EDIT_BLUEPRINT.md` | Video editing plan and timing cautions; not an exported final video | Not imported |
| AI video edit prompts | `SIH_26029_MASTER_AI_EDIT_PROMPT.md`, `MASTER_PROMPT_GEMINI_OMNI.txt` | Editing instructions, not video deliverables | Not imported |
| AI Studio dashboard | [Google AI Studio app](https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859) | External app reference; export/source ZIP must be imported separately | Link documented; source not committed |
| PCB-01 native board | `PCB1_DA_v8_0_CERTIFIED_2L.kicad_pcb` | Earlier conversation record says board metadata was parsed; current file bytes are not present in this repository tree | Not committed |
| Dashboard recording / screen capture | User-referenced video | No video file is currently present in the repository tree or accessible current intake | Not committed |

## 3. Required intake — do not mark complete until received

### Operator console
- [ ] Full source ZIP or complete source directory (not only an AI Studio link)
- [ ] Package manifest and lockfile
- [ ] Build/test instructions and test output
- [ ] Runtime configuration template with secrets removed
- [ ] Actual dashboard walkthrough MP4 and any separate HMI screen recording

### Hardware / PCB
- [ ] PCB-01 matching `.kicad_sch`, `.kicad_pro`, `.kicad_pcb` from the same revision
- [ ] PCB-01 exported netlist and reference-designator BOM
- [ ] PCB-02 schematic, project, PCB, netlist, BOM and interface document
- [ ] Gerber, drill, fabrication notes and assembly drawings, if released
- [ ] Wiring diagrams, connector pinouts and mechanical drawings

### Embedded / host software
- [ ] STM32 NUCLEO-F446RE source project, linker/startup files, build configuration and test suite
- [ ] Raspberry Pi 3B+ backend/service source, deployment configuration and tests
- [ ] Protocol specification, sample captures and database schema/migrations

### Evidence and release
- [ ] Dated calibration records and reference-instrument details
- [ ] Test plans, raw test data, test reports and deviations
- [ ] Actual prototype photos and approved SIH presentation assets
- [ ] Revision identifiers and change history for each released subsystem

## 4. Import and quality rules

1. Preserve original filenames and native editable formats.
2. Do not overwrite an older revision; place new revisions beside it and record the supersession decision.
3. Keep PCB schematic, project, board, netlist and BOM revision-paired.
4. Keep simulation data separate from physical measurements.
5. Mark every engineering item as `DRAFT`, `PROVISIONAL`, `REVIEWED`, `VERIFIED`, or `RELEASED` with evidence.
6. Never store passwords, API keys, Wi-Fi credentials, private keys, personal tokens, or production secrets in Git.
7. Large binary assets may use Git LFS if configured; keep generated caches, build output and temporary exports out of version control.
8. A filename containing `CERTIFIED` is not proof of certification, ERC/DRC pass, or safety validation.

## 5. Current conclusion

The repository structure and documentation baseline exist. Several valuable engineering references and two PCB-01 BOM workbooks are discoverable in the Library, but they have **not** yet been imported into GitHub. The full dashboard source, native KiCad design package, firmware and physical verification evidence are not currently present in the repository tree. This is an intake register, not a claim that the project is fully assembled or validated.
