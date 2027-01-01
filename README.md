# Joshua-Hardware-Reference-Design

TI AM62A7 edge-AI camera: main board and sealed enclosure, revision A.

This repository holds the KiCad electrical design, the FreeCAD enclosure and the files made from them: fabrication outputs, bills of materials, drawings and check reports. It is for hardware engineers who want to review, change or build the design. It contains no software.

![Joshua board](Electrical%20Design/images/Joshua-pcb.png)

## Features

- TI AM62A7 with 4 GB LPDDR4, OSPI NOR, 32 GB eMMC and microSD
- PoE or 10.8-28 V DC input
- 2x Ethernet (DP83867), USB-C, micro-HDMI, CSI-2 camera input with multiplexer
- IR illuminator drivers, IR-cut filter and heater outputs, audio input
- Isolated CAN, RS-485, digital input and output on M12
- Wi-Fi/Bluetooth (CC3301), TPM, real-time clock
- Two build variants: `STD`, and `FULL`, which adds FPD-Link III camera input (DS90UB954), LTE (EG915U) with SIM

## Status

Revision A is a reference design. No built board, bring-up, first-article inspection or certification is recorded in this repository.

Known gaps:

- **The layout is not finished.** The last DRC report lists 144 unconnected items. Do not order boards from the files in `fab/` as they stand.
- **The IR ring board is not in this repository.** The enclosure refers to a separate Joshua-IR board, but its design files and STEP model are missing.
- **Open values.** 44 values in `interface.yaml` carry a warning sign because they still need to be confirmed.
- **Reports list errors only.** ERC and DRC warnings are not included.

## Design data

| Item | Value |
|---|---|
| Board | 10-layer, 70 x 100 mm, 1.6 mm thick |
| Schematic | 15 sheets, 366 parts, 406 nets |
| BOM `STD`, lines / placed parts | 124 / 350 |
| BOM `FULL`, lines / placed parts | 134 / 364 |
| ERC | 0 violations |
| DRC | 0 violations, 144 unconnected items |
| Enclosure | 78.0 x 143.6 x 83.0 mm with fins |
| Fit check | 11 of 11 checks pass |
| Design ambient range | -30 to +50 C (not tested) |

The ERC and DRC reports were made with KiCad 10.0.8 on 2026-12-16.

## Requirements

- KiCad 10 for the schematic and board; older versions cannot open these files
- FreeCAD for the enclosure. The models were saved with a 26.3 development build, so an older release may not open them correctly
- Any STEP, STL or PDF viewer if you only want to look

## Quick start

```bash
git clone https://github.com/soccentric-joshua/Joshua-Hardware-Reference-Design.git
cd Joshua-Hardware-Reference-Design
```

Then open these files:

| To see | Open |
|---|---|
| Schematic and board | [`kicad/Joshua.kicad_pro`](Electrical%20Design/kicad/Joshua.kicad_pro) in KiCad |
| Schematic without KiCad | [`docs/schematic.pdf`](Electrical%20Design/docs/schematic.pdf) |
| Enclosure | [`Joshua-Enclosure.FCStd`](Mechanical%20Design/Joshua-Enclosure.FCStd) in FreeCAD |
| Board and enclosure together | [`Joshua-assembly.step`](Mechanical%20Design/Joshua-assembly.step) |

## Outputs

Paths are inside `Electrical Design/`:

| Output | Path |
|---|---|
| Gerber and drill files | `fab/gerbers/`, `fab/drill/` |
| Other fabrication formats | `fab/Joshua.ipc2581.xml`, `fab/Joshua-odb.zip` |
| Electrical test netlist | `fab/Joshua.ipc356` |
| Pick-and-place, test points | `assembly/pos.csv`, `assembly/testpoints.csv` |
| Bills of materials | `bom/Joshua-rev-A-bom-STD.csv`, `bom/Joshua-rev-A-bom-FULL.csv` (also `.xlsx`) |
| Approved vendors | `bom/avl.csv` |
| Fabrication and assembly drawings | `docs/fab-drawing.pdf`, `docs/assembly-top.pdf`, `docs/assembly-bottom.pdf` |
| 3D model and outline | `3d/Joshua.step`, `3d/Joshua-outline.dxf` |
| Check reports | `reports/erc.rpt`, `reports/drc.rpt` (also `.json`) |
| Design source data | `docs/source/am62a-pinmux.syscfg`, `docs/source/length-report.csv` |

In `Mechanical Design/`, each enclosure part has a STEP and an STL file. The parts list is `Joshua-mech-bom.csv`, the drawings are in `drawings/` and the label artwork is in `labels/`.

## Changing the design

The board and the enclosure share one contract, `interface.yaml`, with the outline, holes, connectors and heights. A copy sits in each design folder, and the two must stay identical.

1. Change the schematic or board in KiCad, and run ERC and DRC again.
2. Update both `interface.yaml` copies if anything mechanical moved.
3. Export the board STEP and copy it to `Mechanical Design/reference/`.
4. Update the enclosure and check the fit again.
5. Export the fabrication files, BOMs and drawings again.

The scripts that generated the outputs and ran the fit check are not in this repository.

## Checks

There are no automated tests. The recorded checks are:

- [ERC report](Electrical%20Design/reports/erc.rpt) and [DRC report](Electrical%20Design/reports/drc.rpt)
- [Electrical verification](Electrical%20Design/docs/verification.md): summary of the ERC, DRC and fit-check results
- [Fit check](Mechanical%20Design/fit-check.txt): board against enclosure

## Repository layout

| Path | Contents |
|---|---|
| `Electrical Design/kicad/` | KiCad project, symbol library, pinout and placement data |
| `Electrical Design/fab/`, `assembly/`, `bom/`, `3d/` | Manufacturing outputs |
| `Electrical Design/docs/`, `reports/` | Schematic PDF, drawings, verification notes, ERC and DRC reports |
| `Mechanical Design/` | FreeCAD model, part files, drawings, labels and fit check |
| `docs/` | Overview, getting started, system diagram |

## How it fits

![How Joshua-Hardware-Reference-Design fits in](docs/diagrams/system.drawio.svg)

It is the physical board and enclosure design. No file-level connection to another Joshua repository was confirmed, so it is unconnected in the diagram.

## Documentation

- [Electrical design](Electrical%20Design/README.md) and [electrical overview](Electrical%20Design/docs/overview.md)
- [Mechanical design](Mechanical%20Design/README.md)
- [BOM summary](Electrical%20Design/docs/bom-summary.md)
- [Overview](docs/overview.md), [getting started](docs/getting-started.md) and [changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md).

## License

Dual licensed: CERN-OHL-P-2.0 ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
