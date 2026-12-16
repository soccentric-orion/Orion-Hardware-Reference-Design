# Orion rev-A

Product: Orion  
Revision: A

## Board

- Size: 176.0 x 110.0 mm, 8 layers, 1.6 mm
- Corner radius: 2.0 mm
- Max component height: 18.0 mm top, 2.5 mm bottom
- Mounting holes: 6
- Edge connectors: 6
- LEDs: 3

## Design

- Parts: 423 (ALL, FULL variants)
- Nets: 506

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
