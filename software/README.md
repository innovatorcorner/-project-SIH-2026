# Supervisory Software

This area contains the HMI, host application, database, communications and reporting software.

## Selected platform baseline

- **Host / HMI:** Raspberry Pi 3B+
- **Embedded controller:** STM32 NUCLEO-F446RE

These selections are authoritative. References to Raspberry Pi 4B or STM32G474RE in older dashboard-export material are source-document inconsistencies and must be corrected before release.

## Operator Console

- **Google AI Studio app:** https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859
- **Project ID:** `c731359a-b96d-42d8-95e7-16b2f1f88859`
- **Expected repository location:** `software/operator-console/`

The dashboard export was previously inspected and a GitHub-ready handoff package was reported as prepared. However, the source archive itself is not currently present in this repository tree, and the exact ZIP is not currently retrievable from the Library search results in this turn. Do not treat a prior handoff statement as proof of a GitHub import. Import the original archive and preserve its package lockfile, source maps/build config and licensing notices.

Read [Operator Console Source Review](../docs/OPERATOR-CONSOLE-SOURCE-REVIEW.md) before deployment or hardware integration. The supplied application has unresolved authentication/session, audit/signature and demo-versus-hardware boundary issues. It must not be exposed as a production controller or used to claim an IEC test verdict.

## Data and integration requirements

Define a reviewed interface-control document between the Pi 3B+ and STM32 NUCLEO-F446RE. Specify transport, electrical levels, connector pinout, message framing, units, sample timestamps, sequence counters, timeouts, stale-data behavior, error codes, reset/reconnect behavior and safe-state behavior. Do not infer a physical serial/USB link from simulated UI status.

Each record should identify configuration, DUT/MCB, procedure revision, instrument/calibration references, firmware/software revisions, operator/session, timestamps and measurement-validity flags. Preserve original raw evidence; reports should be reproducible from stored records.
