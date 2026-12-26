# Supervisory Software

This area contains the project's HMI, host application, database, communications and reporting software.

**Project platform baseline:** Raspberry Pi 3B+ has been identified in the SIH project context, with STM32 NUCLEO-F446RE as the embedded controller platform. Confirm the exact as-built revisions before interface freeze.

## Operator Console source

- **Google AI Studio app:** https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859
- **Project ID:** `c731359a-b96d-42d8-95e7-16b2f1f88859`
- **Source export:** `mcb-test-system-—-iec-60898-1_2015-operator-console (2).zip`
- **Target repository location:** `software/operator-console/`

The uploaded source bundle has been inspected and a GitHub-ready handoff package prepared. The application source files themselves are **not yet committed in this repository**. The export represents a React/TypeScript + Express low-energy simulation/demo console.

Read [Operator Console Source Review](../docs/OPERATOR-CONSOLE-SOURCE-REVIEW.md) before deployment or hardware integration. In particular, the supplied application has unresolved authentication/session, audit/signature and demo-versus-hardware boundary issues. It must not be exposed as a production controller or used to claim an IEC test verdict.

The app's exported README/REPORT disagree with the parent project's Pi/STM32 identity; resolve this configuration mismatch against the physical as-built hardware.

## Data and software engineering requirements

Each record should identify configuration, DUT/MCB, procedure revision, instrument/calibration references, firmware/software revisions, session/operator, timestamps and measurement-validity flags. Preserve original raw evidence; reports should be reproducible from stored records.
