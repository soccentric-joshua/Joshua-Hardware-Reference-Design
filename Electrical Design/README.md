# Joshua — Electrical Design

Joshua rev-A: TI AM62A7 edge-AI box camera MAIN board and enclosure. This folder holds the electrical design: the KiCad project for the 10-layer 70 × 100 mm 1.6 mm thick PCB, with the fabrication, assembly, BOM, 3D and ERC/DRC outputs generated from it. The enclosure is in [Mechanical Design](../Mechanical%20Design/). [Back to overview](../README.md).

![Joshua PCB, 3D view](images/Joshua-pcb.png)

## Board

- Size: 70 × 100 mm, 10 layers, 1.6 mm thick
- Corner radius: 2.0 mm
- Max component height: 20.0 mm top, 8.0 mm bottom
- Mounting holes: 4

The design has 366 parts and 406 nets across 15 schematic sheets.

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | PoE_Input | PoE PD, bridges, flyback and DC input protection (36 parts) |
| 8.2 | Power | +12V_BUS to +5V_SYS / +3V3_SYS, PMIC PDN and power levels (51 parts) |
| 8.3 | SoC_Power | AM62A7 supply ball groups, CAP_VDDS and VPP (20 parts) |
| 8.4 | SoC_Clocks_Reset_Boot_JTAG | 25 MHz crystal, reset, boot straps and JTAG (41 parts) |
| 8.5 | DDR | LPDDR4 4 GB x32 and ZQ calibration (3 parts) |
| 8.6 | Storage | OSPI NOR, eMMC 32 GB and microSD (16 parts) |
| 8.7 | Ethernet | 2x DP83867 PHY, magnetics and J_ETH / J_ETH2 (15 parts) |
| 8.8 | USB_Service | USB-C, USB2422 hub, FT4232H and Ioff level shifters (32 parts) |
| 8.9 | Camera | CSI-2 mux, J_CAM, DS90UB954 and PoC (FULL) (20 parts) |
| 8.10 | Display | IT66121 DPI to micro-HDMI (7 parts) |
| 8.11 | Audio | TLV320AIC3204 ADC only, differential ring microphones (4 parts) |
| 8.12 | IR_Day_Night | IR drivers, IR-cut H-bridge, heater, ADS1115 (23 parts) |
| 8.13 | Field_IO | M12 field I/O: isolated CAN, RS-485, DI and DO (17 parts) |
| 8.14 | Wireless | CC3301MOD Wi-Fi/BLE and EG915U LTE (FULL) (11 parts) |
| 8.15 | System | TPM, RTC, EEPROM, temperature, tamper, LEDs and J_EXP (70 parts) |

## Bill of materials

| Variant | Line items | Parts placed | Manufacturers |
|---|---|---|---|
| STD | 124 | 350 | 37 |
| FULL | 134 | 364 | 39 |

CSV and XLSX lists are in [`bom/`](bom/). The same data is in `docs/bom-summary.md`.

## Verification

| Check | Result |
|---|---|
| ERC | 0 violations |
| DRC | 0 violations, 144 unconnected items, 0 schematic parity errors |

Full reports are in [`reports/`](reports/). Results are published as reported.

## Folder guide

| Path | Contents |
|---|---|
| `kicad/` | KiCad project: hierarchical schematic, PCB, symbol and footprint libraries, design rules |
| `fab/` | Fabrication data: Gerbers and drill files, IPC-2581, IPC-D-356 netlist, ODB++ |
| `assembly/` | Pick-and-place and test-point lists |
| `bom/` | Bills of materials per variant (CSV, XLSX) and the approved vendor list |
| `3d/` | 3D model (STEP), board outline (DXF) and renders |
| `reports/` | ERC and DRC reports (JSON and text) |
| `docs/` | Schematic, fabrication and assembly PDFs, plus generated overview, BOM and verification summaries |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the mechanical folder) |

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open `kicad/Joshua.kicad_pro` in KiCad.
2. Change the board outline, connectors and parts for your product, then update the schematic and layout.
3. Re-run ERC and DRC and regenerate the Gerbers, drill files, BOM and pick-and-place.
4. If the outline, mounting holes or connector positions moved, update `interface.yaml` in both folders (Electrical Design and Mechanical Design), then re-run the enclosure fit check.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
