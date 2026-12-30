# Project Asset Register — SIH 2026

**Project:** Automated High-Current Short-Circuit Test System for IEC 60898-1:2015 MCB Compliance  
**Team:** Wried Wonders · Team ID 161530 · PS 26029  
**Register revision:** 1.1 · 2026-12-30  
**Hardware baseline:** Raspberry Pi 3B+ + STM32 NUCLEO-F446RE

This register distinguishes source material reviewed from files actually committed to this GitHub branch. A file present in a local upload/archive is not automatically a repository asset.

## 1. GitHub repository contents at this revision

The current main branch contains project documentation, the architecture/safety/evidence framework, source-reference extracts, BOM text extracts, PCB intake notes, demo/presentation text extracts, project-management notes and navigation READMEs.

The full editable engineering source package described below has been reviewed locally but is **not yet committed as native files** in the current GitHub branch. See the latest GitHub tree before claiming a deliverable is present.

## 2. Team-provided source archive reviewed

**Archive:** `SIH26029_Complete_Verified_Project.zip`  
**Archive integrity:** 186 ZIP entries; 185 source files plus one SHA-256 manifest. All 185 manifest-listed source files were present and matched their SHA-256 digest in the review workspace.

| Source package area | File count | Main material |
|---|---:|---|
| System overview and wiring | 3 | Architecture, parts list and wiring chart |
| Power/switching PCB package | 21 | KiCad project/schematic/board, BOM, Gerbers, assembly and fabrication documents |
| Controller/isolation PCB package | 27 | KiCad project/schematic/board, BOM, Gerbers, assembly and fabrication documents |
| STM32 NUCLEO-F446RE firmware | 18 | Firmware source, headers, tests and build configuration |
| Raspberry Pi 3B+ software | 5 | Analyzer, serial bridge, web server, test suite and requirements |
| Web dashboard | 81 | React/TypeScript UI, server, tests, configuration and build assets |
| Simulation and verification | 28 | Simulation decks, logs, JSON results, HIL runner and Wokwi project |
| Package root | 2 | Assembly/testing guide in Markdown and HTML |
| **Total** | **185** | Plus the original SHA-256 manifest |

The archive review is not the same as a GitHub import. The source package must be committed before judges can browse these original code and design files in the public repository.

## 3. Board identity clarification

The original ZIP folder prefixes can be misleading. Its own board-origin notes identify:

| Original archive folder | Physical board name in its source notes | Intended function |
|---|---|---|
| `02_Hardware_PCB1_Power_Switching_and_Sensors/` | PCB-2P v4.0-LEAN | Power and switching board |
| `03_Hardware_PCB2_Controller_and_Safety_Isolation/` | PCB-1 v8.0 | Controller interface and isolated measurement board |

The archive folders and original filenames should be preserved. Use this map to avoid assuming that the folder prefix is the physical board identity.

## 4. Evidence and project status

- The team confirms voltage/current hardware testing and simulation work were completed.
- The reported low-voltage bench test point is **12 V / 5 A**. Detailed raw measurements, instrument identity/calibration, test date, exact setup, hardware revision and test report are still required in the public repository.
- Raspberry Pi and STM32 test-suite results in the source review are software evidence, not proof of electrical safety.
- The simulation JSON/narrative mismatch is documented in the project evidence ledger; retain both original records until resolved.
- The 10 kA test condition and 0.5–63 A MCB/pole coverage remain project targets, not demonstrated prototype coverage.
- The dashboard contains legacy Pi 4B / STM32G474RE labels in places; the selected baseline is Pi 3B+ / NUCLEO-F446RE.

## 5. Items that still need to be published or reconciled

### Native project sources
- [ ] Full STM32 firmware source project, build files and test suite.
- [ ] Raspberry Pi 3B+ source files and Python tests.
- [ ] Complete operator-console source, package lockfile, configuration template and licensing notices.
- [ ] Native KiCad projects, schematics, boards, libraries, Gerbers and drill files for both boards.
- [ ] Original BOM workbooks and revision-matched component references.
- [ ] Simulation decks, raw logs, JSON outputs and virtual-HIL files.
- [ ] Actual hardware photos, short demo recording and original presentation binaries.

### Verification evidence
- [ ] Detailed 12 V / 5 A bench-test record with raw readings and test conditions.
- [ ] Instrument IDs and calibration status.
- [ ] As-built configuration and board revision identification.
- [ ] Reproduced software test logs tied to a public commit SHA.
- [ ] Fresh full KiCad DRC/ERC reports.
- [ ] Resolution note for the Monte Carlo result interpretation.

## 6. Import and quality rules

1. Preserve original native design files and raw evidence; do not silently rewrite source records.
2. Keep schematic, PCB, project, netlist, BOM, Gerber and assembly files revision-paired.
3. Keep simulation data separate from physical measurements.
4. Label each engineering item as `DRAFT`, `PROVISIONAL`, `REVIEWED`, `VERIFIED` or `RELEASED` with evidence.
5. Never store passwords, API keys, Wi-Fi credentials, private keys, personal tokens or production secrets in Git.
6. Exclude generated caches, dependency folders and machine-local settings; retain necessary source, lockfiles and original design artifacts.
7. A filename containing `CERTIFIED` is not proof of certification, DRC/ERC sign-off, safety validation or IEC conformity.
