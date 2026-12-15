# Joshua rev-A Enclosure Release Report

## 1. Summary
Aluminium box-camera housing: UpperShell (A380 die-cast / 6061 CNC prototype, finned heatsink), LowerShell (A380), RearPlate (6061 CNC), FrontCap (PC UV-stabilised, 3 mm window), LightSeal (EPDM), LensBracket (6061 black anodise), ServiceCover (6016), Sunshield (5052 1.5 mm). Overall 78.0 x 143.6 x 83.0 mm incl. 8 mm fins; mass estimate ~620 g aluminium (from model volumes) plus PCB.

## 2. Gate Table
See docs/enclosure/gates.md (Phases 1-8 PASS).

## 3. Fit Check
Run against the real `build/3d/Joshua.step` exported from the routed MAIN board; hashes and all 11 checks are in `build/enclosure/fit-check.txt` (11/11 PASS). The enclosure model imports the real PCB STEP and places it at Z=44.0 mm; the fit check refuses to run without the STEP.

## 4. Deviations / YAML Requests
See docs/enclosure/deviations.md (DEV-01..DEV-06, ⚠ vendor items) and docs/enclosure/yaml-change-request.md (none).

## 5. Thermal Estimate
Rating: -30...+50 C incl. sun; IR full to +40 C, 50% at +50 C; heater needs DC or Class 6 PSE. G=0.9 W/K; 21.4 W day sun -> housing 73.8 C at +50 C, SoC ~81 C <95 C; 29.6 W cold case window defog. Prototype chamber/solar test must confirm.

## 6. Package
`make release` produces `build/release/Joshua-rev-A-enclosure.zip` containing README-build-house.md, step/, stl/, drawings/, bom/, labels/, source/ with printed SHA-256 digest.
