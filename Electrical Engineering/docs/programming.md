# Joshua rev-A Programming

- Primary boot: OSPI NOR (tiboot3/tispl/U-Boot); rootfs on 32 GB eMMC (MMC0 8-bit HS200).
- Recovery/programming: USB-DFU via service USB-C J_SVC through USB2422 hub to AM62A USB0, or the FT4232H forced-DFU word (SW_BOOT overridden). SD and UART boot are fallbacks.
- Production script: `tools/prod/flash.sh` (snagboot / dfu-util) flashes OSPI + eMMC. Images are released separately with SHA-256 sums in `programming/`.
- Board ID: 24AA025E48 EUI-48 EEPROM (I2C 0x50) programmed at test with product, rev-A, serial and MACs.
- No eFuse programming at the CM; secure provisioning is a separate step with U_VPP (1.8 V, EN GPIO, off/discharged in normal operation).
- JTAG: cTI-20 J_JTAG fitted on both variants, TC2050 pads, FT4232H ch C MPSSE (OpenOCD).
