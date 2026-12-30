# MCB Short-Circuit Test Automation Platform
### Smart India Hackathon 2026 · Team Wried Wonders · PS 26029

A student-built engineering project exploring how an MCB short-circuit test workflow can be automated through embedded control, a supervisory HMI, measurement capture, structured test records and report generation.

> **Prototype status:** This repository contains project design/source material and a low-energy simulation/demo HMI. It does not claim a 10 kA short-circuit source, IEC 60898-1 conformity, accredited-laboratory capability or certification. Each capability must be demonstrated with suitable test evidence before it is described as verified.

## Project at a glance

| Item | Project baseline |
|---|---|
| SIH Team | Wried Wonders |
| Team ID | 161530 |
| Problem Statement | 26029 |
| Reference standard | IEC 60898-1:2015 |
| Host / operator interface | Raspberry Pi 3B+ |
| Embedded controller | STM32 NUCLEO-F446RE |
| Intended workflow | Configure test → pre-check → acquire data → analyze → save traceable record → report |
| High-current capability | Future target / separate qualification; not demonstrated by the student prototype |

## Live project demo

**[Open the Google AI Studio Operator Console](https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859?fullscreenApplet=true)**

The link opens the app view, not the creator's private conversation. App visibility and access are controlled by Google AI Studio sharing settings; verify the app is set to the intended viewer access before presenting it publicly.

The provided dashboard source/recording describes an **18 V AC low-energy simulation mode**. Its simulated waveforms and UI self-tests are not evidence of physical high-current testing or IEC compliance.

## How the system is intended to work

1. The operator configures a test session in the host HMI.
2. The host supervises the workflow and communicates with the embedded controller.
3. The controller interfaces with measurement/control hardware according to the approved interface specification.
4. Measurement data and session metadata are captured with configuration and event context.
5. The host stores records and generates reviewable analysis/report outputs.

This is a functional overview. Exact electrical interfaces, measurement accuracy, timing, safety behavior and physical acquisition require revision-matched design and verification evidence.

## Repository guide

| Folder | Contents |
|---|---|
| [docs/](docs/) | Project charter, architecture, safety boundary, verification strategy, source reviews and asset register |
| [hardware/](hardware/) | PCB, schematic, wiring, mechanical and fabrication records |
| [firmware/](firmware/) | STM32 firmware, drivers, protocol and embedded tests |
| [software/](software/) | Host application, operator console, database and reports |
| [engineering-data/](engineering-data/) | BOM, datasheets, calculations and calibration records |
| [verification/](verification/) | Test plans, results, traceability and deviations |
| [project-management/](project-management/) | Milestones, risks, decisions and task ownership |
| [media/](media/) | Project images, demo recordings and SIH presentation materials |

Start with [Project Charter](docs/PROJECT-CHARTER.md), [System Architecture](docs/SYSTEM-ARCHITECTURE.md), [Safety Boundary](docs/SAFETY-AND-COMPLIANCE.md) and [Verification Strategy](docs/VERIFICATION-STRATEGY.md).

## Verification snapshot

| Verification item | Result / limitation |
|---|---|
| Raspberry Pi edge test suite | 6/6 groups passed in recorded review; confirm against current source revision before release |
| STM32 host-side unit suite | 7/7 groups passed in recorded review; not an on-board hardware test |
| Python syntax compilation | Passed for reviewed Python source |
| Gerber ZIP integrity | Passed for reviewed package |
| Dashboard dependency install/build | Not completed in review environment; dependency install failed due registry/network resolution |
| KiCad DRC/ERC | Not freshly run; matching schematic/project rules and controlled tool run required |
| Physical hardware / high-current test | Not established by repository software checks |

See [Verification Strategy](docs/VERIFICATION-STRATEGY.md) and the detailed source reviews for test scope and limitations. Keep failed, interrupted and inconclusive results; do not present software tests as electrical safety proof.

## Safety and compliance

Short-circuit testing can involve fatal electric shock, arc flash, fire, stored energy and mechanical rupture. Do not energize or operate hardware using this repository alone. Any hazardous-energy testing requires qualified engineering review, a suitable controlled facility, engineered containment, independent rated protection, verified interlocks and an approved procedure.

The MCB current range (0.5–63 A), pole variants (SP/SPN/DP/TP/FP) and 10 kA fault condition are **project targets/reference scope**, not verified test coverage or achieved output. No IEC compliance or certification claim is made.

## Student project and contributions

This repository is organized to make the design, implementation, testing and remaining engineering work reviewable. Source files, revision history, test evidence and unresolved issues are retained so reviewers can distinguish what is implemented from what is planned.

Please report issues with the exact file/revision, observed behavior, expected behavior and evidence. Avoid uploading personal credentials, private AI chats, API keys or confidential third-party material.

## License

No open-source license has been selected yet. Until a license is added, public visibility does not grant permission to reuse or redistribute the project's source or design files.
