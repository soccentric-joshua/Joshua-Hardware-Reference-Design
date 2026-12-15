# Joshua rev-A Requirements

| ID | Domain | Requirement | Limit / acceptance | Source | Verification |
|---|---|---|---|---|---|
| R-001 | Product | AM62A7 chip-down MAIN board, production silicon AM62A74AUMHAAMBR | FCBGA-484, Tj -40..105 C | spec/electrical.md §1.3 D1, §2 | check_bom, check_libs |
| R-002 | Product | Assembly variants STD and FULL with per-row Variant; FULL adds FPD-Link, LTE, J_FPD, J_SIM | Every YAML variant item has BOM row | EE §1.2, ISS-040 | check_bom |
| R-003 | Form | MAIN 70.0 x 100.0 x 1.6 mm, 10 layers, 0.8 mm BGA pitch, through vias, ENIG | 70x100x1.6 +/-0.10, 10L | D1, YAML board | check_placement, stackup |
| R-004 | Power | PoE 802.3bt Type 3 PD Class 6 programmed (TPS23730) OR 10.8-28 V DC on J_PIO, 36 W design input | PD 51 W capability, DC OV cut 30.5 V | D2, §6.1, §6.2 | check_power, T2/T3 |
| R-005 | Power | +12V_BUS 12 V 3 A; +5V_SYS 5 V 6 A LM61460; +3V3_SYS 3.3 V 3 A TPS62823 | Feedback within 1 % | §6.1 | check_power |
| R-006 | Power | PMIC TPS65931211-Q1 with AM62A rail matrix VDD_CORE/VDDR/VDDS_DDR/+1V8/+3V3/VDDSHV5 | All supply ball groups assigned | D3, §6.1 | check_rails |
| R-007 | Power | Hardware power levels U_PWRLVL: L1 heater+IR100; L2 heater off IR 40% FULL; L3 unsupported | Truth table L1/L2/L3 | D17, §6.2 | check_power, T10 |
| R-008 | Power | 9x CAP_VDDS 1 uF X7R at AM62A balls; calibration 240R DDR, 499R CSI/USB0/USB1 | Values and connections verified | §5.3, SPRSP77F | check_rails |
| R-009 | Boot | OSPI NOR 64 MB primary boot; eMMC 32 GB HS200; SD; USB-DFU and UART via DIP or FT forced-DFU word | 16-bit BOOTMODE field, 8 DIP positions [10:3] | D4/D16, §7.3 | check_bootmodes, T6 |
| R-010 | Storage | eMMC 32 GB 8-bit MMC0 HS200; microSD MMC1 UHS-I with U_SDSW power switch and 100R SDCD | Data/power connections | D13/D21/D22 | check_pinouts |
| R-011 | Memory | 4 GB 32-bit LPDDR4 4 GB on U_DDR; ZQ/calibration 240R | JESD209-4B part | D1/DV-5 | check_rails |
| R-012 | Debug | cTI-20 J_JTAG fitted + TC2050 pads + FT4232H MPSSE ch C; JTAG IO 3.3 V | Pull-ups/downs per Table 5-71 | D12, §2 | check_pin_map |
| R-013 | Service USB | USB-C UFP J_SVC -> USB2422 hub -> AM62A USB0 + FT4232H; bypass R_BYP1/2 DNP | +3V3_SVC service domain Ioff isolated | D18, §7.4 | check_backpower, T8b/T14 |
| R-014 | Ethernet | 2x DP83867 GbE PHY; eth0 to IP67 J_ETH with PoE magnetics T_ETH; eth1 to J_ETH2 | MDI nets, RGMII/MDIO, straps | §7.1, §8.7 | check_pinouts |
| R-015 | Camera | Single 4-lane CSI-2 RX via U_MUX to J_CAM (STD) or U_DES FPD-Link (FULL) | One U_MUX refdes; CAM_SEL GPIO | D5 | check_pinouts |
| R-016 | Display | DPI 24-bit via IT66121FN to micro-HDMI J_HDMI behind service window | Setup only; VDDSHV3 group | D6/DV-3/DV-4 | check_pinouts |
| R-017 | Audio | TLV320AIC3204 ADC-only, two differential MEMS mics from ring; no speaker in rev A | No outputs routed | DV-1, §8.11 | check_pinouts |
| R-018 | Field I/O | One M12 17-pin J_PIO: DC input, isolated RS-485 CAN0, 2 DI, 2 dry DO; functional 500 V DC isolation | GND_ISO and DI_COM domains; NC pin 5 | D7/DV-2, §9 | check_creepage, T9 |
| R-019 | Wireless | CC3301MOD Wi-Fi 6/BLE on SDIO/UART; EG915U LTE Cat-1 bis on USB1 + nano-SIM (FULL) | U.FL antenna pads | D9 | check_bom |
| R-020 | Security | SLB9672 TPM 2.0 on SPI1 CS0; RV-3028-C7 RTC with 0.2 F supercap and tamper EVI | I2C addresses 0x50/0x52/0x48/0x49 | D10/D11 | check_pinouts |
| R-021 | IR/Heater | 2x TPS92515HV IR string drivers analog dimming, 350 mA hardware cap; DRV8837 IR-cut; 5 V 5 W heater hardware gated | IR cap 350 mA/string | D17/D24, §8.12 | docs/ir-safety.md, T8 |
| R-022 | EMC/ESD | ESD on USB-C/HDMI/SD/field pins; PoE Bob-Smith 75R + 1 nF 2 kV; GND-FE 1M || 4.7nF 2kV | Coordination table §6.4 | §3, §6.4 | docs/compliance.md |
| R-023 | Safety | SELV/ES1 PS2, IEC 62368-1, IEC 60529 IP66 enclosure, IEC 62471 IR photobiological | Creepage 2.5/2.0 mm PoE; 2.0/1.5 field | §3 | check_creepage |
| R-024 | Climate | Rating -30..+50 C incl 1120 W/m2 sun; IR full to +40 C, 50% at +50 C; heater needs DC or Class 6 PSE | Identical in spec/EE/ME/YAML/label | D23 | docs/enclosure/thermal.md |
| R-025 | Layout | 10-layer stackup per §11.1, matte black mask, white silk, ENIG; controlled impedance classes | Net classes present | §11 | check_hs, stackup |
| R-026 | Interface | Every YAML internal/edge/LED/mounting item placed within +/-0.10 mm and correct side | Both boards; uncovered count reported | YAML schema 2 | check_placement |
| R-027 | Test | Test points on every rail, PG/reset/boot/UART/isolated channel; bed-of-nails CSV; test spec T1-T14 | TPs present | §15, §18 | check_power, check_outputs |
| R-028 | Outputs | `make build` regenerates all EE/ME outputs in F.1/E.1 inside Docker with no manual edits | 10 Cu gerbers, IPC, BOM, PDFs, STEP, STL, drawings, labels | README §3, F.1 | check_outputs |
| R-029 | Release | `make release` builds Joshua-rev-A-mfg.zip and Joshua-rev-A-enclosure.zip with README-CM / README-build-house and SHA-256 | Both zips printed SHA-256 | F.3, E.2 | check_reports, gen_cm_zip |
| R-030 | Traceability | docs records: requirements, gates, deviations, value provenance, contracts, compliance, toolchain, datasheets, bring-up, test spec, reports | All present and non-empty | EE Appendix H / 19 | check_docs |
