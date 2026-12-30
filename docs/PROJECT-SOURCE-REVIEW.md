# Complete ZIP Review — SIH 2026 Project Source

**Reviewed input:** `SIH26029_Complete_Verified_Project.zip`  
**Archive date visible in ZIP metadata:** 29 December 2026  
**Project:** SIH 2026 · Team Wried Wonders · Team ID 161530 · PS 26029

## 1. Integrity and completeness

- ZIP contains **186 file entries**: 185 project files and one `MANIFEST.sha256`.
- The original manifest lists **185 files**. Every listed file was present and its SHA-256 digest matched exactly: **0 missing, 0 extra, 0 mismatches**.
- Original file payloads were copied without editing. Original file names and relative paths are preserved under `project-source/`.
- Total uncompressed payload size for the 185 manifest-covered files: **18,066,116 bytes**.
- The two nested manufacturing Gerber ZIPs both passed archive CRC testing and each contains 12 entries.
- Six supplied PDFs contain 13 pages in total. All 13 pages were rendered and visually reviewed. Ten PNG assets were present in the original project package.
- Six dashboard assets appear twice, once under `public/assets/aistudio/` and once under `dist/assets/aistudio/`. Each pair is byte-identical. Both copies are retained to avoid dropping any supplied file.

## 2. File inventory by original package area

| Area | Files | Main contents |
|---|---:|---|
| Package root | 2 | Assembly/testing guide (Markdown + HTML) |
| `01_System_Overview_and_Wiring_Diagrams/` | 3 | Architecture, system parts-list CSV, wiring chart CSV |
| `02_Hardware_PCB1_Power_Switching_and_Sensors/` | 21 | KiCad project, schematic, board, BOM, Gerbers, assembly/fabrication documents, libraries, 3D views |
| `03_Hardware_PCB2_Controller_and_Safety_Isolation/` | 27 | KiCad project, schematic, board, BOM, Gerbers, assembly/fabrication documents, libraries, 3D views |
| `04_STM32F446RE_RealTime_Controller_Code/` | 18 | STM32 source, headers, tests, PlatformIO configuration and firmware output files |
| `05_RaspberryPi_3BPlus_Edge_Computer_Code/` | 5 | Python analyzer, serial/data bridge, web server, requirements and test suite |
| `06_Web_Dashboard_User_Interface/` | 81 | React/TypeScript frontend, Express server, configuration, tests, public and built assets |
| `07_Simulations_and_Verification_Test_Reports/` | 28 | LTspice decks/logs, JSON results, KiCad CLI reports, HIL runner and Wokwi project |
| **Total source files** | **185** | Excludes the manifest itself |

## 3. Confirmed platform from the source files

The supplied architecture guide and embedded/host directories identify:

- Raspberry Pi **3B+** as the host / HMI / data computer.
- STM32 **NUCLEO-F446RE** as the embedded controller.

The PlatformIO configuration names `nucleo_f446re`; the source code uses the F446RE platform. These are the platform labels used by the repository overview.

## 4. Board naming clarification

The archive directory prefixes can be misleading. The included `README_Board_Origin_Note.txt` and verification summaries identify:

| Archive folder | Physical board identity in its own source notes | Function |
|---|---|---|
| `02_Hardware_PCB1_Power_Switching_and_Sensors/` | `PCB-2P v4.0-LEAN-CERTIFIED` | Power and switching board |
| `03_Hardware_PCB2_Controller_and_Safety_Isolation/` | `PCB-1 v8.0-CERTIFIED` | NUCLEO interface and isolated DAQ/controller board |

This naming mismatch is why the original folders are not renamed. The human-readable map is added in the root README and source-package README.

## 5. Checks performed in this review environment

| Check | Result | Scope / qualification |
|---|---|---|
| SHA-256 manifest check | **PASS — 185/185** | All original manifest entries verified |
| Raspberry Pi Python syntax compile | **PASS** | `py_compile` on the five Python project files |
| Raspberry Pi edge tests | **PASS — 6/6 groups** | Output: `RPI_EDGE_SUITE: 6/6 TEST GROUPS PASSED` |
| STM32 host-side C unit tests | **PASS — 7/7 groups** | Compiled with GCC, C11, `-Wall -Wextra -Werror`; output: `HARD_RT_UNIT_SUITE: 7/7 TEST GROUPS PASSED` |
| Gerber ZIP integrity | **PASS** | Both nested ZIPs passed `testzip()` |
| PDF visual pass | **PASS** | 13 pages rendered and visually checked |
| KiCad DRC/ERC re-run | **NOT RUN** | `kicad-cli` is not installed here; included JSON logs are preserved as supplied evidence |
| Dashboard npm tests/build | **NOT RUN** | Node was present, but dependency installation was not performed; `node_modules` is not in the source package |
| Physical hardware tests / IEC conformity | **NOT RUN** | No physical test or accredited conformity assessment was performed in this review |

The supplied `Complete_Test_and_Optimization_Report.md` reports broader Windows/CLI verification. Those are source-reported results, not independently reproduced here.

## 6. Findings and unresolved conflicts to track

### A. Dashboard hardware labels conflict with the selected system

`06_Web_Dashboard_User_Interface/README.md` describes Raspberry Pi 4B and STM32G474RE. `src/components/IndustrialDashboard.tsx` also contains a Raspberry Pi 4B label. The actual platform files and system guide identify Raspberry Pi 3B+ and STM32 NUCLEO-F446RE. These legacy UI/source references should be reviewed in a future controlled revision. They are left unchanged in this imported snapshot.

### B. Simulation summary versus detailed JSON

`ltspice_6angle_results.json` records `angle3_monte_carlo_50.PASS = false` and a raw maximum absolute error of 3.003%. The narrative report describes the case as passing after firmware auto-tare. The firmware host test does exercise a specified offset auto-tare case, but the detailed raw result and the narrative conclusion are not the same assertion. Keep both original records and resolve this as a documented verification interpretation before a formal release.

### C. KiCad log severity scope

The supplied `pcb1_drc.json`, `pcb1_erc.json`, `pcb2_drc.json` and `pcb2_erc.json` show no listed violations/errors and no ignored checks. Their `included_severities` field is `

The supplied `Complete_Test_and_Optimization_Report.md` reports broader Windows/CLI verification. Those are source-reported results, not independently reproduced here.

## 6. Findings and unresolved conflicts to track

### A. Dashboard hardware labels conflict with the selected system

`06_Web_Dashboard_User_Interface/README.md` describes Raspberry Pi 4B and STM32G474RE. `src/components/IndustrialDashboard.tsx` also contains a Raspberry Pi 4B label. The system guide and embedded/host folders identify Raspberry Pi 3B+ and STM32 NUCLEO-F446RE. These legacy labels are preserved and should be reconciled in a future controlled dashboard revision.

### B. Simulation summary versus detailed JSON

`ltspice_6angle_results.json` records `angle3_monte_carlo_50.PASS = false` and a raw maximum absolute error of 3.003%. The narrative report describes the case as passing after firmware auto-tare. The firmware host test exercises a specified offset auto-tare case, but the raw simulation result and narrative conclusion are not the same assertion. Preserve both and resolve their exact relationship before a formal verification release.

### C. KiCad log severity scope

The supplied `pcb1_drc.json`, `pcb1_erc.json`, `pcb2_drc.json` and `pcb2_erc.json` show no listed violations/errors and no ignored checks. Their `included_severities` field is `['error']`, while report text describes checks more broadly. Treat these files as supplied error-severity evidence only; a fresh full DRC/ERC run with the correct project libraries and KiCad version was not performed in this environment.

### D. Hardware / compliance claims

The project targets 10 kA and 0.5–63 A MCB coverage, but this review did not establish that the prototype achieves those conditions. The board origin notes use “CERTIFIED” in version labels; this does not demonstrate product certification, IEC 60898-1 conformity or accredited laboratory status. Board summaries identify physical bench gates P01–P05 as open.

### E. Safety and credentials

The source guide includes low-voltage bench-mode information; it is not a certified construction or energization procedure. The project is not approved for mains or high-energy operation on the basis of this archive. High-energy work requires an appropriately equipped facility and independent competent safety review. A scan found dummy token/private-key strings in a dashboard test fixture designed to exercise secret redaction; they are test data, not verified production credentials, and have been left untouched.

## 7. Repository handling recommendation

- Keep the complete original package under `project-source/` with exact paths and file bytes.
- Use the root README as the student-friendly entry point; this report is the review/audit trail.
- Keep the original manifest as supplied. Add a separate repository-level import-pack manifest for the newly authored README and navigation files.
- Resolve dashboard MCU/host labels, simulation interpretation and full DRC/ERC scope as explicit engineering issues rather than silently editing source data.
- Keep physical evidence, calibration records, approved wiring/interface drawings and controlled revision identifiers with later releases.

## 8. Review boundary

This work verified archive integrity, inspected the available source files and repeated a defined subset of software tests. It did not certify the design, validate the high-energy circuit, run KiCad DRC/ERC, build the dashboard, test physical boards or establish compliance with IEC 60898-1:2015.