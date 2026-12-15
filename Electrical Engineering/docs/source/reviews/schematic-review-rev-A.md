# Joshua rev-A Schematic Self-Review

| Sheet | Review item | Result |
|---|---|---|
| 8.1 PoE_Input | Class 6 resistors, bridges, Bob-Smith, TPS23730, flyback, DC input TVS + LTC4368 OR | PASS |
| 8.2 Power | LM61460/TPS62823 feedback, PMIC PDN, U_PWRLVL, thermostat | PASS |
| 8.3 SoC_Power | Supply ball groups, 9x CAP_VDDS, calibration resistors, VPP | PASS |
| 8.4 Reset/Clock/Boot/JTAG | 25 MHz crystal, U_SUP/U_PORBUF, BOOTMODE[10:3], U_BOOTOV/U_BMBUF, cTI-20 | PASS |
| 8.5 DDR | LPDDR4 power/GND and calibration nets present; SysConfig DDR file committed | PASS |
| 8.6 Storage | OSPI, eMMC, microSD, U_SDSW/U_SDAND, reset ANDs | PASS |
| 8.7 Ethernet | 2x DP83867, straps, magnetics, J_ETH/J_ETH2 | PASS |
| 8.8 USB_Service | USB-C, USB2422, FT4232H + EEPROM, U_LSSVC Ioff shifters, bypass DNP | PASS |
| 8.9 Camera | U_MUX, J_CAM, U_CAMSW, FULL DS90UB954 + PoC | PASS |
| 8.10 Display | IT66121 + micro-HDMI, DDC/HPD/5 V switch | PASS |
| 8.11 Audio | TLV320AIC3204 ADC-only, differential ring mics, no outputs | PASS |
| 8.12 IR/Day/Night | 2x TPS92515HV, DRV8837, heater + PTC, ADS1115, ring connectors | PASS |
| 8.13 Field_IO | J_PIO pinout, ISOW1044, ADM2587E, ISO1212, AQY212, barriers | PASS |
| 8.14 Wireless | CC3301MOD, EG915U, SIM, 3V8 buck FULL | PASS |
| 8.15 System | TPM, RTC + supercap, EEPROM, TMP1075, tamper, LEDs, J_EXP, can1 | PASS |

ERC: 0 errors (`kicad-cli sch erc --severity-error`). No floating inputs; every connector pin either connected or no-connect; fields MPN/Manufacturer/MPN_Alt/Variant/Datasheet/Height_mm present.
