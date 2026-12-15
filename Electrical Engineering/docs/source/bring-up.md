# Joshua rev-A Bring-Up

1. Visual inspect and check no shorts on VPOE, +12V_BUS, +5V_SYS, +3V3_SYS, VDD_CORE, +1V8_ANA, +1V8_IO, +3V3_SOC, VPP.
2. Supply 12 V current-limited on J_PIO VIN pins 1/2 and GND 3/4, or PoE Class 6 PSE on J_ETH. Verify +12V_BUS 12.0 V +/-3 %, ripple <100 mV pp.
3. Confirm PMIC sequence and MCU_PORz release >=9.5 ms after last rail valid (TPS3808 CT).
4. Connect service USB-C J_SVC: verify FT4232H ch A (/dev/ttyS2 MAIN_UART0 console) and ch B MCU_UART0; cTI-20 J_JTAG at 3.3 V also available.
5. Boot from OSPI: tiboot3/tispl/U-Boot <5 s; eMMC HS200 Linux <30 s. Test DIP modes (OSPI/eMMC/SD/USB-DFU/UART) and forced-DFU from FT ch D.
6. Run T5 DDR stress, T7 interfaces (eth0/eth1, Wi-Fi/BLE, USB, SD, HDMI, CSI, audio, CAN FD, RS-485, DI/DO, RTC, TPM), T8 IR current cap and 40% level, T10 power levels, T13 tamper EVI timestamp, T14 back-power.
7. Record first-article results and any deviation in docs/issues.md.
