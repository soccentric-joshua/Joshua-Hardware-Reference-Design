# Joshua rev-A Thermal Design

## Rating (identical to spec, EE D23, YAML, label)
**-30...+50 C ambient incl. 1120 W/m2 sun; IR at full current to +40 C, derated to 50% at +50 C; window heater needs DC input or a Class 6 PSE.**

## Sources (W max)
SoC 5.0 (HS_SOC), PMIC 1.2, DDR 0.8, U_5V 1.2, T_PD/flyback up to 4.1 on PoE, PHYs 1.2, Wi-Fi 1.5, LTE 1.5 FULL, storage 1.0, field I/O 1.0, HDMI 0.3, IR ring 4.8 (HS_IR into bulkhead), heater 5.0 (HS_HEAT window). Internal dissipation max **29.6 W** (night, heater on, cold case); PoC head power 3.0 W leaves through cables.

## Paths
SoC -> 1.0 mm gap pad (30% compression) -> 21.1 mm pedestal (18x18 mm) -> top wall -> 7 fins -> air/sunshield gap. IR LEDs -> IMS ring -> 0.5 mm gap pad -> 3 mm aluminium bulkhead -> both shells.

## Conductance and cases
Area ~0.083 m2 incl. fins, h_conv+h_rad ~11 W/m2K -> **G = 0.9 W/K** (YAML minimum; prototype test confirms).

| Case | Dissipation | Delta T | Housing at +50 C | SoC Tj estimate |
|---|---|---|---|---|
| Day, sun 1120 W/m2 (3.2 W absorbed), FULL max, IR/heater off | 18.2 + 3.2 = 21.4 W | 23.8 K | 73.8 C | ~81 C (<95 C throttle), board parts ~82 C (eMMC Tc<=105 C) |
| Night, IR 100%, heater off | 24.6 W | 27.3 K | full IR up to +40 C ambient (housing 67 C) | - |
| Night +50 C, IR 50% | 22.2 W | 24.7 K | 74.7 C | - |
| Cold -30 C, heater + IR on | 29.6 W | 32.9 K | ~+3 C (window defog) | - |

## Prototype test
Chamber -30 C (heater on, window clear in 15 min) and +50 C with solar lamp 1120 W/m2, AI pipeline running, day (IR off) and night (IR on, derating active); log SoC, ring U_TRING, housing NTC, window temperature.
