# Orion rev-A Schematic Self-Review

| Area | Result |
|---|---|
| Power input | 24 V J_PWR -> SMDJ33CA -> TPS26600 eFuse (OVP 34.5 V, ILIM 2.0 A) -> 3x470 uF -> LM61460 +5V |
| PMIC rails | STPMIC1APQR buck/LDO pins mapped; EN_V3P (LDO2) enables TPS62133 V3V3P; PONKEY_N tied low via R_PON |
| SoC | 131 pin-group signals + power/strap balls mapped; PDR_ON/PDR_ON_CORE -> VDD; BYPASS_REG1V8 -> GND; internal 1.8 V/1.1 V/1.2 V DSI regulator caps present |
| DDR3L | 2x MT41K256M16TW 32-bit bus, 1066 MT/s; shared address/command/CS; VTT/VREF; ZQ 240R |
| Storage | eMMC 8-bit 3.3 V DDR52, QSPI NOR, microSD under door, CR2032 VBAT diode-OR |
| Ethernet | DP83867IR RGMII + LEDs, LAN7800 USB-GbE + EEPROM, 4x ESD arrays |
| USB | USB2514B host hub (2x USB-A, LAN7800, M.2), USB2422 service hub (FT4232H + OTG); VBUS sense only, no back-power |
| Display/audio | DSI 2-lane, touch I2C1, backlight boost, TLV320AIC3104 codec, TPA2005D1 amp, speaker/mic/buzzer |
| Comms | 2x ISOW1044 isolated CAN-FD with photo-relay termination; 2x ADM2587E isolated RS-485; TRS3232E RS-232 |
| Field I/O | ISO7741/2 isolators, MAX22190 8 DI, TPS274160B 4 DO, LM5017 field 3.3 V, 2x DAC8760 AO, OPA2197 AI buffer + REF5025 |
| Wireless/security | Murata 1DX Wi-Fi/BT, M.2 B-key LTE + nano-SIM, SLB9673 TPM, DCMI camera, board EEPROM + TMP1075 (FULL items) |
| ERC | 0 errors |
| Open items | Supplier panel drawing sign-off; connector ⚠ MPNs; full high-speed layout review |
