# Orion rev-A EE Requirements

| ID | Domain | Requirement | Quantitative limit | Source | Verification |
|---|---|---|---|---|---|
| R-001 | Product | STM32MP157FAA3 LFBGA448 chip-down HMI / gateway | 176 x 110 mm, 8 layers | spec/electrical.md §1.3 D1 | check_bom, check_mp1_pins |
| R-002 | Memory | 2x DDR3L 4Gb x16 (1 GB, 32-bit) at 1066 MT/s | 1.35 V rail, 32-bit | D2 | check_bom, check_rails |
| R-003 | Storage | 32 GB eMMC 5.1 8-bit at DDR52 3.3 V, 32 MB QSPI NOR, microSD under door | 3.3 V I/O | D3/D4 | check_bom, check_bootmodes |
| R-004 | Power | 24 V DC input 18-32 V, TVS + TPS26600 eFuse OVP 34.5 V, hold-up >= 10 ms at 30.1 W | 2.0 A ILIM | D11, §6.4 | check_power, check_protection |
| R-005 | PMIC | STPMIC1APQR rails: VDDCORE 1.2 V, VDD_DDR 1.35 V, VDD/V3V3S 3.3 V, VTT/VREF, VDD_USB, VDD_SD, EN_V3P | EN_V3P after VDD | §6.1, §6.3 | check_rails, check_sequence |
| R-006 | Service USB | USB-C -> USB2422 -> FT4232H + STM32 OTG DFU, powered from V3V3P only | no VBUS back-power | D5 | check_backpower |
| R-007 | Debug | JTAG/SWD 10-pin Cortex (DNP) + TC2050 + FT4232H MPSSE; UART4/UART7 consoles | SWO on JTDO | D17 | check_pin_map |
| R-008 | Ethernet | DP83867IR RGMII GbE + LAN7800 USB-GbE, magjack LEDs | 1000BASE-T | §1.1, 8.7 | check_bom |
| R-009 | Isolation | 2x ISOW1044 CAN-FD + 2x ADM2587E RS-485 isolated, switchable termination; RS-232 | 2.0 mm barrier intent | §3, §8.10 | check_creepage, check_bom |
| R-010 | M4 I/O | 8 DI / 4 DO / 2 AI / 2 AO / RS-422 encoder / 4 PWM on J_EXP | AI <= 0.2 % FS | D9, §6.6 | check_bom, check_pin_map |
| R-011 | Display/Audio | 7 inch DSI 1024x600, PCAP touch, backlight boost, codec, amp, speaker, mic/line, buzzer | panel fixed in docs/panel.md | D7 | check_docs |
| R-012 | Wireless/Security | Murata 1DX Wi-Fi/BT, M.2 B-key LTE + nano-SIM, SLB9673 TPM, DCMI camera (FULL) | FULL variant | D12/D15/D8 | check_bom |
| R-013 | Boot | BOOT DIP: 010 eMMC production, 101 SD, 001 QSPI, 000 serial/DFU | door label match | D4 | check_bootmodes |
| R-014 | Thermal | -20..+50 C ambient at L2 <= 18 W internal; +40 C at L3 24.6 W | display -20..70 C | DV-2 | check_power, enclosure thermal |
| R-015 | Variants | STD and FULL BOM/CPL, FULL items DNP in STD | no FULL in STD BOM | §1.2 | check_bom, check_outputs |
| R-016 | Verification | 0 ERC errors, 0 DRC errors, 0 schematic parity, all check scripts pass | gates 0 | §C | make check |
