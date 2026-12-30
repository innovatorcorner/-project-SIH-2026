# SIH 2026 — Bill of Materials

Team Wried Wonders · Team ID 161530 · PS 26029.

The nine CSV exports in this folder were extracted from the saved complete BOM register workbook. Current fitted-board lists are kept separate from historical planning BOMs.

| File | Purpose |
|---|---|
| [PCB-01 Power & Switching](current/PCB-01_Power-and-Switching.csv) | Current PCB-1 on-board BOM |
| [PCB-02 Controller & Isolation](current/PCB-02_Controller-and-Isolation.csv) | Current PCB-2 on-board BOM |
| [System & Off-board](current/System-and-Offboard.csv) | Pi, STM32, supplies and off-board components |
| [Rev-G PCB-1](historical/Historical-RevG-PCB1.csv) | Historical / provisional list |
| [Rev-G Off-board](historical/Historical-RevG-Offboard.csv) | Historical off-board list |
| [Rev-G Exclusions](historical/Historical-RevG-Exclusions.csv) | Historical board exclusions |
| [Rev-H Pre-schematic](historical/Historical-RevH-PreSchematic.csv) | Historical pre-schematic list |
| [BOM Index](BOM-Index.csv) | Sheet register and source references |

The START_HERE sheet is preserved as [START_HERE.csv](START_HERE.csv). Costs and quantities remain as listed in the source workbook; cost estimates are not current supplier quotations.

**Board identity note:** Source folder 02 / PCB-1 BOM is the Power & Switching function and identifies its physical board as PCB-2P v4.0-LEAN. Source folder 03 / PCB-2 BOM is the Controller & Isolation function and identifies its physical board as PCB-1 v8.0. The functional labels and physical board labels are both retained to avoid confusion.

Do not merge Rev-G or Rev-H historical parts into the current PCB BOM without a documented revision decision.