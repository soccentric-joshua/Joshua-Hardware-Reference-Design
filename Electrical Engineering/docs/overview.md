# Joshua rev-A

Product: Joshua  
Revision: A

## Board

- Size: 70.0 x 100.0 mm, 10 layers, 1.6 mm
- Corner radius: 2.0 mm
- Max component height: 20.0 mm top, 8.0 mm bottom
- Mounting holes: 4
- Edge connectors: 10
- LEDs: 3

## Design

- Parts: 366 (ALL, FULL variants)
- Nets: 406

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | PoE_Input | PoE PD, bridges, flyback and DC input protection (36 parts) |
| 8.2 | Power | +12V_BUS to +5V_SYS / +3V3_SYS, PMIC PDN and power levels (51 parts) |
| 8.3 | SoC_Power | AM62A7 supply ball groups, CAP_VDDS and VPP (20 parts) |
| 8.4 | SoC_Clocks_Reset_Boot_JTAG | 25 MHz crystal, reset, boot straps and JTAG (41 parts) |
| 8.5 | DDR | LPDDR4 4 GB x32 and ZQ calibration (3 parts) |
| 8.6 | Storage | OSPI NOR, eMMC 32 GB and microSD (16 parts) |
| 8.7 | Ethernet | 2x DP83867 PHY, magnetics and J_ETH / J_ETH2 (15 parts) |
| 8.8 | USB_Service | USB-C, USB2422 hub, FT4232H and Ioff level shifters (32 parts) |
| 8.9 | Camera | CSI-2 mux, J_CAM, DS90UB954 and PoC (FULL) (20 parts) |
| 8.10 | Display | IT66121 DPI to micro-HDMI (7 parts) |
| 8.11 | Audio | TLV320AIC3204 ADC only, differential ring microphones (4 parts) |
| 8.12 | IR_Day_Night | IR drivers, IR-cut H-bridge, heater, ADS1115 (23 parts) |
| 8.13 | Field_IO | M12 field I/O: isolated CAN, RS-485, DI and DO (17 parts) |
| 8.14 | Wireless | CC3301MOD Wi-Fi/BLE and EG915U LTE (FULL) (11 parts) |
| 8.15 | System | TPM, RTC, EEPROM, temperature, tamper, LEDs and J_EXP (70 parts) |
