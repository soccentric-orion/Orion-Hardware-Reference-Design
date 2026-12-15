# Orion rev-A EE Deviations

| ID | Spec item | Change | Reason / source |
|---|---|---|---|
| DV-1 | STM32MP157FAB3 800 MHz | STM32MP157FAA3 LFBGA448, 650 MHz, VDDCORE 1.2 V | EE §1.5 DV-1 (ISS-001/005/023/045) |
| DV-2 | -40..85 C ambient | -20..+50 C at L2 18 W; +40 C at L3 24.6 W | EE DV-2 display/thermal model |
| DV-3 | FT4232H works unpowered | FT4232H/USB2422 from V3V3P; VBUS sensed only | EE DV-3 back-power |
| DV-4 | microSD on rear edge | microSD under service door | EE DV-4 |
| DV-5 | VESA 75 option | deleted; panel mount only | EE DV-5 |
| DV-6 | panel cut-out 184x118 | cut-out 187x121, body 185x119, edge gap 2.0 | EE DV-6 |
| DV-7 | J_DI 10 pins with FE | J_DI 9 pins, FE on J_PWR only | EE DV-7 |
| DV-8 | eMMC HS200 | eMMC 5.1 DDR52, 3.3 V I/O | EE DV-8 |
| DV-9 | trace/ETM | JTAG/SWD + SWO only | EE DV-9 |
| DV-10 | TPM SPI SLB9672 | SLB9673 I2C 0x2E FULL | EE DV-10 |
| DV-11 | RS-485 #2 on UART8 | USART1 PZ7/PZ6/PA12 | EE DV-11 |
| DV-12 | AI REF3025 | REF5025 + 0.01 % divider, 0.137 % worst case | EE DV-12 |
| DV-13 | Mic/line on header | internal 4-pin J_AUD | EE DV-13 |
| DV-14 | Typical 7.5 W | typical ~10.0 W, design max 30.1 W input | EE DV-14 |
