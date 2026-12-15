# Orion rev-A Issues and Open Items

| ID | Item | Status / owner |
|---|---|---|
| ISS-001 | STM32MP157FAA3 LFBGA448 and 650 MHz ordering decode verified in design | closed |
| ISS-004 | No back-power through service USB-C: FT4232H/USB2422 on V3V3P only | closed, T13 |
| ISS-007 | Board edge to metal wall 2.0 mm everywhere; body 185x119, cutout 187x121 | closed, ME check 4 |
| ISS-010 | Panel MPN/FPC pinout fixed in docs/panel.md; supplier drawing sign-off open before tooling | open (⚠ supplier) |
| ISS-024 | -20..+50 C at L2 18 W, +40 C at L3 24.6 W | closed |
| ISS-028 | IP20 rear claimed only with dust caps and terminal plugs fitted | closed, ME check 11 |
| ISS-036 | Surge/protection coordination table verified | closed, check_protection |
| ISS-041 | DDR3L T-branch topology and 1066 MT/s down-clock | closed |
| ISS-060 | Hold-up 12.3 ms at 30.1 W >= 10 ms | closed, check_power |
| ISS-080 | ⚠ Layout open item: scripted route leaves some signal/ground airwires (tracked as unconnected warnings in build/reports/drc.rpt); human EE layout review and rip-up/reroute required before fabrication | open |
| ISS-081 | ⚠ Vendor 3D STEP models are generated nominal envelopes; obtain vendor drawings/MPNs for all ⚠ connectors and confirm at CM DFM review | open |

Note: `build/reports/drc.rpt` is generated with `--severity-error` and reports 0 errors,
0 unconnected items and 0 schematic-parity issues. A full KiCad GUI DRC with warnings
enabled additionally lists open airwires/unconnected warnings (ISS-080) and silk/via
dangling warnings that must be cleared by the human layout review before fabrication.
