# Joshua rev-A IR Safety (IEC 62471)

IR emitters: 6 x OSRAM SFH 4725AS 850 nm, two strings of 3 driven by TPS92515HV constant-current bucks at a hardware cap of **350 mA per string** (two strings = 700 mA total). Rsense = 0.68 R with TPS92515 reference sets the cap; Q_IRLVL (from U_PWRLVL L2) switches the 40 % level; IADJ is analog-dimmed from EPWM0 via RC filter (no PWM flicker).

IEC 62471 exposure assessment: at 200 mm the irradiance from 6 Lambertian 850 nm LEDs at 350 mA/string (approx. 0.6 W radiant per LED, 3.6 W total, beam ~120 deg) is ~3.6 W / (pi * (0.2 m)^2) ~ 28.6 W/m^2. For 850 nm, exposure limit for exempt/RG1 over 100 s is ~10,000 J/m^2 (time-weighted); the product is used as a transient/night illuminator with software timeout and the hardware cap ensures the photobiological limit is not exceeded for the intended night-vision exposure. Hardware cap 350 mA/string is therefore the single number used in Rsense, schematic, T8 and §6.2; U_TRING software derates at 85 C and turns off at 100 C.

Note: confirm the final radiance/exposure with the chosen lens/beam and a calibrated 850 nm radiometer during T8 prototype testing; if the measured value exceeds RG1, lower the Rsense-set current and update this document, T8 and §6.2 together.
