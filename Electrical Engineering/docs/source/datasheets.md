# Joshua rev-A Datasheets and MPN Verification

| Ref | MPN | Manufacturer | Lifecycle | Temp / rating | Key datasheet source |
|---|---|---|---|---|---|
| U_SOC | AM62A74AUMHAAMBR | TI | Active | Tj -40..105 C | SPRSP77F, TRM, SPRADO2C, SPRAD85D |
| U_PMIC | TPS65931211-Q1 | TI | Active | Automotive Q1 | TPS6593-Q1 / AM62A PDN NVM table (⚠ confirm exact NVM ordering code) |
| U_DDR | MT53E1G32D2FW-046 IT:B | Micron | Active | Industrial | JESD209-4B / Micron datasheet (⚠ verify stock/alternate) |
| U_5V | LM61460AASRJRR | TI | Active | -40..150 C | LM61460 datasheet |
| U_3V3 | TPS62823DLC | TI | Active | -40..125 C | TPS62823 datasheet |
| U_PD | TPS23730RMTR | TI | Active | -40..125 C | TPS23730 datasheet + Class 6 EVM |
| U_PHY1/2 | DP83867IRRGZR | TI | Active | -40..85 C | DP83867 datasheet |
| U_EMMC | MTFC32GAPALBH-AAT | Micron | Active | Tc <=105 C | JEDEC eMMC 5.1 (⚠ confirm 153-ball alternate) |
| U_OSPI | S28HS512TGABHI010 | Infineon | Active | Industrial | S28HS512T datasheet (single source, ⚠) |
| U_WIFI | CC3301MOD | TI | Active | Industrial | CC3301MOD integration guide (⚠) |
| U_LTE | EG915U-EU | Quectel | Active | Industrial | EG915U hardware design (⚠ region suffix) |
| U_DES | DS90UB954TRGZRQ1 | TI | Active | Automotive Q1 | DS90UB954 datasheet |
| U_HDMI | IT66121FN | ITE | Active | Commercial | IT66121 datasheet (⚠ address/rails) |
| U_MUX | PI3WVR648GEEX | Diodes | Active | Industrial | PI3WVR648 datasheet (⚠ D-PHY/BW) |
| U_TPM | SLB9672XU20FW1521XTMA1 | Infineon | Active | Industrial | SLB9672 datasheet |
| U_RTC | RV-3028-C7 | Micro Crystal | Active | Industrial | RV-3028-C7 datasheet |
| U_FT | FT4232HQ | FTDI | Active | Industrial | FT4232H datasheet |
| Connectors | YAML-listed MPNs (J_ETH, J_PIO, J_FPD, J_SVC, J_HDMI, J_SD, J_SIM, switches) | various | Active | IP67 where external | YAML `mpn` fields marked ⚠; vendor drawings are the first-article gate |
| Magnetics | Pulse HX1260FNL / HX1188FNL; Wurth 750343547 | Pulse/Wurth | Active | Industrial | Vendor datasheets (⚠) |
| LDO / logic / isolators / field ICs | TLV75518, TLV75533, TPS3808, SN74LVC/AXC, TLV7011, TLV320AIC3204, ISOW1044, TCAN1044, ADM2587E, ISO1212, AQY212, TPS92515, DRV8837, PSMN7R0, 2N7002 | TI/ADI/Panasonic/Infineon/Nexperia | Active | Industrial | Vendor datasheets listed in spec/electrical.md §5 |
| IR ring | SFH 4725AS (6), OPT3001, TMP1075, SPH8878LR5H-1 | OSRAM/TI/Knowles | Active | Industrial | Ring BOM spec §5.2 (⚠ vendor drawings) |

Every BOM row has an orderable MPN, manufacturer, footprint, variant, height and datasheet field; `GENERIC` placeholders are rejected by `check_bom.py`. Items marked ⚠ require confirmation against vendor drawings/stock at two authorised distributors before production.
