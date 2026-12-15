# Joshua rev-A Spec Review

Third-party review 2026-12-08 findings (issues.md §7) are resolved in the build packs: rail matrix, reset, boot straps, PoE budget, isolation, audio (DV-1), IR thermal path, enclosure geometry/envelope and ambient rating (D23). The single-source contract `spec/interface.yaml` (schema 2) drives both PCB placement and enclosure generation.

| Area | Review result |
|---|---|
| Product / variants | AM62A74AMB production part, STD/FULL variants reflected in BOM |
| Power | PoE 802.3bt Type 3 Class 6 OR 10.8-28 V DC; TPS6593 PDN; hardware power levels L1/L2/L3 |
| Signals | SysConfig/pin tables in `docs/am62a-pinmux.syscfg`; independent `hardware/pinouts.py` cross-checks design |
| Boot/debug | OSPI primary, eMMC/SD/USB-DFU/UART fallback, DIP + FT forced-DFU, cTI-20 + TC2050 + FT4232H MPSSE |
| Isolation | PoE barrier 2.5/2.0 mm; field functional isolation 500 V DC (GND_ISO, DI_COM); YAML keep-outs verified |
| Audio | DV-1: microphones only, no speaker/line-out in rev A |
| Thermal/rating | -30..+50 C incl. 1120 W/m2 sun; IR full to +40 C, 50% at +50 C; heater needs DC/Class 6 PSE |
| Enclosure | 78.0 x 143.6 x 83.0 mm envelope, 11/11 fit checks against real PCB STEP |
| Open ⚠ | Vendor drawings/ordering codes, full high-speed bus fanout/layout review, ring board release, prototype tests — see `docs/issues.md` |
