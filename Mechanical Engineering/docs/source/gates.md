# Joshua rev-A ME Gates

| Phase | Gate | Result |
|---|---|---|
| 1 | Requirements REQ-001..REQ-016 locked | PASS |
| 2 | Purchased parts listed with MPN/example and ⚠ tracked | PASS (docs/enclosure/deviations.md) |
| 3 | Parametric params.csv + YAML; envelope check 78.0 x 143.6 x 83.0 | PASS (`python3 enclosure/joshua_params.py`) |
| 4 | All manufactured parts + openings generated from YAML/params | PASS (`make enclosure-model`) |
| 5 | 11-point fit check against real build/3d/Joshua.step | 11/11 PASS (`build/enclosure/fit-check.txt`) |
| 6 | Drawings PDF/SVG per part + assembly instructions + labels | PASS (`build/enclosure/drawings`, `labels`) |
| 7 | STEP/STL/BOM/fit-check exported | PASS (`make build`) |
| 8 | Release report + enclosure zip with SHA-256 | PASS (`make release`) |
