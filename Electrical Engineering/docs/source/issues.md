# Joshua rev-A Issues and Review Log

Third-party review 2026-12-08 findings resolved in the build packs: rail matrix, reset, boot straps, PoE budget, isolation, audio, IR thermal path, enclosure geometry/rating (see EE §1.5 and §6.2). Resolved items ISS-001..ISS-073 are carried into the spec tables.

## Open / tracked items
- ⚠ Vendor drawings and exact ordering codes for items marked ⚠ in spec/electrical.md §5 and docs/datasheets.md (LPDDR4, PMIC NVM, eMMC, OSPI, connectors, CC3301MOD, EG915U, IT66121, DS90UB954, PI3WVR648, magnetics). Confirm at first article / two authorised distributors.
- G-01: Synthetic generated build connects power, clocks, control and representative buses; full 32-bit LPDDR4/DPI/CSI/CSI-2 bus fanout is specified in `docs/am62a-pinmux.syscfg` and `docs/length-report.csv` and must be completed/verified against TI SysConfig and layout review before fabrication.
- G-02: Unconnected routed islands from the automated router are reported as DRC warnings and must be resolved in layout review; copper planes/zones are filled and all power/signal nets are represented in the schematic netlist.
- G-03: Ring board project is present in `ring/Joshua-IR.kicad_pro` (annular 62/24 mm IMS outline, 6 IR LED positions, ALS, TMP1075, mics, connectors per YAML); full ring BOM/ERC/DRC release is still pending human review before fabrication.
- G-04: Full EE/ME DFM/DFA review and prototype test required before tooling.
