# Orion — Mechanical Design

Orion rev-A: STM32MP157F panel HMI / industrial gateway and enclosure. This folder holds the mechanical design: the FreeCAD enclosure model with STEP and STL exports, drawings, labels, a mechanical BOM and the board-to-enclosure fit check. The board is in [Electrical Design](../Electrical%20Design/). [Back to overview](../README.md).

![Orion enclosure, 3D view](images/Orion-enclosure.png)

## Enclosure

|  |  |
|---|---|
| Overall size | 185.0 x 119.0 x 47.1 mm |
| Parts | bezel, light-pipe, mid-frame, panel-clamp, rear-cover, service-door |
| Model | Orion-Enclosure-FULL.FCStd, Orion-Enclosure.FCStd |

## Mechanical bill of materials

| Part | Qty | Description |
|---|---|---|
| Bezel | 1 | 6063-T5 extrusion + CNC or ADC12 die-cast |
| MidFrame | 1 | SECC 1.0 / 5052 2.0 sheet, laser + bend |
| RearCover | 1 | ADC12 die-cast + CNC finished windows/pedestals |
| ServiceDoor | 1 | 5052 1.5 mm, laser + bend |
| LightPipes | 1 | Clear PC rod D2.0 x3 |
| PanelClamp | 6 | Zinc die-cast + M4 stainless screw |
| 7 inch 1024x600 MIPI DSI display + PCAP + 3 mm cover glass … | 1 | supplier assembly to our drawing (panel MPN fixed in EE docs/panel.md) |
| Panel gasket EPDM/silicone 3 x 6 mm vulcanised ring | 1 | custom die-cut, 40 Shore 00 / closed-cell silicone |
| Conductive gasket strip (rear cover to bezel) | 1 | Chomerics SOFT-SHIELD 5000 class |
| VHB 4991 1.5 mm die-cut frame + DOWSIL 3145 silicone bead | 1 | 3M 4991 / Dow DOWSIL 3145 |
| Thermal gap pads 1.0 / 1.5 / 2.0 mm >= 3 W/mK | 5 | Bergquist TGP 3000 class |
| Standoff PEM SO-M3-5 | 6 | PEM SO-M3-5 |
| Speaker 1 W 8 ohm 28 mm IP65 membrane | 1 | PUI AS02808PR-WR-R (or equivalent) |
| Panel clamps (screw clamp 0.5 N m) with M4 screw | 6 | generic HMI panel clamp |
| Dust caps RJ45 x2, USB-A x2, USB-C x1 | 5 | silicone dust caps |
| Screws M3 x 8 A2 (rear cover x8), M3 x 6 (mid-frame x6), M3 … | 26 | ISO 14581 / DIN 125 A2 |
| Screws M2.5 captive (service door x4) | 4 | ISO 14581 M2.5 x 8 A2 |
| Labels 3M 7871 (rear rating, door label) | 2 | 3M 7871 |
| Wi-Fi dipole RP-SMA + U.FL-RP-SMA bulkhead cable 150 mm … | 1 | per Murata 1DX approved antenna list |
| LTE antennas SMA + U.FL-SMA cables (FULL) | 2 | per Quectel EM05-G approved list |

The full list is in [`Orion-mech-bom.csv`](Orion-mech-bom.csv).

## Board-to-enclosure fit check

11 of 11 checks pass. Results are published as reported; details and measured values are in [`fit-check.txt`](fit-check.txt).

| # | Check | Result |
|---|---|---|
| 1 | no interference, board inside cavity, pedestal gaps, FPC connectors in slot | PASS |
| 2 | board on 6 standoffs | PASS |
| 3 | every connector/LED/button/bulkhead has window/hole/pipe; transform sample | PASS |
| 4 | board-edge-to-inner-wall equals YAML 2.0 +/-0.1 on all four sides | PASS |
| 5 | openings match YAML, clearance rule, webs >= min_web, light pipe holes | PASS |
| 6 | pedestal heights/compression 20-40 %, clear of mid-frame, no unlisted parts | PASS |
| 7 | gasket compression 25-35 % at panel 1-6 mm with clamps at torque | PASS |
| 8 | body passes cut-out >=1.0 per side; bezel lip overlap >=6 mm worst case | PASS |
| 9 | service door card travel/finger access, plate covers, bosses clear | PASS |
| 10 | pin access O2.0 x 5.5 reaches SW_RST/SW_REC; travel >=0.2 | PASS |
| 11 | IP20 with plugs/dust caps; large openings reported | PASS |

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

- [`Orion-assembly-instructions.pdf`](drawings/Orion-assembly-instructions.pdf)
- [`bezel.pdf`](drawings/bezel.pdf)
- [`display-subassembly.pdf`](drawings/display-subassembly.pdf)
- [`light-pipe.pdf`](drawings/light-pipe.pdf)
- [`mid-frame.pdf`](drawings/mid-frame.pdf)
- [`panel-clamp.pdf`](drawings/panel-clamp.pdf)
- [`rear-cover.pdf`](drawings/rear-cover.pdf)
- [`service-door.pdf`](drawings/service-door.pdf)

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
