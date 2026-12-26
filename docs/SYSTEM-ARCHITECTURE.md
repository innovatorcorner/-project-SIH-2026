# System Architecture

**Document ID:** SIH-MCB-ARC-001 · **Revision:** A · **Status:** Draft baseline

## Principles
1. Separate real-time embedded tasks from supervisory HMI and reporting.
2. Do not use general-purpose host software as the sole risk-reduction measure.
3. Define every electrical and software interface before integration.
4. Make test records traceable to configuration, procedure, raw data and report revision.
5. Treat unverified performance as unknown, not as a specification.

## Logical allocation

| Subsystem | Platform / boundary | Intended responsibility |
|---|---|---|
| Embedded controller | STM32 NUCLEO-F446RE | Embedded control and time-critical acquisition interfaces, subject to approved requirements |
| Supervisory host | Raspberry Pi 3B+ | HMI, session workflow, database and report generation |
| Measurement chain | Sensors / signal conditioning / ADC | Physical measurement conversion; exact topology TBD |
| Power subsystem | Power conversion and isolation | Defined subsystem rails; ratings and coordination TBD |
| Independent protection | Physical protective hardware | Safe-state and risk-reduction functions independent of HMI |
| Records | SQLite / report files | Session metadata, measurement records, event history and output reports |

## Functional data flow

```text
Operator -> Raspberry Pi HMI -> supervisory command -> STM32 controller
                                                   |
                                        acquisition / I/O interfaces
                                                   |
                                        measurement subsystems

Independent physical protection -> defined hardware safe-state action

Controller / measurement data -> Raspberry Pi -> SQLite -> report
```

This is a functional concept, not an electrical schematic, wiring instruction, safety design or authorization to energize equipment.

## Interfaces requiring controlled definitions

| Interface ID | Endpoints | Required definition |
|---|---|---|
| IF-SW-001 | Raspberry Pi to STM32 | Physical layer, framing, commands, ACK, timeout and fault behavior |
| IF-SW-002 | STM32 to Raspberry Pi | Telemetry, units, timestamps, sequence and validity flags |
| IF-HW-001 | Measurement to STM32 | Signal range, isolation, scaling, bandwidth, filtering, sampling and calibration |
| IF-HW-002 | Protection path | Safe-state behavior, independence, diagnostics and proof-test evidence |
| IF-PWR-001 | Power to subsystems | Min/nominal/max voltage, current, ripple, transient, grounding and isolation |

## Required design outputs
Approved block diagram and interface control document; reviewed electrical schematics; firmware state and communication specification; host application/data model; requirements traceability and verification plan; as-built records.

Do not freeze protocol, ADC topology, switching technology, protective component selection or test sequence until requirements, calculations, datasheets and qualified reviews are complete.
