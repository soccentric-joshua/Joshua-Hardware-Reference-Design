# Joshua rev-A Power Rails

| Rail | Source | V | I max | Loads / notes |
|---|---|---|---|---|
| VPOE | RJ45 pairs via D_BR1/2 | 42.5-57 | 0.85 A (36 W at 42.5 V) | PoE primary zone only |
| +12V_BUS | Flyback (T_PD/U_PD) OR DC (LTC4368 + LM74700 OR) | 12.0 (PoE) / 10.8-30.5 (DC) | 3.0 A | Loads >=36 V: LM61460, TPS92515HV, LM5176, LMR36520, LM74700 |
| +5V_SYS | LM61460 | 5.0 | 6 A (4.1 A max load) | PMIC input, TPS62823, heater 1 A, HDMI 5 V, J_EXP 5 V |
| +3V3_SYS | TPS62823 | 3.3 | 3 A (1.6 A peak) | PHYs, CC3301MOD, eMMC VCC, SD, TPM |
| VDD_CORE | PMIC buck | 0.75 (0.85 for 1.4 GHz) | per PDN | VDD_CANUART same source (D19) |
| VDDR_CORE | PMIC buck | 0.85 | per PDN | VDDA_CORE_CSIRX0/USB/DDR_PLL0 via ferrites |
| VDDS_DDR/VDD1/VDD2/VDDQ | PMIC buck | 1.1 / 1.8 | per PDN | LPDDR4 4 GB x32 |
| +1V8_ANA | TLV75518 | 1.8 | 500 mA | VDDS_OSC0, VDDA_MCU/PLL/TEMP/CSI/USB |
| +1V8_IO | PMIC buck | 1.8 | per PDN | OSPI, CC3301 VIO, IT66121 1.8 V, VDDSHV groups |
| +3V3_SOC | PMIC buck/LDO | 3.3 | per PDN | VDDSHV groups incl. DPI, MCU/JTAG, CANUART, USB |
| VDDSHV5 | PMIC LDO VSEL_SD | 3.3/1.8 | per PDN | MMC1 IO UHS-I |
| CAP_VDDS0..6,_MCU,_CANUART | internal LDOs | - | - | 9 x 1 uF X7R 0402 at balls |
| VPP | TLV75518 EN GPIO | 0/1.8 | 400 mA programming | D20 default off/discharged |
| VMON_VSYS | divider from +5V_SYS | ~0.45 at trip | - | power-fail warning |
| +3V8_LTE | LMR36520 FULL | 3.8 | 2 A peak | 470 uF + 100 uF + 33 pF |
| +12V_POC | LM5176 FULL | 12.0 | 1 A | into TPS2HB16 |
| +3V3_SVC | TLV75533 from J_SVC VBUS | 3.3 | 0.3 A | FT4232H, USB2422, U_LSSVC B ports |
| +3V3_ISO | Isolated field supply net | 3.3 | - | ISOW1044/ADM2587E field side |

Bulk/decoupling: +12V_BUS 2x47 uF 50 V polymer + 4x10 uF 50 V X7R; +5V_SYS 2x100 uF 10 V polymer + 4x22 uF; +3V3_SYS 2x47 uF + 22 uF per PHY/Wi-Fi; PMIC outputs per TI PDN; +3V8_LTE 470 uF + 100 uF + 33 pF.
