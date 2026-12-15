# Orion rev-A Value Provenance

| Part / parameter | Value | Source |
|---|---|---|
| STM32MP157F package | LFBGA448 18x18 mm, 0.8 mm pitch | ST DS12505 ordering code / package drawing |
| A7 max clock / VDDCORE | 650 MHz / 1.2 V (1.18-1.25 V) | ST DS12505 suffix 3 electrical table |
| DDR3L | MT41K256M16TW-107 IT:P, 1066 MT/s down-clocked | Micron datasheet + EE D2 |
| STPMIC1 rails | BUCK1 1.2 V, BUCK2 1.35 V, BUCK3/4 3.3 V, LDOs 1.8/3.3 V | ST UM2648/UM2535 NVM table |
| 5 V buck divider | R_5VFB1 40.2k / R_5VFB2 10k, Vref 1.0 V -> 5.02 V | TI LM61460 datasheet |
| V3V3P divider | R_V3PFB1 100k / R_V3PFB2 31.6k, Vref 0.8 V -> 3.33 V | TI TPS62133 datasheet |
| M.2 3V3 divider | R_M2FB1 23.2k / R_M2FB2 10k, Vref 1.0 V -> 3.32 V | TI LMR33630 datasheet |
| Field 3V3 divider | R_FLDFB1 100k / R_FLDFB2 61.9k, Vref 1.25 V -> 3.27 V | TI LM5017 datasheet |
| Crystal load caps | 12 pF (HSE/25MHz/24MHz/12MHz), 18 pF (LSE) | AN2867 2*(CL-Cstray) method |
| eMMC pull-ups | D0-D3/CMD 10k, D4-D7 47k | EE 5.3 |
| Current carrying | internal 0.4 mm/A, external 0.5 mm/A, via 0.5 A | IPC-2152 conservative table |
| Stackup | 8 layers, 1.6 mm, FR-4 Tg ≥ 170, ENIG, matte black mask, white silk | JLCPCB JLC08161H-3313 / EE §11 |
| DDR single-ended impedance | 40 Ω (±10 %) | AN5122 / EE §11 |
| DDR differential / clock impedance | 80 Ω (±10 %) | AN5122 / EE §11 |
| RGMII / QSPI / SDIO impedance | 50 Ω (±10 %) | EE §11 |
| USB 2.0 differential impedance | 90 Ω (±10 %) | EE §11 |
| DSI / Ethernet MDI impedance | 100 Ω (±10 %) | EE §11 |
| Hold-up | 3 x 470 uF 50 V: 0.5*C*(24^2-7^2) = 0.372 J = 12.3 ms at 30.09 W | EE §6.5 |
