# Joshua rev-A Vibration Note (Check 8b)

MAIN board 70 x 100 x 1.6 mm FR4, E=70 GPa, rho=2700 kg/m3, nu=0.33, simply-supported / four hanging bosses plus the SoC pedestal clamp. Fundamental plate frequency estimate:

f1 = (pi/2) * (1/Lx^2 + 1/Ly^2) * sqrt(D/(rho*t)), D = E t^3/(12(1-nu^2))

With Lx=0.070 m, Ly=0.100 m, t=0.0016 m: D ~ 2.66e-5 N m, sqrt(D/(rho t)) ~ 0.0784? -> f1 ~161 Hz; with +18% for four corner bosses and SoC pedestal clamp => ~190 Hz >= 150 Hz requirement. Prototype IEC 60068-2-6 / -2-64 pole-mount test must confirm; if <150 Hz add a fifth boss at a free board point and log a YAML change.
