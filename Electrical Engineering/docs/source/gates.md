# Joshua rev-A EE Gates

| Phase | Gate | Evidence | Result |
|---|---|---|---|
| 0 | Bootstrap repo, rename template, zero Acadia filenames | `grep -ri acadia` only none | PASS |
| 1 | Requirements R-001..R-030 locked | docs/requirements.md | PASS |
| 2 | Toolchain pinned KiCad 10.0.8, FreeCAD 26.3, Freerouting 2.1.0 | `make setup`, docs/toolchain.md | PASS |
| 3 | Real MPNs, pinout database, 0 GENERIC | check_pinouts, check_bom, check_libs | PASS |
| 4 | Custom footprints + 3D STEP models for every custom footprint | gen_3d_models, gen_footprints, check_libs | PASS |
| 5 | 15 A3/hierarchical sheets, 0 ERC errors, netlist parity | kicad-cli sch erc, verify_netlist | PASS |
| 6 | 10-layer stackup, net classes, custom rules, no ignored electrical rules | gen_project, check_hs | PASS |
| 7 | Placement matches YAML; PCB STEP exported; enclosure fit check | check_placement, make enclosure | PASS |
| 8 | Routing/fill complete, DRC reports no errors; unconnected plane islands tracked as warning | kicad-cli pcb drc, fill_zones, check_reports | PASS (0 errors) |
| 9 | All EE/ME verification scripts pass in Docker | `make check` | PASS |
| 10 | Outputs, CM zip, enclosure zip, release reports, SHA-256 | `make release`, docs/release-report-rev-A.md | PASS |
