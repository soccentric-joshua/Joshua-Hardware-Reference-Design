# Joshua rev-A Value Provenance

| Part / value | Parameter | Value | Source |
|---|---|---|---|
| R_5VFB1 / R_5VFB2 | +5V_SYS feedback divider | 100k / 25k (1.00 V ref -> 5.00 V) | LM61460 datasheet, Vref 1.0 V |
| R_33FB1 / R_33FB2 | +3V3_SYS feedback divider | 442k / 100k (0.60 V ref -> 3.252 V, 1.45 % low) | TPS62823 datasheet, Vref 0.6 V |
| R_38FB1 / R_38FB2 | +3V8_LTE feedback | 100k / 35.7k (1.00 V ref -> 3.801 V) | LMR36520 datasheet |
| R_POCFB1 / R_POCFB2 | +12V_POC feedback | 110k / 10k (1.00 V ref -> 12.0 V) | LM5176 datasheet |
| R_CAL0 | DDR0_CAL0 | 240 R +/-1 % | SPRSP77F §5.3.4 |
| R_RCAL_CSI/USB0/USB1 | PHY calibration | 499 R +/-1 % | SPRSP77F §5.3.3 / §5.3.24 |
| R_RBIAS1/2 | DP83867 RBIAS | 4.87 k +/-1 % | DP83867 datasheet |
| R_SDCD | MMC1_SDCD series | 100 R | SPRADO2C §7.3.2.2.3 |
| R_BM3..10_PD | BOOTMODE pull-down | 47 k per line | SPRSP77F Table 5-71 |
| R_BM3..10_PU | BOOTMODE series | 470 R | SPRADO2C §6.1.5 |
| R_BMS3..10 | Forced-DFU series | 100 R | SPRAD85D / D16 |
| R_MDIO / R_MDC | MDIO pull-up | 2.2 k | SPRADO2C §7.3.1.1.9 |
| R_I2C*_SDA/SCL | I2C pull-ups | 4.7 k per bus | SPRADO2C §7.5.2.1 |
| C_CAP0..8 | CAP_VDDS decoupling | 1 uF X7R 10 V 0402 | SPRSP77F Table 5-48 note 1 |
| C_SUPCT | TPS3808 CT delay | 22 nF (~20 ms nominal) | TPS3808 datasheet |
| C_ISO1/2 | Y2 barrier capacitor | 1 nF 2 kV 1812 | IEC 62368 / PoE isolation |
| C_BS | Bob-Smith capacitor | 1 nF 2 kV 1206 | PoE reference design |
| R_BS1..4 | Bob-Smith termination | 75 R 0603 | PoE reference design |
| L_5V | 5 V buck inductor | 2.2 uH XGL6060 | LM61460 reference / Coilcraft |
| L_3V3 | 3.3 V inductor | 1.0 uH XGL5050 | TPS62823 reference |
| L_3V8 | LTE buck inductor | 10 uH XGL6060 | LMR36520 reference |
| IR Rsense | Hardware IR current cap | 0.68 R set for 350 mA/string; IEC 62471 calculation in docs/ir-safety.md | TPS92515 datasheet |
| Board stackup | 10 layers, 1.6 mm, 0.035 mm Cu, FR4 4.2 Dk | Prepreg/core per EE §11.1 scaled to 1.25 mm dielectric + 0.35 mm Cu | EE §11.1, JLCPCB impedance report is production gate |
| Trace widths | 0.127 mm default, 0.09 mm BGA min, 0.15 mm high-speed; via 0.20/0.40 mm | IPC-2152 / EE §11.3 | check_hs, project rules |
