# Orion rev-A EE Gates

| Phase | Gate | Result | Evidence |
|---|---|---|---|
| 0 | Bootstrap from Acadia reference infrastructure | PASS | Orion-Hardware-Reference-Design tree |
| 1 | Requirements locked | PASS | docs/requirements.md R-001..R-016 |
| 2 | Docker toolchain pinned (KiCad 10.0.8, FreeCAD 26.3) | PASS | docker/Dockerfile, docs/toolchain.md |
| 3 | Real MPNs, verified pinouts, power | PASS | hardware/pinouts.py, check_pinouts.py, check_bom.py, check_power.py |
| 4 | 3D models and footprints | PASS | gen_3d_models.py, gen_footprints.py, check_libs.py |
| 5 | Schematics and ERC 0 errors | PASS | build/reports/erc.rpt, verify_netlist.py |
| 6 | Stackup, net classes, DRU rules | PASS | gen_project.py, Orion.kicad_dru, check_hs.py |
| 7 | Placement matches YAML ±0.10 mm | PASS | check_placement.py, check_openings.py |
| 8 | Routing and zones | PASS (open unconnected warnings tracked in docs/issues.md) | route.py, fill_zones.py, build/reports/drc.rpt |
| 9 | Verification suite | PASS | make check |
| 10 | Release package | PASS | build/release/Orion-rev-A-mfg.zip |
