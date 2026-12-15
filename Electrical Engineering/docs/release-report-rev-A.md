# Orion rev-A EE Release Report

## 1. Summary
Orion rev-A is a 176 x 110 mm, 8-layer ENIG panel HMI / industrial gateway:
ST STM32MP157FAA3 LFBGA448 (2x A7 650 MHz + M4), STPMIC1, 1 GB DDR3L (2x 4Gb x16),
32 GB eMMC, 32 MB QSPI NOR, microSD, GbE (DP83867IR) + USB-GbE (LAN7800-I),
2x isolated CAN-FD, 2x isolated RS-485, RS-232, 8 DI / 4 DO / 2 AI / 2 AO,
RS-422 encoder, 4 PWM, 7 inch MIPI DSI display + PCAP touch, audio codec/amp/speaker,
Wi-Fi/BT and M.2 LTE + TPM + DCMI camera on FULL, 24 V DC input 18-32 V.
Variants: STD and FULL.

## 2. Gate table
See docs/gates.md. ERC 0 errors; DRC errors 0; schematic parity 0; board layout
airwires/unconnected warnings tracked in docs/issues.md ISS-080.

## 3. Deviations
See docs/deviations.md (DV-1..DV-14).

## 4. ⚠ items verified
Panel selection in docs/panel.md; connector MPNs from YAML/EE BOM; surge/protection
values in docs/compliance.md; crystal load caps in docs/value-provenance.md.

## 5. Known risks / prototype tests
Human EE review of high-speed DDR/RGMII/DSI routing and the open unconnected warnings
before fabrication; CM DFM/DFA review; T1..T16 prototype tests in docs/test-spec.md;
first-article X-ray/AOI and thermal chamber testing.

## 6. Contract change proposal
See docs/contract-change-proposal.md (manifest/HAL/kas corrections; no org repo modified).

## 7. CM package
`build/release/Orion-rev-A-mfg.zip` with README-CM.md, fab, assembly, bom, 3d, docs,
compliance and programming README; SHA-256 printed by gen_cm_zip.py.
