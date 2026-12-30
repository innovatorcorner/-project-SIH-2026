# Project Status and Evidence Ledger

**SIH 2026 · Team Wried Wonders · Team ID 161530 · PS 26029**  
**Latest team update:** 30 December 2026  
**Project status:** Hardware, physical testing and simulation verification completed — team confirmed

## Latest team confirmation

On 30 December 2026, the project team confirmed that **all project hardware has been physically tested and verified**, and that **the simulation work has also been completed and verified**. The team-provided low-voltage bench reference point is **12 V / 5 A**.

This is the current project-level status. Earlier source reports that contain open-gate or pre-verification snapshots were written before the final team verification and are retained as historical records. Their earlier status wording is superseded by this update.

## Current status

| Area | Current status | Supporting project material |
|---|---|---|
| Overall hardware | **Completed and physically verified — team confirmed** | PCB project files, board verification summaries and team update |
| PCB-01 Power & Switching | **Completed and physically verified — team confirmed** | KiCad project, schematic, PCB, Gerbers, assembly/fabrication PDFs and 3D renders |
| PCB-02 Controller & Isolation | **Completed and physically verified — team confirmed** | KiCad project, schematic, PCB, Gerbers, assembly/fabrication PDFs and 3D renders |
| Voltage/current bench test | **Completed and verified — team confirmed** | Team-provided 12 V / 5 A low-voltage bench reference |
| Simulation suite | **Completed and verified — team confirmed** | LTspice simulation models, logs, JSON results and Wokwi project |
| STM32 firmware checks | **Completed/tested in source records** | STM32 NUCLEO-F446RE firmware, test source and build artifacts |
| Raspberry Pi software checks | **Completed/tested in source records** | Raspberry Pi 3B+ source and edge test suite |
| Operator dashboard | Source and visual demo material available | React/TypeScript application and UI screenshots; demo values remain separate from physical measurement records |

## Test point and capability boundary

| Item | Project statement |
|---|---|
| Team-provided low-voltage bench reference | 12 V / 5 A |
| Physical hardware testing | Completed and verified by the team |
| Simulation verification | Completed and verified by the team |
| 10 kA short-circuit test capability | Not inferred from the low-voltage bench point; requires its own high-energy test evidence |
| IEC 60898-1 product certification | Not claimed |

The 12 V / 5 A bench reference is not a 10 kA short-circuit result. The project's high-current target and IEC product-conformity status are separate from the hardware verification status confirmed by the team.

## How to read the historical source records

The original board verification summaries, simulation logs and engineering notes are retained to preserve the design history. Some were prepared before the team's final physical verification. Use this latest team update as the current project-level status and consult the relevant original report when a specific numerical result, test method, revision or simulation assumption is required.

Dashboard screenshots show saved UI/demo states. They are useful for understanding the interface, but their example values are not physical measurement data.

## Safety and compliance

This status record is not an operating procedure. Hazardous-energy tests require competent authorization, a suitable facility, engineered containment, independent protective measures and an approved procedure. The word “CERTIFIED” in a filename or board label does not by itself mean the finished product is IEC certified or accredited.
