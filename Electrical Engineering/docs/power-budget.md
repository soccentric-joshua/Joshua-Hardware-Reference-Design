# Joshua rev-A Power Budget and Hardware Power Levels

| Load (secondary) | Typ W | Max W |
|---|---|---|
| AM62A7 (C7x+ISP+codec active) | 2.5 | 5.0 |
| LPDDR4 | 0.4 | 0.8 |
| PMIC/PDN losses | 0.6 | 1.2 |
| 5V/3V3/3V8/PoC converter losses | 0.5 | 1.2 |
| 2x PHY | 1.0 | 1.2 |
| Wi-Fi/BLE | 0.4 | 1.5 |
| LTE (FULL) | 0.5 | 1.5 (2.5 peak <1 s) |
| eMMC + SD + OSPI | 0.3 | 1.0 |
| Codec (mics only) | 0.05 | 0.1 |
| Image: STD sensor / FULL PoC heads | 0.3 / 2.0 | 0.5 / 3.0 |
| IR (driver input at 350 mA cap) | 0 | 6.8 |
| Heater (5 V film) | 0 | 5.0 |
| Field I/O + isolators | 0.5 | 1.0 |
| HDMI (IT66121 + 5 V sink) | 0.2 | 0.55 |
| **Secondary total** | **~7.5 STD day** | **25.85 STD / 29.85 FULL** |
| PD input = secondary/0.88 + bridges 0.9 W | ~9.4 | **30.3 STD / 34.8 FULL (36.0 LTE peak)** |

## Hardware power levels (U_PWRLVL D17)
| Level | Condition | Heater | IR | Worst-case PD input |
|---|---|---|---|---|
| L1 | DC_PRESENT or PSE granted Class 5/6 | allowed (also housing < +20 C) | 100 % | 36.0 W (<=51 W) |
| L2 | PSE granted Class 4 | off (hardware) | STD 100 %; FULL 40 % | STD 24.6 W, FULL 24.5 W (LTE peak 25.6 W <= 802.3 Class 4 Ppeak 28.3 W) |
| L3 | Class <=3 | off | off | not supported: PoC/LTE held off, LED_PWR blinking |

Software power manager additionally applies D23 ambient derating and never raises a level above hardware.
