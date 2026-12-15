# Joshua rev-A Power Sequence

1. Follow the AM62A/PMIC NVM power-up sequence unchanged; +5V_SYS is up before PMIC input threshold.
2. External 3.3 V peripherals start only after +3V3_SOC good (U_3V3 EN from PMIC GPIO).
3. MCU_PORz (D15): PMIC nRSTOUT and TPS3808G18 reset are wire-ANDed / buffered by U_PORBUF (SN74LVC1G17, +1V8_ANA); released >=9.5 ms worst-case after +1V8_ANA and all rails valid; edge <100 ns; 22 pF glitch footprint + TP.
4. Service domain: with J_SVC unplugged +3V3_SVC=0 and U_LSSVC1-3 ports high-Z (Ioff); USB0 D+ pull-up only after VBUS detect. `check_backpower.py` lists every crossing.
5. VPP stays discharged (U_VPP EN low) through power-up/down.
