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

## 8. Final release digests (rev-A build)

```
Orion-rev-A-mfg.zip       b8000b672bac382afa27f5e2db6a167cbcaa41e4bfa1707b2cddb968670d70a8
Orion-rev-A-enclosure.zip 867f45e899c217666ef8f98c5ad5ba74b6a1e992832b70f6641a3652a8d41e3c
```

Fit check: build/enclosure/fit-check.txt 11/11 passed against real build/3d/Orion.step
(SHA-256 49b1b5fff3cfb482b8bbf018e756938f92b92c6ecdfe4454501029a956c15d4c), 0 NOT VERIFIED connectors.
