# Orion rev-A Test Specification

| # | Test | Limit |
|---|---|---|
| T1 | 18/24/32 V input, reverse -32 V, OVP trip 33.8-35.2 V, surge ±0.5 kV L-L / ±1 kV L-E; no-button power-on; input current <= 1.7 A at 18 V design max | pass |
| T2 | STPMIC1 rails per §6.1 | ±3 %; VTT = VDD_DDR/2 ±1 % |
| T3 | DFU flash eMMC; boot eMMC (010), SD (101), NOR backup (001) | console on FT ch A |
| T4 | DDR stress at 25 C and chamber -20/+50 C (L2) / +40 C (L3) | no errors, >=5 K margin |
| T5 | Display + touch test pattern, 10-point touch, backlight PWM 0-100 % | pass |
| T6 | ETH1 1000BASE-T >= 900 Mb/s; ETH2 >= 250 Mb/s; PTP <= 1 us | pass |
| T7 | USB-A read >=30 MB/s, overcurrent 0.55 A ±10 %, FT4232H 4 channels, OTG gadget, J_SVC CC/DFU | pass |
| T8 | CAN-FD 2 Mbit/s loopback with termination on/off (60 ohm); RS-485 x2; RS-232 RTS/CTS loopback | pass |
| T9 | M4 firmware: DI thresholds, DO 0.5 A + short, AI ±0.2 % FS, AO ±0.1 % FS, encoder 1 MHz, PWM x4 | pass |
| T10 | Audio playback + mic/line loop via J_AUD; buzzer | pass |
| T11 | FULL: Wi-Fi association + AP, BT scan, LTE attach + 2.0 A burst, TPM random/PIRQ, DCMI capture | pass |
| T12 | Hold-up >=10 ms at 30.1 W; RTC coin cell retention; tamper timestamp | pass |
| T13 | Sequencing and back-power: 24 V off + J_SVC host, all SoC I/O and FT outputs <0.3 V; EN_V3P after VDD >=1 ms; PMIC watchdog 10 min soak | pass |
| T14 | USB-C CC/DFU both orientations; VBUS draws nothing from host | pass |
| T15 | Barrier 500 V DC isolated domains to GND/GND_CHASSIS (1 s, <1 mA) | pass |
| T16 | Mechanical gates with ME build: edge gap 2.0, light-pipe web/pitch, windows, IP20 sphere, IP65 front | pass |
