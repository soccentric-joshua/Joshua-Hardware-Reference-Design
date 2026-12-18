# Joshua — Mechanical Design

Joshua rev-A: TI AM62A7 edge-AI box camera MAIN board and enclosure. This folder holds the mechanical design: the FreeCAD enclosure model with STEP and STL exports, drawings, labels, a mechanical BOM and the board-to-enclosure fit check. The board is in [Electrical Design](../Electrical%20Design/). [Back to overview](../README.md).

![Joshua enclosure, 3D view](images/Joshua-enclosure.png)

## Enclosure

|  |  |
|---|---|
| Overall size | 78.0 x 143.6 x 83.0 mm (X x Y x Z incl. fins) |
| Parts | front-cap, lens-bracket, light-seal, lower-shell, rear-plate, service-cover, sunshield, upper-shell |
| Model | Joshua-Enclosure.FCStd |

## Mechanical bill of materials

| Part | Qty | Description |
|---|---|---|
| UpperShell | 1 | A380 die-cast / 6061 CNC proto |
| LowerShell | 1 | A380 die-cast / 6061 CNC proto |
| RearPlate | 1 | 6061-T6 CNC |
| FrontCap | 1 | PC UV-stabilised injection moulded |
| LightSeal | 1 | Black EPDM foam |
| LensBracket | 1 | 6061-T6 CNC black anodise |
| ServiceCover | 1 | 6061-T6 CNC |
| Sunshield | 1 | 5052-H32 1.5 mm |
| Sensor module 22-pin M12 with motorised ICR | 1 | Arducam IMX462/IMX219 M12 |
| M12 lens IR-corrected | 1 | M12 2.8/3.6 mm IR-corrected |
| 22-pin FFC 0.5 mm 60 mm | 1 | FH12-22S-0.5SH cable |
| Ring cables Pico-Lock 4-pin and GH 12-pin | 2 | Molex 5051510400 / JST SM12B-GHS-TB |
| Ring thermal gap pad 0.5 mm | 1 | Bergquist GP3000 0.5 mm |
| Ring screws M2x5 A2 | 3 | ISO 7045 M2x5 A2 |
| FPC antennas Wi-Fi + LTE | 4 | Molex 146187 / 105263 |
| Gore vent | 1 | Gore PolyVent |
| Gore acoustic vents | 2 | Gore GAW334 |
| ALS light tube | 1 | Bivar light pipe |
| Silicone cord D1.5 40 Shore A | 1 | 0.6 m silicone cord |
| RTV silicone | 1 | Dow DOWSIL 7091 |
| Front-cap O-ring / rear gasket / service gasket | 3 | Die-cut silicone/EPDM |
| Thermal gap pads 1.0/1.5 mm | 4 | Bergquist TGP 3000 |
| Window heater film 5 V 5 W | 1 | Polyimide heater annulus ID52 OD70 |
| Brass inserts 1/4-20 and M6 | 3 | PEM/Spirol brass insert |
| Dowel pins D3x8 | 2 | ISO 8734 3x8 |
| Screws M3x10 A4 Torx-Pin | 10 | ISO 14581 M3x10 A4 |
| Screws M2.5 A4 Torx-Pin | 6 | ISO 14581 M2.5x8 A4 |
| Screws M3x8 A4 | 12 | ISO 14581 M3x8 A4 |
| PLUG_FPD blind plug | 1 | IP68 blind plug |
| Dust caps RJ45 IP67 and M12 | 2 | Per connector maker |
| Tamper-evident seals | 4 | 3M 7871 |
| Rating label | 1 | 3M 7871 laser label |

The full list is in [`Joshua-mech-bom.csv`](Joshua-mech-bom.csv).

## Board-to-enclosure fit check

11 of 11 checks pass. Results are published as reported; details and measured values are in [`fit-check.txt`](fit-check.txt).

| # | Check | Result |
|---|---|---|
| 1 | assembly interference / PCB to wall >= 1.0 mm | PASS |
| 2 | MAIN on 4 bosses | PASS |
| 3 | rear openings/flange-nut webs >= 1.2 mm, envelope tops clear | PASS |
| 4 | service window passes every plug with >= 1.0 mm; LEDs inside | PASS |
| 5 | optics | PASS |
| 6 | pedestal and ring gap pad compression 20-40 % | PASS |
| 7 | split gasket compression 15-25 %, fill 55-75 %, T-points covered | PASS |
| 8 | assembly sequence; tamper switch closed assembled, open at +2 mm | PASS |
| 8b | vibration first MAIN mode with 4 bosses >= 150 Hz | PASS |
| 9 | split screw loop pitch <= 45 mm | PASS |
| 10 | fit checks use the real KiCad-exported MAIN STEP | PASS |

## Folder guide

| Path | Contents |
|---|---|
| `*.FCStd` | FreeCAD parametric enclosure model |
| `*.step` | Part and assembly STEP models |
| `*.stl` | Part STL meshes |
| `*mech-bom.csv` | Mechanical bill of materials |
| `drawings/` | 2D drawings of each part and the assembly (PDF/SVG) |
| `labels/` | Label and legend artwork (PDF/SVG) |
| `reference/` | The board's STEP model the enclosure was fitted against |
| `fit-check.txt` | Board-to-enclosure fit check results and assumptions |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the electrical folder) |

## Drawings

- [`Joshua-assembly-instructions.pdf`](drawings/Joshua-assembly-instructions.pdf)
- [`front-cap.pdf`](drawings/front-cap.pdf)
- [`lens-bracket.pdf`](drawings/lens-bracket.pdf)
- [`light-seal.pdf`](drawings/light-seal.pdf)
- [`lower-shell.pdf`](drawings/lower-shell.pdf)
- [`rear-plate.pdf`](drawings/rear-plate.pdf)
- [`service-cover.pdf`](drawings/service-cover.pdf)
- [`sunshield.pdf`](drawings/sunshield.pdf)
- [`upper-shell.pdf`](drawings/upper-shell.pdf)

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open the `.FCStd` model in FreeCAD, or start from the STEP files in any CAD tool.
2. Change the enclosure to match your board: outline, openings and mounting positions.
3. Replace `reference/*.step` with your own board's STEP export from Electrical Design/3d/ and check the board against the enclosure for interference.
4. Keep `interface.yaml` identical in both folders; it is the contract between them.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
