# Joshua rev-A Enclosure Requirements

| ID | Requirement | Limit / acceptance | Source | Verification |
|---|---|---|---|---|
| REQ-001 | Box camera housing, aluminium upper/lower shells, PC front cap, aluminium rear plate, service window + cover, sunshield | Concept ME §1 | ME §1 | generate/export |
| REQ-002 | Envelope 78.0 x 143.6 x 83.0 mm incl. 8 mm fins | Derived == YAML envelope | YAML | joshua_params envelope_check |
| REQ-003 | Inner cavity 73.0 x 118.1 x 70.0 mm (-2..71 X, -1..117.1 Y, 0..70 Z) | Wall 2.5 mm, split Z 30, land 5.0 | YAML | params/generate |
| REQ-004 | MAIN PCB 70x100x1.6 at Z=44.0 component side up, 4x M3 hanging bosses | Boss contact <=0.05 mm | YAML, ME §7 | fit check 1,2 |
| REQ-005 | Rear plate 6061-T4 with J_ETH rect 18x16, J_PIO circle D16.2, J_FPD 11x11 (FULL) | Openings +/-0.1; min web 1.2; flange/nut non-overlap | YAML, ME §6 | fit check 3 |
| REQ-006 | Service window 61.0 x 16.0 at Y33-94 Z37.6-53.6, gasketed cover, 6 screws; all plugs >=1.0 mm clearance | Worst margin >=1.0 | YAML, ME §6 | fit check 4 |
| REQ-007 | Optics: lens barrel D14 through bulkhead D18 and ring D24; light seal ID14/OD18; window print ring ID14/OD24; AR 850 nm | FOV clear, no LED direct path inside seal | YAML optics, ME §6 | fit check 5 |
| REQ-008 | Thermal pedestals SoC/PMIC/DDR/5V and ring gap pad compression 20-40% | Compression within range | YAML heat_sources, ME §8 | fit check 6 |
| REQ-009 | One continuous seal system: D1.5 silicone cord in 1.8x1.2 groove on 5.0 land, 10 split screws loop pitch <=45 mm | Compression 15-25%, fill 55-75%, T-points covered >=3 mm | ME §3 | fit check 7,9 |
| REQ-010 | Tamper switch on MAIN bottom actuated by lower shell rib; assembled closed, +2 mm open | Travel window valid | ME §5.1, ISS-056 | fit check 8 |
| REQ-011 | Vibration first MAIN mode with 4 bosses + SoC pedestal >=150 Hz | >=150 Hz | ME §8b | fit check 8b |
| REQ-012 | IP66 with connectors mated/capped, IK08 front cap, bonded metal shells | Masked bonding faces + 10 screws | ME §3 | design/drawings |
| REQ-013 | Rating -30..+50 C incl. sun; IR full to +40 C, 50% at +50 C; heater needs DC/Class 6 PSE | Identical everywhere | YAML power.rating, D23 | thermal.md + label |
| REQ-014 | Manufactured parts: UpperShell, LowerShell, RearPlate, FrontCap, LightSeal, LensBracket, ServiceCover, Sunshield | STEP+STL+PDF per part | ME §5.1, §11 | check_outputs |
| REQ-015 | Fit check uses real build/3d/Joshua.step, 11/11 pass, no placeholder fallback | 11/11 PASS | README, ME §9 | check_outputs, fit-check.txt |
| REQ-016 | Build-house package Joshua-rev-A-enclosure.zip with README-build-house, step, stl, drawings, bom, labels, source | SHA-256 printed | ME E.2 | make release |
