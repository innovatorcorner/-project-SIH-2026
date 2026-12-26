# Supervisory Software

This area contains the project's HMI, host application, database, communications and reporting software.

## Selected platform baseline

- **Host / HMI:** Raspberry Pi 3B+
- **Embedded controller:** STM32 NUCLEO-F446RE

These are the selected hardware platforms for this project. References to Raspberry Pi 4B or STM32G474RE in the dashboard export are source-document inconsistencies and must be corrected in the application documentation/configuration before release. Do not change the selected hardware baseline to match stale export text.

## Operator Console source

- **Google AI Studio app:** https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859
- **Project ID:** `c731359a-b96d-42d8-95e7-16b2f1f88859`
- **Source export:** `mcb-test-system-—-iec-60898-1_2015-operator-console (2).zip`
- **Target repository location:** `software/operator-console/`

The uploaded source bundle has been inspected and a GitHub-ready handoff package prepared. The application source files themselves are **not yet committed in this repository**. The export represents a React/TypeScript + Express low-energy simulation/demo console.

Read [Operator Console Source Review](../docs/OPERATOR-CONSOLE-SOURCE-REVIEW.md) before deployment or hardware integration. The supplied application has unresolved authentication/session, audit/signature and demo-versus-hardware boundary issues. It must not be exposed as a production controller or used to claim an IEC test verdict.

## Data and integration requirements

Define a reviewed interface-control document between the Pi 3B+ and STM32 NUCLEO-F446RE. Specify transport, electrical levels, connector pinout, message framing, units, sample timestamps, sequence counters, timeouts, stale-data behavior, error codes, reset/reconnect behavior and safe-state behavior. Do not infer a physical serial/USB link from simulated UI status.

Each record should identify configuration, DUT/MCB, procedure revision, instrument/calibration references, firmware/software revisions, operator/session, timestamps and measurement-validity flags. Preserve original raw evidence; reports should be reproducible from stored records.
