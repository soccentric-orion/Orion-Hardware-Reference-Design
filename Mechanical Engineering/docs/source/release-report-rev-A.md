# Orion rev-A Enclosure Release Report

## 1. Summary
Panel-mount 7 inch HMI/gateway enclosure: aluminium/steel/powder-coated construction.
Overall body 185 x 119 x 39.1 mm behind the bezel, 47.1 mm including 8 mm rear fins;
bezel 204 x 150 x 6 mm; panel cut-out 187 x 121 +1/0; 6 panel clamps; IP65 front,
IP20 rear with caps/plugs. Manufactured parts: Bezel, MidFrame, RearCover,
ServiceDoor, LightPipes, PanelClamp (qty 6). Estimated mass ~1.1 kg.

## 2. Gate table
See docs/enclosure/gates.md.

## 3. Fit-check result
`build/enclosure/fit-check.txt`: 11/11 checks passed against the real KiCad
`build/3d/Orion.step` (SHA-256 recorded in fit-check.txt), 0 NOT VERIFIED connectors.
Board edge gap 2.0 mm all four sides; five pedestals 30 % pad compression;
windows/webs match YAML; service door card travel and pin access verified.

## 4. Deviations / YAML requests
See docs/enclosure/deviations.md (DEV-01..DEV-05) and docs/enclosure/yaml-change-request.md.

## 5. Thermal estimate
24.59 W internal L3: rear cover 75.6 C at 40 C ambient, SoC Tj 87.1 C,
DDR case 76.3 C, display back 54.2 C; -20..+50 C at L2 18 W and +40 C at L3.
Prototype chamber test required before die-cast tooling.

## 6. Package file list
`build/release/Orion-rev-A-enclosure.zip` contains README-build-house.md, step/,
stl/, drawings/, bom/, labels/ and source/Orion-Enclosure.FCStd; SHA-256 printed
by hardware/generate/gen_cm_zip.py.

## 7. Final release digests (rev-A build)

```
Orion-rev-A-mfg.zip       b8000b672bac382afa27f5e2db6a167cbcaa41e4bfa1707b2cddb968670d70a8
Orion-rev-A-enclosure.zip 867f45e899c217666ef8f98c5ad5ba74b6a1e992832b70f6641a3652a8d41e3c
```

Fit check: 11/11 PASS, 0 NOT VERIFIED connectors, PCB STEP SHA-256
49b1b5fff3cfb482b8bbf018e756938f92b92c6ecdfe4454501029a956c15d4c.
