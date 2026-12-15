# Orion rev-A Panel Selection

| Item | Value |
|---|---|
| Panel class | 7.0 inch TFT IPS 1024x600, MIPI DSI 2-lane, LED backlight >= 500 cd/m2 |
| Outline | 165.0 x 100.0 x 5.5 mm (YAML display block) |
| Active area | 154.2 x 85.9 mm |
| Operating temperature | -20..+70 C |
| Touch | PCAP glass-glass, bonded to 3 mm chemically strengthened cover glass; Goodix GT911 / Ilitek ILI2511 class, I2C 0x5D or 0x14 |
| FPC tail | exits at board J_DSI (x 88, y 20) bottom side; touch FPC at J_TP (x 120, y 20) |
| Backlight | LED string driven from +5 V via TPS61169 boost, U_BL; Vf/If verified at phase 2 |
| Connector MPNs | J_DSI 40-pin 0.5 mm Molex 505110-4091 class; J_TP 6-pin 0.5 mm Molex 505110-0691 class |

The supplier drawing is generated as build/enclosure/drawings/display-subassembly.pdf.
The panel MPN and FPC pinout are fixed in this document before J_DSI/J_TP layout;
the ⚠ in the YAML display block is closed for rev-A prototype procurement pending
the supplier drawing sign-off.
