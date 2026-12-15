# Joshua rev-A Test Specification

| # | Test | Limit / criterion |
|---|---|---|
| T1 | Rail shorts | Above rail-specific minimum on VPOE, +12V_BUS, +5V_SYS, +3V3_SYS, VDD_CORE, +1V8, +3V3_SOC, VPP |
| T2 | PoE Class 4 and Class 6 PSE emulator | Class 6 requested; +12V_BUS 12.0 +/-3 %, ripple <100 mV pp |
| T3 | DC input 10.8/28 V, 32 V OV, reverse -28 V 60 s | Operates at 10.8/28 V; OV cut <=30.5 V and +12V overshoot <36 V; reverse <1 mA no damage |
| T4 | PMIC rails + reset sequence | Each rail within datasheet tolerance; MCU_PORz >=9.5 ms after last rail, edge <100 ns |
| T4b | SD power cycle | SD_PWR_EN toggles SD_VDD 0<->3.3 V; UHS-I SDR104 after 1.8 V switch |
| T5 | DDR stress 10 min | 0 errors; sample -30/+70 C |
| T6 | Boot | OSPI->U-Boot <5 s; Linux on eMMC HS200 <30 s; all boot words reachable |
| T7 | Interfaces | eth0/eth1 1 Gbps BER 0 over 60 min at -30/+70 C; PTP; Wi-Fi/BLE; USB0 gadget, USB1 LTE FULL; SD; HDMI EDID/pattern; CSI pattern; mic capture both channels with IR on (no IR-correlated >-60 dBFS); CAN0 FD/can1 loopback; RS-485 loopback; DI threshold 11 V/5 V; DO on/off; RTC drift/backup; TPM self-test; buttons/LEDs |
| T8 | IR | String current = hardware cap +/-5 % full; 40 % level with Q_IRLVL; ICR both ways; ALS |
| T8b | Service USB | ROM USB-DFU enumerates through hub on 5 first articles; otherwise fit R_BYP1/2 and log; forced-DFU from FT ch D works |
| T9 | Hi-pot sample | 1500 V rms 60 s PoE primary<->secondary+FE; 500 V DC 60 s GND_ISO/GND, DI_COM/GND, DI_COM/GND_ISO, DO contacts/GND |
| T10 | Power levels | Class 4 PSE: heater stays off with HEAT_EN forced; IR L2 level; PD input <=25.5 W; Class 6/DC full; STD day idle <=9.5 W |
| T11 | VPP | 1.8 V +/-5 % at 400 mA dummy; disabled <0.1 V |
| T12 | Power fail | VMON_VSYS trip within +/-3 % of documented threshold |
| T13 | Tamper | Unpowered shell separation: RV-3028 EVI timestamp at next boot; powered: TAMPER# interrupt |
| T14 | Back-power | J_SVC unplugged: +3V3_SVC <0.3 V; no leakage at 3 points |
