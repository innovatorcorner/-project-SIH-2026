# Bill of Materials and Procurement Records

Use `BOM-TEMPLATE.csv` as the normalized repository template. Maintain one row per unique planned or fitted item and link each row to the exact schematic revision/reference designator.

## Existing source workbooks identified

The user's Library contains two PCB-01 workbooks, not yet committed here:

1. `PCB1_PreSchematic_BOM_RevH.xlsx` — 46 planned rows; BOM-first/pre-schematic. It explicitly says its planned RefDes are suggestions for future KiCad capture, not existing schematic references.
2. `PCB1_BOM_RevG_Provisional.xlsx` — provisional multi-sheet workbook with PCB-1, off-board safety items, PCB-2 exclusions, sources and open gates.

Keep these as separate historical/source revisions. Do not silently combine or promote either to procurement release. Resolve the documented Rev-G/Rev-H configuration differences and open gates first.

## Required fields

Record reference designator, subsystem, quantity, manufacturer, exact MPN, description, electrical rating, package, datasheet reference, supplier/source, unit cost, procurement status, fitted status and verification note.

Separate **planned**, **purchased**, **fitted** and **verified**. Do not infer exact MPNs or electrical ratings from generic descriptions. Record substitutions and review their effect on the design.

## Release states

- `DRAFT` — incomplete working entry.
- `PROVISIONAL` — candidate part/value; design dependencies remain open.
- `APPROVED FOR DESIGN` — engineering selection approved for schematic/layout work.
- `PROCUREMENT READY` — exact part, rating, footprint and quantity reconciled against released design.
- `FITTED` — physically installed and traceable.
- `VERIFIED` — supported by specified inspection/test evidence.

A datasheet lookup is not proof of application suitability. A populated BOM is not proof that the hardware was fitted or tested.
