# PCB-01 v8.0 — Native KiCad Board Intake Review

- **Received file:** `PCB1_DA_v8_0_CERTIFIED_2L.kicad_pcb`
- **Board title:** SIH 26029 PCB-1 v8.0-CERTIFIED — 2L 100x98mm ALL 10 ECO-8.0 FIXES
- **Revision field:** `v8.0-CERTIFIED-2L`
- **Team field:** Team Wried Wonders (161530)
- **Review status:** Native file parsed; metadata, geometry and footprint inventory inspected. Full KiCad DRC/ERC and electrical safety review not completed.
- **SHA-256:** `ad7bb670227fec91f6d1547ffc0912d143f24e11a8bc86f1e52399639ec7f01e`

## 1. Confirmed board metadata

| Property | Parsed value |
|---|---|
| Native format | KiCad PCB |
| File format version | 20260206 |
| Generator | pcbnew 10.0 |
| Copper layers | 2 (F.Cu, B.Cu) |
| Board thickness | 1.6 mm |
| Edge.Cuts bounding dimensions | 100 mm × 98 mm |
| Footprint instances | 178 |
| Unique footprint library identifiers | 29 |
| Pads | 531 |
| Track segments | 1,730 |
| Vias | 385 |
| Copper zones | 4 |
| Named-net references in object data | 2,624 |

The Edge.Cuts outline has rounded corners. Dimensions are the outline bounding box, not usable copper area.

## 2. Notable component identities

| Reference(s) | Value |
|---|---|
| U1, U2, U3 | INA826AID |
| U4 | ISO7740FDWR |
| U5 | ISO7741FDWR |
| U6, U7, U8, U11 | TLV9062IDR |
| U9 | SN74HC74DR |
| U10 | TPS3820-33DBVR |
| U12 | AP2112K-3.3 |
| U13 | B0505S-1WR3 |
| U14 | MCP1703A-3.3 |
| U15 | REF3033AIDBZR |
| U16 | LM66100DCKR |
| U17 | TPS259530DSGR |
| U18, U19, U20 | AMC1301DWVR |
| J2 | NUCLEO 2×10 header footprint |
| J3 | USB Type-C connector |
| SW1 / SW2 | STOP_LOCAL / RESET_MR |

This is a footprint-value inventory, not a verified BOM. Manufacturer, exact ordering code, ratings, lifecycle and alternates must be checked against the matching schematic and manufacturer datasheets.

## 3. System hardware baseline

The selected system platforms are:
- **Host / HMI:** Raspberry Pi 3B+
- **Embedded controller:** STM32 NUCLEO-F446RE

PCB-01 contains a NUCLEO 2×10 header footprint. Verify exact pin mapping, signal direction, voltage domains and STM32 pin assignment against the native schematic and NUCLEO-F446RE documentation. Define Raspberry Pi interfaces separately; do not infer a direct connection from the board title or header footprint.

The board appears, from its title and populated component identities, to provide measurement conditioning, isolation and controller interfacing. This is a functional interpretation to be confirmed from the schematic and circuit analysis.

## 4. Verification required before fabrication or energization

1. Open with the intended KiCad version and run full PCB DRC using controlled project rules.
2. Obtain the matching native schematic, run ERC, and reconcile schematic/PCB connectivity and revision pairing.
3. Verify every footprint, pad number, net assignment, custom footprint and 3D model dependency.
4. Verify exact MPNs, package variants, operating ratings, isolation ratings and datasheets.
5. Review creepage/clearance, isolation barriers, slots/cutouts, copper clearances, test-point access and connector pinout against actual working voltage, transients and applicable requirements.
6. Confirm stack-up, copper weight, minimum track/space, drill sizes, annular rings, solder mask and fabrication tolerances with the selected manufacturer.
7. Generate Gerber, drill, BOM and pick-and-place from the reviewed native project; inspect exports independently.
8. Define documented low-energy bring-up and measurement-chain calibration before any higher-energy integration.

The title-block note “3kVDC 1s” is not a validated system insulation rating. Verify the exact isolator and DC/DC datasheets, PCB layout distances, test method and system-level insulation coordination independently.

## 5. Intake status and certification boundary

The native `.kicad_pcb` was received and parsed in the working session. **It has not yet been committed to GitHub.** This review records the supplied file's metadata; it is not a KiCad DRC report, schematic ERC report, fabrication approval, electrical safety assessment or third-party certification. The word “CERTIFIED” in the filename/title block is a supplied revision label only.

The matching native `.kicad_sch`, KiCad project/rules files and fabrication outputs were not included in this upload. A schematic preview image is not a substitute for the native schematic file.
