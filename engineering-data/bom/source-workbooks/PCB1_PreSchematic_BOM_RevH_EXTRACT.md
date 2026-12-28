# Extracted workbook content: PCB1_PreSchematic_BOM_RevH.xlsx

> This is a text extraction of the workbook's indexed cell content, not the original XLSX binary. Formatting, formulas and embedded objects may not be preserved. The original workbook should be re-uploaded to commit byte-for-byte.

<PARSED TEXT FOR SHEET: 1 / 6 TABS
TAB NAME: Start Here>
index,PCB-1 MASTER CONTROL BOARD | PRE-SCHEMATIC BOM | REV-H,Unnamed: 1,Unnamed: 2,Unnamed: 3
0,BOM-FIRST baseline prepared 14-Nov-2026. Planned RefDes are initial allocations for KiCad schematic capture; no schematic is required for this stage.,,,
1,,,,
2,Board role,"Master controller carrier, independent hardware OC/watchdog/permit logic, source and thermal diagnostics, relay-driver interfaces and ADC/I²C/UART connectivity.",WORKBOOK SNAPSHOT,
3,Baseline,Rev-G config v6: 18 V RMS isolated source; 5 A transformer limit; 30 Ω/100 W fixed ballast; 50 mΩ Kelvin shunt; 0.7 A prototype current limit; 1.2 A hardware OC setting; 25 V voltage limit.,PCB-1 rows,46
4,Controller,Existing STM32 NUCLEO-F446RE plug-in module; do not purchase a bare STM32F446RET6 for this carrier design.,Controller,NUCLEO-F446RE
5,Board boundary,"PCB-1 is low-voltage control/sense only. No test-current path, primary mains, shunt load current, ballast, resistor bank or reactor bank routes through PCB-1.",Open gates,16
6,PCB-2 exclusion,"AMC1301/AMC1311/MCP6002 isolated AFE, isolated 12→5 V supply, 2× MCP23017, 2× ULN2803A and 8 latching selector relays belong to PCB-2.",Scope,PCB-1 only
7,RefDes note,"Planned references are symbol-allocation suggestions. Reconcile exact references, pin numbers, values and footprints during schematic capture.",Status,PRE-SCHEMATIC
8,Status labels,SELECTED = project baseline/verified candidate; CANDIDATE = electrical integration pending; VALUE OPEN = do not order; RESERVED = interface/mechanical placeholder.,,
9,OC threshold gate,"Rev-G says 1.2 A but not peak, RMS or instantaneous. Do not freeze threshold resistors until this is decided.",,
10,Bipolar OC proposal,"Because the source current is AC, this BOM proposes two LM311 channels for positive and negative trips. This is not a validated protection design yet.",,
11,K4 conflict,Config v6 lists K4; closure file says K4 was removed and K1 NC owns selector inhibit. No K4 driver assigned until the project decision is reconciled.,,
12,Shunt conflict,Older SIH slide says 20 mΩ; Rev-G config v6 uses 50 mΩ. This workbook follows 50 mΩ as active Phase-A baseline.,,
13,Power rule,NUCLEO 3.3/5 V rails are logic only. External 24 V supplies external relay coils. Never drive coils directly from MCU GPIO.,,
14,Release state,"PRE-SCHEMATIC / NOT PROCUREMENT-RELEASED. No KiCad schematic, ERC/DRC, physical calibration or safety validation is claimed.",,
<PARSED TEXT FOR SHEET: 2 / 6 TABS
TAB NAME: PCB1 BOM>
index,PCB-1 PRE-SCHEMATIC BOM,Unnamed: 1,Unnamed: 2,Unnamed: 3,Unnamed: 4,Unnamed: 5,Unnamed: 6,Unnamed: 7,Unnamed: 8,Unnamed: 9,Unnamed: 10
0,Planned RefDes for BOM-first KiCad capture. No existing schematic RefDes or connectivity is implied.,,,,,,,,,,
1,,,,,,,,,,,
2,Planned RefDes,Block,Component / value,MPN / order code,Manufacturer,Qty,Package / footprint class,Key electrical rating,Status,Reason / schematic dependency,Source URL
3,MOD1,Controller,NUCLEO-F446RE module,NUCLEO-F446RE,STMicroelectronics,1,Module + two Morpho receptacles,"STM32F446RE, 3.3 V GPIO; owned",SELECTED / OWNED,Use as plug-in controller; integrated ST-LINK means no extra programmer purchase required.,https://www.st.com/en/evaluation-tools/nucleo-f446re.html
4,"J1,J2",Carrier sockets,2×19 Morpho socket strips,SSW-119-02-T-D,Samtec,2,"2.54 mm, 2-row THT socket",38 contacts each,CANDIDATE,"Check mechanical height, connector row spacing and physical NUCLEO revision before placement.",https://www.samtec.com/products/ssw-119-02-t-d
5,U1,OC sense,"Current-sense amplifier, gain 20 V/V",INA240A1D,Texas Instruments,1,SOIC-8,2.7–5.5 V; −4 to +80 V common-mode; −40…+125 °C,SELECTED / REV-G,Independent hardware OC channel using external 50 mΩ Kelvin shunt; finalize REF pins and input polarity.,https://www.ti.com/lit/ds/symlink/ina240.pdf
6,"U2,U3",Bipolar OC,"High-speed comparator, dual polarity",LM311P,Texas Instruments,2,PDIP-8,0…70 °C commercial grade; open-collector,CANDIDATE / PROPOSED,"One positive and one negative threshold channel for AC. Verify common-mode, offset, hysteresis and cabinet temperature margin.",https://www.ti.com/lit/ds/symlink/lm311.pdf
7,U4,OC latch,Dual D flip-flop with async PRE/CLEAR,SN74HC74N,Texas Instruments,1,PDIP-14,2–6 V; −40…+85 °C,SELECTED / FUNCTION,"Hardware OC latch; define safe POR state, reset priority and avoid PRE/CLEAR simultaneous assertion.",https://www.ti.com/lit/ds/symlink/sn74hc74.pdf
8,U5,Heartbeat watchdog,Dual retriggerable monostable,CD74HC123E,Texas Instruments,1,PDIP-16,2–6 V; −55…+125 °C,SELECTED / REV-G,"Project R=220 kΩ and C=1 µF, nominal ~154 ms. Verify exact datasheet timing equation and tolerance corners.",https://www.ti.com/lit/ds/symlink/cd74hc123.pdf
9,U6,Thermal / UVLO diagnostic,Dual comparator,LM393BIDR,Texas Instruments,1,SOIC-8,2–36 V supply family; B-grade candidate,CANDIDATE,NTC diagnostic and optional 24 V UVLO; independent NC thermal switch remains external hardwired cutoff.,https://www.ti.com/lit/ds/symlink/lm393.pdf
10,U7,Safe-start reset,"3.3 V supervisor, open-drain RESET",TPS3808G33DBVR,Texas Instruments,1,SOT-23-6,3.3 V supervisory threshold family,RECOMMENDED CANDIDATE,Deterministic reset state for logic/latch; prove all relay permits remain OFF during power-up and brownout.,https://www.ti.com/lit/ds/symlink/tps3808.pdf
11,U8,OC reference,Adjustable shunt reference,TL431AIDBZR,Texas Instruments,1,SOT-23-3,2.495 V nominal; cathode bias current required,CANDIDATE,Reference candidate for INA240 REF/threshold network; calculate bias and loading before freeze.,https://www.ti.com/lit/ds/symlink/tl431.pdf
12,U9,Permit logic,Quad 2-input AND gate,SN74HC08N,Texas Instruments,1,PDIP-14,2–6 V logic family,CONDITIONAL,Use only if logic is needed to combine OC_OK/thermal_OK/supply_OK. Remove if redundant to hardwired logic.,https://www.ti.com/lit/ds/symlink/sn74hc08.pdf
13,"OP1,OP2",Source feedback,AC-input optocoupler,H11AA1,Vishay,2,DIP-6,5 kV RMS device isolation; pin 6 base; pin 3 NC,SELECTED / REV-G,Zero-cross and source-present. Calculate series resistors for maximum measured transformer secondary voltage.,https://www.vishay.com/docs/83608/h11aa1.pdf
14,"Q1,Q2,Q3",Relay drivers,N-channel MOSFET,"2N7002,215",Nexperia,3,SOT-23,60 V VDS; 300 mA drain-current family,CANDIDATE,"Low-side coil drivers for K2, K3 and KREQ. Verify actual coil currents and release clamp strategy.",https://www.nexperia.com/product/2N7002
15,"D1,D2,D3",Relay clamp,Flyback / transient suppression diode,1N4007-E3/54,Vishay,3,DO-204AL axial THT,1 A average; 1000 V repetitive reverse,CANDIDATE / TIMING CHECK,"Plain diode may slow relay release; if fast cutoff required, calculate a TVS/Zener clamp and verify dropout time.",https://www.vishay.com/docs/88503/1n4001.pdf
16,D4,24 V input clamp,TVS diode,SMBJ30A,Littelfuse,1,SMB / DO-214AA,30 V standoff; clamp voltage needs system check,CANDIDATE,"Check peak clamp voltage and energy against 24 V supply tolerance, relay coil and 60 V MOSFET limits.",https://www.littelfuse.com/products/tvs-diodes/surface-mount/smbj
17,F1,24 V coil-rail protection,Resettable PTC,MF-R050,Bourns,1,Radial THT,0.50 A hold-current class; temperature derating,CANDIDATE,"Select from summed coil current, cable fault current and ambient temperature; conventional fuse may be better coordinated.",https://www.bourns.com/docs/product-datasheets/mfr.pdf
18,J3,24 V control entry,2-position 5.08 mm PCB header,1757242,Phoenix Contact,1,"MSTBA 2,5/2-G-5,08 THT",12 A connector family rating,CANDIDATE,External coil-control supply only. Connector rating does not establish PCB creepage/clearance.,https://www.phoenixcontact.com/en-us/products/pcb-header-mstba-25-2-g-508-1757242
19,J4,Safety / relay interface,10-position 5.08 mm header,1757323,Phoenix Contact,1,"MSTBA 2,5/10-G-5,08 THT",10 positions; define pin current/wire size,CANDIDATE,"Proposed K1 aux, K2/K3/KREQ coil and feedback interface; pinout needs interface drawing.",https://www.phoenixcontact.com/en-in/products/pcb-header-mstba-2510-g-508-1757323
20,J5,18 V AC sense,2-position 5.08 mm header,1757242,Phoenix Contact,1,"MSTBA 2,5/2-G-5,08 THT",Low-current sense only,CANDIDATE,Only H11AA1 input branch; no transformer/load current through PCB-1.,https://www.phoenixcontact.com/en-us/products/pcb-header-mstba-25-2-g-508-1757242
21,J6,Shunt Kelvin sense,2-position JST XH header,B2B-XH-A(LF)(SN),JST,1,2.50 mm THT,Sense wires only,CANDIDATE,"Four-terminal external shunt; Kelvin input only, never the load-current path.",https://www.jst-mfg.com/product/pdf/eng/eXH.pdf
22,J7,PCB-2 AFE receiver,6-position JST XH header,B6B-XH-A(LF)(SN),JST,1,2.50 mm THT,Differential current/voltage outputs,RESERVED / INTERFACE,"Need output common-mode, return reference, cable and isolation-boundary pinout.",https://www.jst-mfg.com/product/pdf/eng/eXH.pdf
23,J8,PCB-2 I2C interface,4-position JST XH header,B4B-XH-A(LF)(SN),JST,1,2.50 mm THT,"3V3, GND, SDA, SCL",CANDIDATE,PB8/PB9 I2C1 at 400 kHz; one pull-up pair total across assembled bus.,https://www.jst-mfg.com/product/pdf/eng/eXH.pdf
24,J9,Pi isolated UART,4-position JST XH header,B4B-XH-A(LF)(SN),JST,1,2.50 mm THT,"3.3 V TTL, GND, TX, RX",CANDIDATE,External galvanically isolated USB-UART required; normal USB-TTL is not equivalent.,https://www.jst-mfg.com/product/pdf/eng/eXH.pdf
25,J10,NTC diagnostic,2-position JST XH header,B2B-XH-A(LF)(SN),JST,1,2.50 mm THT,10 kΩ NTC input,CANDIDATE,NTC is diagnostic only; independent NC thermal switch stays in hardwired chain.,https://www.jst-mfg.com/product/pdf/eng/eXH.pdf
26,"R1,R2",H11AA1 input,Series current-limiting resistors,"4.7 kΩ, 1%, 0.5 W (MPN TBD)",Yageo/equivalent,2,Axial THT,Calculate power at max secondary voltage,VALUE CANDIDATE,One per optocoupler. Derive current and resistor derating from measured worst-case voltage.,https://www.vishay.com/docs/83608/h11aa1.pdf
27,"R3,R4",H11AA1 output,Logic pull-ups,"10 kΩ, 1%",Yageo/equivalent,2,0805 or axial,3.3 V pull-up,CANDIDATE,"Confirm output transistor connection, logic polarity and zero-cross pulse width.",https://www.vishay.com/docs/83608/h11aa1.pdf
28,"R5,R6",INA240 input filter,Matched series resistors,"10 Ω, 0.1%",Vishay,2,0805,Matched pair; filter corner TBD,CANDIDATE,Populate only if RC bandwidth and delay preserve required hardware trip response.,https://www.ti.com/lit/ds/symlink/ina240.pdf
29,C1,INA240 input filter,Differential capacitor,"1 nF C0G, 50 V (MPN TBD)",Murata/TDK/equivalent,1,0805,"1 nF, C0G, 5% or better",VALUE OPEN,Placeholder only. Calculate bandwidth/delay against OC response-time requirement.,https://www.ti.com/lit/ds/symlink/ina240.pdf
30,R7,TL431 bias,Cathode bias resistor,"2.2 kΩ, 1% (provisional)",Yageo/equivalent,1,0805,Check min cathode current and dissipation,CANDIDATE,Do not freeze until reference loading and power rail tolerance are defined.,https://www.ti.com/lit/ds/symlink/tl431.pdf
31,R8-R11,OC threshold networks,Precision positive/negative trip dividers,Values and MPN TBD,TBD,4,0.1% thin-film; package TBD,Threshold depends on locked 1.2 A definition,VALUE OPEN / DO NOT ORDER,"Need peak/RMS/instantaneous definition, INA240 VREF, hysteresis and trip tolerance.",https://www.ti.com/lit/ds/symlink/lm311.pdf
32,"R12,R13",Comparator outputs,Open-collector pull-ups,"4.7 kΩ, 1%",Yageo/equivalent,2,0805,Pull to 3.3 V latch logic,CANDIDATE,Verify latch polarity and wired-OR behavior.,https://www.ti.com/lit/ds/symlink/lm311.pdf
33,R14,Watchdog RC,Timing resistor,"220 kΩ, 1%",Yageo/equivalent,1,Axial THT or 0805,Rev-G timing value,SELECTED / VALUE,With 1 µF nominal; validate both HC123 channels and R/C temperature/tolerance corners.,https://www.ti.com/lit/ds/symlink/cd74hc123.pdf
34,C2,Watchdog RC,Timing capacitor,"1 µF film, 10% (MPN TBD)",WIMA/KEMET/equivalent,1,Radial film THT,1 µF stable dielectric,SELECTED / VALUE,Project baseline; verify pulse width across tolerance/temperature.,https://www.ti.com/lit/ds/symlink/cd74hc123.pdf
35,R15,NTC diagnostic,Divider pull-up,"10 kΩ, 1%",Yageo/equivalent,1,0805,Pairs with 10 kΩ NTC at 25 °C; beta TBD,CANDIDATE,Exact NTC beta curve and temperature mapping required before firmware conversion.,https://www.ti.com/lit/ds/symlink/lm393.pdf
36,"R16,R17",NTC trip,Comparator threshold/hysteresis,Values TBD,TBD,2,Precision SMD,Trip point depends on sensor curve and mounting,VALUE OPEN / DO NOT ORDER,"Need exact sensor, mounting location, trip temperature and hysteresis.",https://www.ti.com/lit/ds/symlink/lm393.pdf
37,"R18,R19",24 V UVLO,Divider resistors,150 kΩ / 18 kΩ provisional,Yageo/equivalent,2,0805,1%; divider scaling only,VALUE OPEN / CALCULATE,Final threshold from PSU tolerance and exact relay dropout/pickup specification.,https://www.ti.com/lit/ds/symlink/lm393.pdf
38,R20-R22,MOSFET gates,Series gate resistors,"100 Ω, 1%",Yageo/equivalent,3,0805,One per driver,CANDIDATE,"Check GPIO drive, gate capacitance and switching edge.",https://www.nexperia.com/product/2N7002
39,R23-R25,MOSFET gates,Gate pull-down resistors,"100 kΩ, 1%",Yageo/equivalent,3,0805,One per driver,CANDIDATE,Forces relay drivers OFF during reset or floating MCU pins.,https://www.nexperia.com/product/2N7002
40,"R26,R27",I2C bus,I2C pull-up pair,"4.7 kΩ, 1%",Yageo/equivalent,2,0805,One pair across entire bus only,CONDITIONAL,Do not populate if PCB-2 or another connected board already has pull-ups.,https://www.microchip.com/en-us/product/mcp23017
41,R28-R31,LED indicators,LED current-limiting resistors,"1 kΩ, 1%",Yageo/equivalent,4,0805,Check LED Vf and required current,CANDIDATE,One per status LED; verify MCU sink/source current.,https://www.st.com/resource/en/user_manual/um1724-.pdf
42,LED1-LED4,Panel status,PWR / RUN / READY / FAULT LEDs,"3 mm LED, exact MPN TBD",TBD,4,3 mm THT,Low-current indicator; color per legend,RESERVED,Panel meaning/color mapping not yet frozen.,https://www.st.com/resource/en/user_manual/um1724-.pdf
43,S1,Fault reset,Momentary NO switch,"6×6 mm tactile, MPN TBD",TBD,1,THT or SMD,Normally open momentary,CANDIDATE,"Reset request only after cause is absent; cannot bypass E-stop, guard or thermal chain.",https://www.ti.com/lit/ds/symlink/sn74hc74.pdf
44,BZ1,Fault annunciation,3.3 V active buzzer,MPN TBD,TBD,1,THT or SMD,Current/sound pressure TBD,RESERVED,Add transistor driver if buzzer current exceeds GPIO capability.,https://www.st.com/resource/en/user_manual/um1724-.pdf
45,C3-C11,IC decoupling,100 nF ceramic capacitors,"100 nF X7R 50 V, MPN TBD",Murata/TDK/equivalent,9,0603/0805 SMD,One local cap per IC supply,SELECTED / VALUE,Place close to U1-U9 supply pins; add more if final topology needs them.,https://www.ti.com/lit/ds/symlink/ina240.pdf
46,"C12,C13",Rail bulk,10 µF ceramics,"10 µF X7R 35 V, MPN TBD",Murata/TDK/equivalent,2,1206 SMD,Check effective capacitance under bias,CANDIDATE,Local protected-rail bulk; final need depends on power tree and cable length.,https://www.ti.com/lit/ds/symlink/tps3808.pdf
47,"C14,C15",Reference/analog,1 µF ceramics,"1 µF X7R 25 V, MPN TBD",Murata/TDK/equivalent,2,0805 SMD,25 V,CANDIDATE,Use only where required by final reference/regulator layout.,https://www.ti.com/lit/ds/symlink/tl431.pdf
48,TP1-TP8,Test points,Loop test points / probe pads,"PCB pad or test loop, MPN TBD",TBD,8,THT loop / PCB pad,"3V3, 5V, 24V, GND, OC_SENSE, OC_TRIP, WD_OK, SOURCE_PRESENT",RESERVED,All test points are low-voltage/signal only; never expose high-current test path.,https://www.st.com/resource/en/user_manual/um1724-.pdf
<PARSED TEXT FOR SHEET: 3 / 6 TABS
TAB NAME: Pin Map>
index,PCB-1 MCU / MORPHO PIN PLAN,Unnamed: 1,Unnamed: 2,Unnamed: 3,Unnamed: 4,Unnamed: 5
0,ST UM1724 Rev 17 pin map cross-check. Solder-bridge alternatives on CN6-36 and CN6-38 must be checked on the physical NUCLEO-F446RE.,,,,,
1,,,,,,
2,Signal,STM32 pin,Morpho position,Direction,Project role,Constraint
3,Current AFE P,PA0 / ADC1_IN0,CN6-28,Analog input,Current differential P,Pair with PA1; verify simultaneous ADC acquisition and common-mode.
4,Current AFE N,PA1 / ADC1_IN1,CN6-30,Analog input,Current differential N,Pair with PA0; match analog input filter.
5,Voltage AFE P,PA4 / ADC1_IN4,CN6-32,Analog input,Voltage differential P,Pair with PB0.
6,Voltage AFE N,PB0 / ADC1_IN8,CN6-34,Analog input,Voltage differential N,Pair with PA4; verify ADC dual-mode configuration.
7,Zero-cross,PB4 / TIM3_CH1,CN10-27,Digital/timer input,H11AA1 #1,3.3 V pull-up; define input polarity and filter.
8,Source present,PB5,CN10-29,Digital input,H11AA1 #2,Active-low as configured.
9,K1 aux/source-off,PB10,CN10-25,Digital input,K1 auxiliary NC,Separate from AC source-present indication.
10,Watchdog heartbeat,PB15,CN10-26,Digital output,100 Hz CD74HC123 trigger,Hardware watchdog must drop permit if pulses stop.
11,K2 feedback,PC0,CN6-38,Digital input,Heartbeat relay feedback,Check Morpho solder bridges: PC0/PB8 is an alternate pin function.
12,Thermal diagnostic,PC1 / ADC3_IN11,CN6-36,Analog input,10 Hz NTC diagnostic,Check Morpho solder bridges: PC1/PB9 is an alternate pin function.
13,OC status,PB13,CN10-30,Digital input,Hardware OC latch status,Status only; safety permit remains hardware controlled.
14,KREQ control,PC5,CN10-06,Digital output,24 V relay request,MOSFET gate only; no coil direct from MCU.
15,I2C SCL,PB8 / I2C1_SCL,CN10-03,Open drain,"Selector bus, 400 kHz",Confirm PC0 is not selected through alternate pin solder bridge.
16,I2C SDA,PB9 / I2C1_SDA,CN10-05,Open drain,"Selector bus, 400 kHz",Confirm PC1 is not selected through alternate pin solder bridge.
17,UART TX,PA9 / USART1_TX,CN10-21,Digital output,1 Mbps isolated UART,External galvanically isolated USB-UART module required.
18,UART RX,PA10 / USART1_RX,CN10-33,Digital input,1 Mbps isolated UART,Confirm connector TX/RX naming direction.
19,3V3,3V3,CN6-16,Power,Logic only,Not for coil power.
20,5V,+5V,CN6-18,Power,Logic/reference,Avoid back-powering; confirm Nucleo jumper/source arrangement.
21,Grounds,GND / AGND,CN10-09 / CN10-32,Reference,Digital and analog return,Respect PCB1-to-PCB2 isolation and return-domain definition.
<PARSED TEXT FOR SHEET: 4 / 6 TABS
TAB NAME: System Boundary>
index,PCB-1 / PCB-2 / OFF-BOARD ALLOCATION,Unnamed: 1,Unnamed: 2,Unnamed: 3,Unnamed: 4,Unnamed: 5
0,Physical division of the design. PCB-1 contains no test-current path and does not absorb PCB-2 metrology or selector relay circuitry.,,,,,
1,,,,,,
2,Item,Qty,Allocation,Project baseline / role,PCB-1 handling,Status
3,Raspberry Pi 3B+,1,External host,"HMI, profile, storage, analysis and reporting",Isolated UART connector only,OWNED / EXTERNAL
4,NUCLEO-F446RE,1,PCB-1,Deterministic STM32 controller and DAQ,Plug-in controller module,OWNED / PCB-1
5,12 V industrial PSU,1,External / PCB-2,Selector relay supply domain,Not routed as a PCB-1 power entry in Rev-H plan,OWNED / EXTERNAL
6,24 V industrial PSU,1,External control,Safety relay coil supply,J3 supplies low-voltage relay interface/coil domain,OWNED / EXTERNAL
7,18 V / 5 A transformer,1,External source,18 V RMS isolated low-energy source,J5 sense only to H11AA1; no load current on PCB,OWNED / EXTERNAL
8,K1 contactor,1,Off-board,"Siemens 3RT2016-1BB44-3MA0 class, 24 VDC coil, 2NO+2NC aux",Coil permit and auxiliary feedback interface,OFF-BOARD
9,K2 heartbeat relay,1,Off-board,"Omron G2R-2-SN DC24(S) class, 24 V DPDT",Q1 coil driver and feedback,OFF-BOARD / verify suffix
10,KREQ relay,1,Off-board,"Omron G2R-1-S DC24 class, 24 V SPDT",Q3 coil driver,OFF-BOARD / verify suffix
11,K3 OC permit relay,1,Off-board,"24 V coil, at least 1NO+1NC",Q2 coil driver; MPN unresolved,OFF-BOARD / MPN OPEN
12,K4 selector inhibit,1,Conflict,12 V coil and 1NC+1NO in config v6,No driver allocated pending architecture decision,OPEN / DO NOT POPULATE
13,E-stop,1,Off-board hardwired,"Mushroom, 2×NC, twist release",Series Level-0 safety loop,OFF-BOARD / MPN TBD
14,Guard switch,1,Off-board hardwired,Guard contact in series safety chain,Series Level-0 safety loop,OFF-BOARD / MPN TBD
15,Thermal NC switch,1,Off-board hardwired,NC 75–90 °C class,"Independent series cutoff, not software bypassable",OFF-BOARD / MPN TBD
16,10 kΩ NTC,1,External sensor,B3950 family candidate,J10 diagnostic only,OFF-BOARD / curve TBD
17,50 mΩ Kelvin shunt,1,External load path,Rev-G active 4-terminal prototype shunt,"Sense wires only, never load current on PCB",OFF-BOARD / rating to verify
18,30 Ω / 100 W ballast,1,External load path,Mandatory fixed series ballast,No PCB-1 footprint,OFF-BOARD
19,10/20/40/80 Ω trim bank,4,External load path,Resistor trim sections,No PCB-1 footprint,OFF-BOARD
20,15 × 10 mH reactors,15,External load path,"Each ≥3 A prototype capable; measure L(f,I,T), DCR, temperature rise",No PCB-1 footprint,OFF-BOARD / qualify
21,PCB-2 isolated AFE,1,PCB-2,"AMC1301, AMC1311, MCP6002, isolated 12→5 V supply",Differential outputs received at J7,PCB-2 / EXCLUDED
22,PCB-2 selector controller,1,PCB-2,"2× MCP23017, 2× ULN2803A, 8 latching DPDT relays",I²C only via J8,PCB-2 / EXCLUDED
23,Isolated USB-UART,1,Off-board interface,"Galvanically isolated 3.3 V side, 1 Mbps",J9 interface only,OFF-BOARD / MPN TBD
24,ST-LINK,1,On NUCLEO,Integrated ST-LINK/V2-1,No additional programmer line,INTEGRATED
25,Mains isolator / primary fuse,1,External enclosure,2-pole isolator and coordinated fuse,No mains wiring on PCB-1,OFF-BOARD / coordinate
26,Secondary fuse / TVS,1,External source,5 A backup fuse and 30 V standoff TVS candidate,External transformer secondary protection,OFF-BOARD / verify
<PARSED TEXT FOR SHEET: 5 / 6 TABS
TAB NAME: Open Gates>
index,PRE-SCHEMATIC DESIGN GATES,Unnamed: 1,Unnamed: 2,Unnamed: 3,Unnamed: 4,Unnamed: 5
0,Close these before BOM freeze. Candidate values are not purchase instructions until their electrical dependencies are resolved.,,,,,
1,,,,,,
2,Gate,Open item,Why it blocks BOM freeze,Current position,Closure evidence,Status
3,G01,"1.2 A means peak, RMS or instantaneous?",AC peak/RMS difference changes comparator setting.,Config v6 gives 1.2 A without qualifier.,Signed definition plus threshold calculation for both polarities.,BLOCKS OC VALUES
4,G02,Approve bipolar OC topology,A single one-sided threshold may miss one AC polarity.,Two LM311 channels proposed.,"Schematic, input range, hysteresis, trip delay and fault injection.",PROPOSED / OPEN
5,G03,Latch POR and reset truth table,74HC74 asynchronous PRE/CLEAR must fail safe at startup.,SN74HC74 plus TPS3808 candidate.,"POR waveform, manual-reset conditions and proof K3 stays OFF.",BLOCKS SAFETY
6,G04,K3 permit-chain wiring,OC/thermal fault must remove permit without firmware.,K3 24 V role in project baseline.,"Hardwired diagram, exact coil data, dropout time and fault tests.",BLOCKS SAFETY
7,G05,Resolve K4 config/closure conflict,"Config lists K4; closure note says K4 removed, K1 NC inhibit instead.",No K4 driver assigned.,One architecture decision and matching config/firmware/PCB plan.,ARCHITECTURE CONFLICT
8,G06,Resolve 20 mΩ vs 50 mΩ shunt mismatch,"Sensitivity, burden and trip calibration differ.",50 mΩ selected from Rev-G config v6.,Freeze active config or issue new revision and recalculate.,WORKING BASELINE 50 mΩ
9,G07,Rail/reference power budget,Analog and relay logic must have valid rails and returns.,NUCLEO 3V3/5V logic; external 24V coil rail.,"Worst-case current, tolerance, sequencing, UVLO and ground plan.",OPEN
10,G08,Exact relay coil currents and release timing,"FET, clamp and fuse ratings depend on real loads.",K2/KREQ families known; K3 MPN missing.,"Exact order code, coil resistance/current, socket, measured drop-out.",OPEN
11,G09,H11AA1 series resistor calculation,Secondary max voltage determines input current and dissipation.,Two H11AA1 channels planned.,"Measured/nameplate max secondary, resistor power and derating.",OPEN
12,G10,NTC exact beta curve and trip value,Thermal diagnostic conversion depends on sensor and mount.,10k/B3950 family candidate.,"Exact MPN, mount, temperature threshold, hysteresis and test.",OPEN
13,G11,24V UVLO threshold,Relay pickup/dropout and PSU tolerance determine safe limit.,LM393 channel may be used.,PSU range and exact relay dropout/pickup specifications.,OPEN
14,G12,ADC interface and anti-alias filter,Single-ended STM32 pins receive differential pairs; RC affects bandwidth/delay.,PA0/PA1 current and PA4/PB0 voltage sample pairs.,"AFE common-mode range, ADC sample time, 40 kS/s filter simulation and calibration.",OPEN
15,G13,PCB-2 connector ground / pinout,Wrong return can damage ADC or break isolation.,J7 6-way analog header reserved.,"Interface drawing with pin numbering, grounds, power direction and cable length.",OPEN
16,G14,NUCLEO mechanical and solder-bridge check,"Socket stack, USB access and PC0/PC1 alternate mapping depend on actual board.",Samtec socket candidate; CN6-36/38 alternatives flagged.,"Board revision/STEP, measured height, solder-bridge setting and 3D fit.",OPEN
17,G15,PCB creepage/clearance requirements,Connector rating does not establish PCB spacing.,PCB-1 is low-voltage controller; AC is sense-only.,"Working voltage, pollution degree, altitude, insulation class, CTI/material and fab rules.",BLOCKS LAYOUT
18,G16,Finalize passive/LED/buzzer/harness MPNs,Candidates/placeholders are not purchase-ready.,Open values are deliberately marked in BOM.,"Calculated value, approved vendor, footprint, lifecycle and alternate.",OPEN
<PARSED TEXT FOR SHEET: 6 / 6 TABS
TAB NAME: Sources>
index,PROJECT INPUTS & MANUFACTURER SOURCES,Unnamed: 1,Unnamed: 2,Unnamed: 3
0,Use official data sheets during schematic capture and procurement; no substitute or alternate is silently pre-approved.,,,
1,,,,
2,Source,Authority,Supports,URL / location
3,Rev-G config v6,User-supplied project archive,"18 V, 30 Ω ballast, 50 mΩ shunt, 0.7 A prototype limit, 1.2 A OC, pin map and sample timing",MCB_SIH2026_REV_G_10_10/config/project_config.json
4,R&D source-selection / closure file,User-supplied project archive,K4 conflict and K1 NC selector inhibit note,MCB_SIH2026_REV_G_10_10/RND_SOURCE_SELECTION_AND_CLOSURE.md
5,PCB-1 engineer instructions,User-supplied file,BOM/verification/release workflow and safety requirements,Pasted text(3).txt
6,Phase-A blueprint BOM / compatibility rules,User-supplied file,System BOM and boundary rules; separate Kelvin wiring and off-board reactor acceptance,Pasted text (3)(1).txt
7,NUCLEO-F446RE UM1724 Rev 17,STMicroelectronics,Morpho pin map; PC0/PB8 and PC1/PB9 solder-bridge alternatives,https://www.st.com/resource/en/user_manual/um1724-.pdf
8,INA240 datasheet,Texas Instruments,"Gain, common-mode and operating ratings",https://www.ti.com/lit/ds/symlink/ina240.pdf
9,LM311 datasheet,Texas Instruments,Comparator rating and package details,https://www.ti.com/lit/ds/symlink/lm311.pdf
10,SN74HC74 datasheet,Texas Instruments,"Dual flip-flop, async preset/clear",https://www.ti.com/lit/ds/symlink/sn74hc74.pdf
11,CD74HC123 datasheet,Texas Instruments,Retriggerable monostable timing,https://www.ti.com/lit/ds/symlink/cd74hc123.pdf
12,LM393 datasheet,Texas Instruments,Dual comparator,https://www.ti.com/lit/ds/symlink/lm393.pdf
13,TPS3808 datasheet,Texas Instruments,Supervisor candidate,https://www.ti.com/lit/ds/symlink/tps3808.pdf
14,TL431 datasheet,Texas Instruments,2.495 V reference and bias requirements,https://www.ti.com/lit/ds/symlink/tl431.pdf
15,H11AA1 datasheet,Vishay,"AC input optocoupler, pin map and isolation",https://www.vishay.com/docs/83608/h11aa1.pdf
16,2N7002 product page,Nexperia,N-channel MOSFET candidate,https://www.nexperia.com/product/2N7002
17,SSW-119-02-T-D,Samtec,"2×19, 2.54 mm socket candidate",https://www.samtec.com/products/ssw-119-02-t-d
18,Phoenix 1757242 / 1757323,Phoenix Contact,2-way and 10-way 5.08 mm headers,https://www.phoenixcontact.com/en-us/products/pcb-header-mstba-25-2-g-508-1757242
19,JST XH series,JST,2.50 mm signal connector family,https://www.jst-mfg.com/product/pdf/eng/eXH.pdf
20,Bourns MF-R series,Bourns,PTC fuse family and thermal derating,https://www.bourns.com/docs/product-datasheets/mfr.pdf