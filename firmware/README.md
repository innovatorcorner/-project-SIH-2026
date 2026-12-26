# Embedded Firmware

**Identified controller platform:** STM32 NUCLEO-F446RE.

## Recommended layout
- `stm32/` — native MCU project and board configuration.
- `drivers/` — peripheral/device drivers.
- `protocol/` — host communication framing and message definitions.
- `tests/` — unit, integration and hardware-in-the-loop tests.
- `docs/` — build, flash, debug and configuration instructions.

## Required practices
Record toolchain/IDE and HAL/LL versions, build options, clock/peripheral allocation, pin mapping, interrupt/DMA ownership, buffer sizing, task/state model, timing budget, protocol version and fault behavior. Use explicit units, bounds, validity flags and bounded buffers.

Define behavior for reset, watchdog, timeout, sensor fault and communication loss. Safety-related outputs must have a defined hardware-safe behavior; the host UI must not be the sole protective layer.

No actual firmware source is present in this scaffold. Add native project files without generated build output, local credentials or machine-specific launch settings.
