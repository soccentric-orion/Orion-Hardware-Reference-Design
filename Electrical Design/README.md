# Orion — Electrical Design

Orion rev-A: STM32MP157F panel HMI / industrial gateway and enclosure. This folder holds the electrical design: the KiCad project for the 8-layer 176 × 110 mm 1.6 mm thick PCB, with the fabrication, assembly, BOM, 3D and ERC/DRC outputs generated from it. The enclosure is in [Mechanical Design](../Mechanical%20Design/). [Back to overview](../README.md).

![Orion PCB, 3D view](images/Orion-pcb.png)

## Board

- Size: 176 × 110 mm, 8 layers, 1.6 mm thick
- Corner radius: 2.0 mm
- Max component height: 18.0 mm top, 2.5 mm bottom
- Mounting holes: 6

The design has 423 parts and 506 nets across 12 schematic sheets.

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | Power_In | 24 V input, TVS, eFuse, hold-up, +5V / +3V3_LTE buck, PFAIL (40 parts) |
| 8.2 | PMIC | STPMIC1 rails, TPS62133 V3V3P, expanders, R_PON (38 parts) |
| 8.3 | SoC_Power | STM32MP157FAA3 supply balls, internal regulators, ferrites (18 parts) |
| 8.4 | SoC_Clocks_Boot_Debug | HSE/LSE, BOOT DIP, NRST, JTAG, TC2050, LEDs, reset/recovery (40 parts) |
| 8.5 | DDR | 2x MT41K256M16TW DDR3L 4Gb x16, 32-bit bus, ZQ, VTT/VREF (10 parts) |
| 8.6 | Storage | 32 GB eMMC 5.1 8-bit, 32 MB QSPI NOR, microSD, RTC battery (23 parts) |
| 8.7 | Ethernet | DP83867IR + J_ETH1, LAN7800-I + J_ETH2, EEPROM, magjack LEDs (24 parts) |
| 8.8 | USB | USB2514B + USB-A + LAN7800 + M.2, USB2422 + FT4232H + J_SVC (26 parts) |
| 8.9 | Display_Touch_Audio | J_DSI, backlight boost, J_TP, codec, amp, speaker, mic, buzzer (23 parts) |
| 8.10 | Comms | ISOW1044 isolated CAN-FD x2, ADM2587E isolated RS-485 x2, RS-232 (41 parts) |
| 8.11 | M4_IO | ISO7741/2, MAX22190 DI, TPS274160B DO, field 3.3 V, DAC8760 AO, AI, encoder, J_EXP (77 parts) |
| 8.12 | Wireless_Security | Murata 1DX Wi-Fi/BT, M.2 B-key LTE + SIM, SLB9673 TPM, camera, board ID, temp (63 parts) |

## Bill of materials

| Variant | Line items | Parts placed | Manufacturers |
|---|---|---|---|
| STD | 149 | 394 | 33 |
| FULL | 164 | 418 | 37 |

CSV and XLSX lists are in [`bom/`](bom/). The same data is in `docs/bom-summary.md`.

## Verification

| Check | Result |
|---|---|
| ERC | 0 violations |
| DRC | 0 violations, 86 unconnected items, 0 schematic parity errors |

Full reports are in [`reports/`](reports/). Results are published as reported.

## Folder guide

| Path | Contents |
|---|---|
| `kicad/` | KiCad project: hierarchical schematic, PCB, symbol and footprint libraries, design rules |
| `fab/` | Fabrication data: Gerbers and drill files, IPC-2581, IPC-D-356 netlist, ODB++ |
| `assembly/` | Pick-and-place and test-point lists |
| `bom/` | Bills of materials per variant (CSV, XLSX) and the approved vendor list |
| `3d/` | 3D model (STEP), board outline (DXF) and renders |
| `reports/` | ERC and DRC reports (JSON and text) |
| `docs/` | Schematic, fabrication and assembly PDFs, plus generated overview, BOM and verification summaries |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the mechanical folder) |

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open `kicad/Orion.kicad_pro` in KiCad.
2. Change the board outline, connectors and parts for your product, then update the schematic and layout.
3. Re-run ERC and DRC and regenerate the Gerbers, drill files, BOM and pick-and-place.
4. If the outline, mounting holes or connector positions moved, update `interface.yaml` in both folders (Electrical Design and Mechanical Design), then re-run the enclosure fit check.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
