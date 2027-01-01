# Orion-Hardware-Reference-Design

STM32MP157F panel HMI and industrial gateway: board and enclosure, revision A.

This repository holds the KiCad electrical design, the FreeCAD enclosure and the files made from them: fabrication outputs, bills of materials, drawings and check reports. It is for hardware engineers who want to review, change or build the design. It contains no software.

![Orion board](Electrical%20Design/images/Orion-pcb.png)

## Features

- STM32MP157FAA3 with STPMIC1 power management, 32-bit DDR3L, 32 GB eMMC, 32 MB QSPI NOR and microSD
- 7-inch 1024x600 DSI panel with touch and backlight; audio
- 2x Gigabit Ethernet (DP83867IR and LAN7800); 24 V input
- 2 isolated CAN FD, 2 isolated RS-485, RS-232
- 8 digital inputs, 4 digital outputs, analog I/O, encoder input
- Two build variants: `STD`, and `FULL`, which adds Wi-Fi/Bluetooth (Murata 1DX), M.2 LTE with SIM, camera connector, TPM

## Status

Revision A is a reference design. No built board, bring-up, first-article inspection or certification is recorded in this repository.

Known gaps:

- **The layout is not finished.** The last DRC report lists 86 unconnected items. Do not order boards from the files in `fab/` as they stand.
- **The display panel part number is still open.** Check it before ordering or cutting the bezel.
- **Open values.** 22 values in `interface.yaml` carry a warning sign because they still need to be confirmed.
- **Reports list errors only.** ERC and DRC warnings are not included.

## Design data

| Item | Value |
|---|---|
| Board | 8-layer, 176 x 110 mm, 1.6 mm thick |
| Schematic | 12 sheets, 423 parts, 506 nets |
| BOM `STD`, lines / placed parts | 149 / 394 |
| BOM `FULL`, lines / placed parts | 164 / 418 |
| ERC | 0 violations |
| DRC | 0 violations, 86 unconnected items |
| Enclosure | 185.0 x 119.0 x 47.1 mm |
| Fit check | 11 of 11 checks pass |
| Design ambient range | -20 to +50 C, full load up to +40 C (not tested) |

The ERC and DRC reports were made with KiCad 10.0.8 on 2026-12-16.

## Requirements

- KiCad 10 for the schematic and board; older versions cannot open these files
- FreeCAD for the enclosure. The models were saved with a 26.3 development build, so an older release may not open them correctly
- Any STEP, STL or PDF viewer if you only want to look

## Quick start

```bash
git clone https://github.com/soccentric-orion/Orion-Hardware-Reference-Design.git
cd Orion-Hardware-Reference-Design
```

Then open these files:

| To see | Open |
|---|---|
| Schematic and board | [`kicad/Orion.kicad_pro`](Electrical%20Design/kicad/Orion.kicad_pro) in KiCad |
| Schematic without KiCad | [`docs/schematic.pdf`](Electrical%20Design/docs/schematic.pdf) |
| Enclosure | [`Orion-Enclosure.FCStd`](Mechanical%20Design/Orion-Enclosure.FCStd) in FreeCAD |
| Enclosure, `FULL` variant | [`Orion-Enclosure-FULL.FCStd`](Mechanical%20Design/Orion-Enclosure-FULL.FCStd) in FreeCAD |
| Board and enclosure together | [`Orion-assembly.step`](Mechanical%20Design/Orion-assembly.step) |

## Outputs

Paths are inside `Electrical Design/`:

| Output | Path |
|---|---|
| Gerber and drill files | `fab/gerbers/`, `fab/drill/` |
| Other fabrication formats | `fab/Orion.ipc2581.xml`, `fab/Orion-odb.zip` |
| Electrical test netlist | `fab/Orion.ipc356` |
| Pick-and-place, test points | `assembly/pos.csv`, `assembly/testpoints.csv` |
| Bills of materials | `bom/Orion-rev-A-bom-STD.csv`, `bom/Orion-rev-A-bom-FULL.csv` (also `.xlsx`) |
| Approved vendors | `bom/avl.csv` |
| Fabrication and assembly drawings | `docs/fab-drawing.pdf`, `docs/assembly-top.pdf`, `docs/assembly-bottom.pdf` |
| 3D model and outline | `3d/Orion.step`, `3d/Orion-outline.dxf` |
| Check reports | `reports/erc.rpt`, `reports/drc.rpt` (also `.json`) |
| Design source data | `docs/source/decoupling.csv`, `docs/source/length-report.csv`, `docs/source/power-rails.csv` |

In `Mechanical Design/`, each enclosure part has a STEP and an STL file. The parts list is `Orion-mech-bom.csv`, the drawings are in `drawings/` and the label artwork is in `labels/`.

## Changing the design

The board and the enclosure share one contract, `interface.yaml`, with the outline, holes, connectors and heights. A copy sits in each design folder, and the two must stay identical.

1. Change the schematic or board in KiCad, and run ERC and DRC again.
2. Update both `interface.yaml` copies if anything mechanical moved.
3. Export the board STEP and copy it to `Mechanical Design/reference/`.
4. Update the enclosure and check the fit again.
5. Export the fabrication files, BOMs and drawings again.

The scripts that generated the outputs and ran the fit check are not in this repository.

## Checks

There are no automated tests. The recorded checks are:

- [ERC report](Electrical%20Design/reports/erc.rpt) and [DRC report](Electrical%20Design/reports/drc.rpt)
- [Electrical verification](Electrical%20Design/docs/verification.md): summary of the ERC, DRC and fit-check results
- [Fit check](Mechanical%20Design/fit-check.txt): board against enclosure

## Repository layout

| Path | Contents |
|---|---|
| `Electrical Design/kicad/` | KiCad project, symbol library, pinout and placement data |
| `Electrical Design/fab/`, `assembly/`, `bom/`, `3d/` | Manufacturing outputs |
| `Electrical Design/docs/`, `reports/` | Schematic PDF, drawings, verification notes, ERC and DRC reports |
| `Mechanical Design/` | FreeCAD model, part files, drawings, labels and fit check |
| `docs/` | Overview, getting started, system diagram |

## How it fits

![How Orion-Hardware-Reference-Design fits in](docs/diagrams/system.drawio.svg)

It is a self-contained design with its own electrical and mechanical folders. No connection to another Orion repository was confirmed in code or configuration, so it appears unconnected in the diagram.

## Documentation

- [Electrical design](Electrical%20Design/README.md) and [electrical overview](Electrical%20Design/docs/overview.md)
- [Mechanical design](Mechanical%20Design/README.md)
- [BOM summary](Electrical%20Design/docs/bom-summary.md)
- [Overview](docs/overview.md), [getting started](docs/getting-started.md) and [changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md).

## License

Dual licensed: CERN-OHL-P-2.0 ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
