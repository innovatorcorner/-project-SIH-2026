# ADR-0001: Separate Embedded Control from Supervisory Computing

- **Status:** Proposed baseline; requires engineering review
- **Date:** 2026-12-26
- **Decision owners:** Project team

## Context
The identified platforms are an STM32 NUCLEO-F446RE and Raspberry Pi 3B+. Their real-time behavior, failure modes and intended roles differ.

## Decision
Allocate time-critical embedded functions to the STM32 platform and use the Raspberry Pi for operator interface, test-session workflow, database and report generation. Specify and validate their communication interface separately.

Independent physical protection must not depend solely on either processor or the host application.

## Consequences
- Define protocol framing, units, sequence, timeout, stale-data handling and error behavior.
- Specify the system response to host loss and communication failure.
- Review safety functions as a separate hardware design and validate them independently.
- The split improves separation of concerns but adds protocol and integration work.

## Open questions
The final allocation of control/measurement functions, protocol, timing, redundancy and fault response must be confirmed by approved requirements and detailed design review.