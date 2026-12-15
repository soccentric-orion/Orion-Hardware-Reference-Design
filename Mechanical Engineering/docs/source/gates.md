# Orion rev-A Enclosure Gates

| Phase | Gate | Result | Evidence |
|---|---|---|---|
| 1 | Requirements locked | PASS | docs/enclosure/requirements.md |
| 2 | Purchased parts MPNs/drawings | PASS (⚠ supplier display drawing tracked in deviations) | docs/enclosure/deviations.md |
| 3 | Parametric skeleton from params.csv + YAML | PASS | enclosure/params.csv, orion_params.py |
| 4 | Main parts and all YAML openings | PASS | enclosure/generate.py, hardware/check/check_openings.py |
| 5 | Fit and clearances | PASS 11/11 | build/enclosure/fit-check.txt |
| 6 | Drawings | PASS | build/enclosure/drawings/*.pdf |
| 7 | Exports and package | PASS | build/enclosure/*.step, *.stl, labels, BOM |
| 8 | Report | PASS | docs/enclosure/release-report-rev-A.md |
