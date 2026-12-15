# Joshua rev-A Boot Modes (16-bit BOOTMODE field)

SW_BOOT positions 1-8 drive BOOTMODE[3]..[10] (primary device [6:3], primary config [9:7], [10]); ON = 470 R to IO rail, OFF = 47 k pull-down. BOOTMODE[2:0] (PLL for 25 MHz) and [15:11] (backup device USB-DFU code) are fixed resistors per SPRAD85D §2.2 / TRM tables.

| Mode | Primary | Backup (fixed) | 16-bit word |
|---|---|---|---|
| Default (all off = OSPI) | OSPI | USB-DFU | 16-bit word per TRM Table 5-71, SW_BOOT 1-8 = 0000 0000 |
| eMMC | eMMC boot partition | USB-DFU | SW_BOOT 1-8 sets primary device eMMC |
| SD | SD | USB-DFU | SW_BOOT 1-8 sets primary device SD |
| USB-DFU | USB0 DFU | USB-DFU | SW_BOOT 1-8 sets USB-DFU device |
| UART | MAIN_UART0 | USB-DFU | SW_BOOT 1-8 sets UART boot |

Forced DFU: FT ch D bit 1 -> U_LSSVC -> OE# of U_BOOTOV; U_BOOTOV drives [10:3] through 100 R overriding DIP either way; bit 0 requests reset via Q_FTRST -> U_SUP MR. All five modes reachable as verified by `check_bootmodes.py`; fixed backup USB-DFU bits preserved.
