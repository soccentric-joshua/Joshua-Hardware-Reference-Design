# Joshua Toolchain

| Tool | Pinned version | How |
|---|---|---|
| KiCad | 10.0.8 full | Docker image kicad/kicad:10.0.8-full (digest pinned in docker/Dockerfile) |
| kicad-cli / pcbnew | 10.0.8 | inside container only; ERC/DRC/gerbers/STEP via `make` |
| FreeCAD | 26.3 | AppImage SHA-256 verified and unpacked in docker/Dockerfile |
| Freerouting | v2.1.0 | /opt/freerouting/freerouting.jar, wrapper `freerouting` |
| Python | container python3 | pcbnew, numpy, PyYAML, Pillow |
| Docker | host | all toolchain targets via `docker run --user $(id -u):$(id -g)` |
| GNU Make | host + container | root Makefile wrappers, recipes in docker/Makefile |
| Java | OpenJDK headless | Freerouting runtime |

Available outputs: Gerber X2, Excellon drill + map PDF, IPC-D-356, IPC-2581, ODB++, pick-and-place CSV, BOM CSV/XLSX, schematic/fab/assembly PDFs, STEP, DXF, 3D renders. Builds refuse to run outside the pinned image; `make setup` prints exact versions.
