# Judge Review Guide

**SIH 2026 · Team Wried Wonders · PS 26029**

This guide is designed to help a reviewer understand the student's problem, architecture, implemented work, evidence and remaining engineering scope without confusing a simulation with a physical test.

## 1. The problem in one minute

Miniature Circuit Breakers (MCBs) are protective devices. Their short-circuit performance must be evaluated under controlled test conditions. The project explores how parts of the test workflow—operator setup, embedded coordination, voltage/current acquisition, result handling and report preparation—can be automated and made easier to review.

## 2. Student-built system concept

| Layer | Platform | Responsibility |
|---|---|---|
| Operator/supervisory layer | Raspberry Pi 3B+ | Operator interface, session workflow, data organization and reports |
| Embedded layer | STM32 NUCLEO-F446RE | Time-sensitive embedded control and measurement interfaces |
| Hardware layer | Two PCB design packages | Power/switching and controller/isolated-measurement functions as described by the source design records |
| Software presentation layer | Web dashboard / Google AI Studio app view | Operator experience and demonstration workflow |
| Verification layer | Bench tests + circuit simulations + software tests | Check separate aspects of the design; each result must retain its own scope |

The host HMI must not be treated as the sole safety controller. Exact as-built wiring, protection independence and measurement accuracy require revision-matched engineering evidence.

## 3. Suggested judging walkthrough

1. **Start with the problem:** Explain why a controlled, repeatable and traceable test workflow is useful.
2. **Show the architecture:** Explain why the Raspberry Pi handles the supervisory workflow while the STM32 handles embedded timing/interfaces.
3. **Show the actual hardware:** Use dated photos/video of the team's assembled unit. Identify each PCB and the NUCLEO-F446RE. Do not substitute CAD renders for actual hardware.
4. **Explain the bench-tested scope:** State that the team reports voltage/current hardware testing at a 12 V / 5 A low-voltage bench point. Make the distinction between this and a 10 kA short-circuit test explicit.
5. **Open the operator-console demo:** Walk through the UI as a simulation/demo environment. Identify mock or simulated values as simulated.
6. **Show verification artifacts:** Point to the bench-test record, simulation files, software test logs and known open issues. Show the original results, not just a green PASS summary.
7. **Close with engineering next steps:** Measurement traceability, clean rebuilds, full DRC/ERC, revision-paired as-built records and qualified high-energy validation.

## 4. Technical questions to prepare for

**Why use two processors?**  
The intended separation is a microcontroller for time-sensitive embedded interfaces and a Raspberry Pi for the operator workflow, data handling and reports. Explain the actual implemented boundary and show the interface evidence available for the tested revision.

**What exactly has been physically tested?**  
The team reports voltage/current testing at 12 V / 5 A. Bring the raw voltage/current readings, instrument identity and calibration status, board revision, setup photo, date and result sheet. Do not imply this proves 10 kA capability.

**What has been simulated?**  
Identify the SPICE/virtual-HIL models, assumptions, source files and result logs. Keep simulation results separate from physical measurements. One Monte Carlo summary/raw-JSON discrepancy is still open and should be explained rather than hidden.

**Does the prototype test at 10 kA?**  
The 10 kA condition is a project/reference target. The 12 V / 5 A bench result does not demonstrate a 10 kA source or IEC 60898-1 conformity.

**Is the product IEC certified?**  
No certification or accredited-laboratory claim is made. IEC 60898-1:2015 is the project reference standard; formal conformity requires the applicable test conditions, equipment, procedure and competent assessment.

**How do you know the measurement is accurate?**  
Show calibration and uncertainty records, comparison against traceable instruments, range/linearity/repeatability data and raw captures. If those are not yet available, state that measurement accuracy remains to be formally characterized.

**What would you improve next?**  
Complete the traceable bench-test record; publish the exact native source files; reconcile board/BOM/firmware revisions; reproduce software builds and DRC/ERC; close simulation discrepancies; then progress through qualified safety and high-energy test gates.

## 5. Evidence map

| Reviewer question | Best repository entry |
|---|---|
| What is the project? | [Project Charter](PROJECT-CHARTER.md) |
| How is it structured? | [System Architecture](SYSTEM-ARCHITECTURE.md) |
| What is complete vs pending? | [Project Status and Evidence Ledger](PROJECT-STATUS-AND-EVIDENCE.md) |
| What is the 12 V / 5 A claim? | [Low-Voltage Bench Test Record](../verification/test-results/LOW-VOLTAGE-BENCH-TEST-STATUS.md) |
| What simulations/software checks exist? | [Verification Strategy](VERIFICATION-STRATEGY.md) and [Source Review](OPERATOR-CONSOLE-SOURCE-REVIEW.md) |
| What is still missing from GitHub? | [Project Asset Register](PROJECT-ASSET-REGISTER.md) |
| What are the safety limits? | [Safety and Compliance Boundary](SAFETY-AND-COMPLIANCE.md) |

## 6. Presentation discipline

- Show the real prototype and the actual software running on it.
- Label CAD, simulation, mock data and actual measurements clearly.
- Quote only values supported by raw records.
- Keep failed and inconclusive test results visible with their corrective actions.
- Do not use “10 kA tested”, “IEC certified”, “tamper-proof” or “independently safety-verified” without evidence that specifically supports the phrase.
