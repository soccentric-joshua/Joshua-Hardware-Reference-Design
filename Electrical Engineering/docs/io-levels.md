# Joshua rev-A IO Voltage Table

| Device | Device IO | SoC group / voltage | Shifter / refdes |
|---|---|---|---|
| eMMC U_EMMC | VCCQ 1.8 V | MMC0 1.8 V | direct |
| OSPI U_OSPI | 1.8 V | OSPI0 1.8 V | direct |
| microSD J_SD | 3.3/1.8 V switched | MMC1 VDDSHV5 VSEL_SD | direct |
| CC3301MOD U_WIFI | VIO 1.8 V | MMC2 1.8 V | direct (SDIO/UART) |
| DP83867 U_PHY1/2 | 3.3 V RGMII/IO | VDDSHV 3.3 V | direct |
| IT66121 U_HDMI | DPI 3.3 V, 1.8 V core | VDDSHV3 3.3 V | direct + 1.8 V rail |
| FT4232H U_FT | 3.3 V (+3V3_SVC) | service UART/JTAG 3.3 V | U_LSSVC1-3 Ioff shifters |
| USB2422 U_HUB | 3.3 V service | USB0 3.3 V PHY | USB2 direct/isolated by Ioff |
| TLV320AIC3204 | 3.3 V/1.8 V | McASP/I2C 3.3 V | direct |
| ISO1212 / ISOW1044 / ADM2587E | 3.3 V field side | UART/CAN/GPIO 3.3 V | isolator barrier |
| TPS92515 / DRV8837 | 3.3 V logic | EPWM/GPIO 3.3 V | direct |
| J_CAM sensor | 3.3 V + I2C | MAIN_I2C2 3.3 V | direct, U_CAMSW 3.3 V |
| Any 1.8 V SoC group feeding a 3.3 V device | - | - | TXU0304 row where required (spec §7.5) |
