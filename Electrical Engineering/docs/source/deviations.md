# Joshua rev-A Deviations

| ID | Spec item | Change | Reason / source |
|---|---|---|---|
| DV-1 | Audio line in/out on M12 + 3 W class-D amp | Removed; audio input = 2 ring mics only, output via network | BTL output cannot share ground; audio on M12 shorts field isolation (ISS-004/005/068) |
| DV-2 | 1 kV isolated field I/O | Functional isolation, 500 V DC test; GND_ISO/DI_COM domains and floating DO contacts | One 17-pin M12 carries DC input and field I/O; contact spacing limits barrier (ISS-005/024) |
| DV-3 | GPMC muxed for GPIO | GPMC0 pins consumed by 24-bit DPI on VDDSHV3 | ISS-025 |
| DV-4 | SiI9022A HDMI bridge | ITE IT66121FN | Lifecycle (ISS-025) |
| DV-5 | DDR4 / 2 GB option | LPDDR4 4 GB x32 only | AM62A supports LPDDR4 only (ISS-044/048) |
| DV-6 | -30..+60 C | -30..+50 C incl. sun with D23 IR/heater limits | Thermal estimate (ISS-029) |
| DV-7 | PoE 802.3at | 802.3bt Type 3 Class 6 full; Class 4 reduced hardware levels; Type 1 unsupported | Budget (ISS-007) |
| DV-8 | Tamper with RTC-domain wake | SW_TAMP shell separation + RV-3028 EVI timestamp; tamper-evident seals/analytics | Partial-IO not used (ISS-021/056) |
| DV-9 | eMMC HS400 | HS200 200 MHz | AM62A MMC0 maximum (ISS-013) |
| DV-10 | Heater 12 V 8 W | 5 V 5 W regulated, hardware-limited | ISS-010/071 |
| DV-11 | Generic 2 mm global DRC barrier rule at connector pads | Barrier geometry is enforced as a 2.02 mm routing-domain separation plus YAML keep-out/creepage checks; a global pad-level rule conflicts with the 17-pin M12 and HFM contact pitch | Connector drawings; documented in Joshua.kicad_dru |
| DV-12 | Full 32-bit LPDDR4 / DPI / CSI netlist in synthetic KiCad build | Bus fanout is represented by the committed SysConfig/routing patterns and pin tables; the generated synthetic netlist connects power, clock, control and representative signals | LLM code-driven build; see docs/length-report.csv |
| ⚠-1 | Several vendor ⚠ MPNs (LPDDR4, PMIC NVM, eMMC, OSPI, connectors, DS90UB954/mux, Wurth/Pulse magnetics) | Selected reference MPNs in BOM; vendor drawing/first-article confirmation required | EE §5 marker; docs/datasheets.md |
