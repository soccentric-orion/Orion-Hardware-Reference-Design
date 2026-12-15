# Orion rev-A Toolchain

| Tool | Version | Pin / invocation |
|---|---|---|
| KiCad | 10.0.8 | docker/Dockerfile digest sha256:4ae56a2c... |
| FreeCAD | 26.3 | AppImage SHA-256 e2028091... unpacked as /opt/freecad |
| Freerouting | 2.1.0 | headless Java 21 wrapper docker/freerouting |
| Python | 3 | pcbnew, numpy, PyYAML (container) |
| GNU Make | host + container | root Makefile wrappers, ORION_IN_CONTAINER guard |

All builds run inside the pinned Docker image. Host KiCad/FreeCAD installations
are never used as the build reference.
