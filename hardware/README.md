# Hardware Engineering

Store native design files, reviewed exports and as-built records here. Separate proposed designs from the inspected physical prototype.

## Directory layout
- `schematics/` — native schematic sources, PDF exports, netlists and revision history.
- `pcb/` — native PCB files, fabrication package, stack-up and assembly drawings.
- `wiring/` — harness drawings, connector pinouts and cable schedules.
- `mechanical/` — enclosure, fixture, mounting and fabrication drawings.
- `power/` — power architecture, rail budgets and component calculations.
- `measurement/` — sensing interfaces, signal conditioning, range and uncertainty analysis.
- `protection/` — protection architecture, hazard review and validation evidence.
- `photos/` — labelled as-built photographs.

## Required drawing metadata
Drawing ID, title, revision, date, units, author, reviewer, component identifiers and revision notes. Keep editable native sources alongside PDF exports.

## Review checklist
- Exact manufacturer and part number verified against datasheet.
- Ratings, tolerance, temperature and derating justified.
- Insulation, grounding, enclosure and protection reviewed by competent personnel.
- Connector pin numbers and wire IDs consistent across documents.
- As-built wiring inspected against released drawings.

This directory is not an operating procedure. See [Safety and Compliance](../docs/SAFETY-AND-COMPLIANCE.md).
