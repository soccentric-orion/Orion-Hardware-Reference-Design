# Orion rev-A Device-Tree Pinmux Plan

This table is the source for `meta-orion` device tree pin groups. All 131
function signals are verified by `hardware/check/check_mp1_pins.py` and
`hardware/check/check_pin_map.py` against the independent pinout database.

| Function | Balls / AF | Owner |
|---|---|---|
| UART4 console | PG11 UART4_TX (AF6), PB2 UART4_RX (AF8) | A7 ttySTM0 |
| UART7 M4 console | PE8 UART7_TX (AF7), PE7 UART7_RX (AF7) | M4 |
| USART2 RS-232 | PD5 TX (AF7), PD6 RX (AF7), PD4 RTS (AF7), PE15 CTS (AF7) | A7 ttySTM1 |
| USART6 RS-485 #1 | PC6 TX, PC7 RX, PG12 RTS/DE | A7 ttySTM2 rs485 |
| USART1 RS-485 #2 | PZ7 TX, PZ6 RX, PA12 RTS/DE | A7 ttySTM3 rs485 |
| USART3 Wi-Fi/BT HCI | PB10 TX, PB12 RX, PG8 RTS, PI10 CTS | A7 FULL |
| RGMII / MDIO | PG5, PG4, PG13, PG14, PC2, PE2, PB11, PC1, PA2, PC4, PC5, PB0, PB1, PA1, PA7 | A7 eth0 |
| SDMMC1 microSD | PC8-PC11, PC12, PD2 | A7 |
| SDMMC2 eMMC 8-bit | PB14, PB15, PB3, PB4, PA8, PA9, PE5, PD3, PE3, PG6 | A7 boot |
| SDMMC3 Wi-Fi SDIO | PF0, PF4, PF5, PD7, PG15, PF1 | A7 FULL |
| QSPI NOR BK1 | PF8, PF9, PF7, PF6, PB6, PF10 | A7 boot |
| FDCAN1/2 | PH13, PI9 / PB13, PB5 | A7 can0/can1 |
| CAN term GPIO | PA10 (line 10), PA4 (line 4) | A7 |
| I2C4 PMIC | PZ4, PZ5 | A7 secure |
| I2C1 board | PF14, PF15 | A7 i2c-1 |
| I2C2 board | PH4, PH5 | A7 i2c-2 |
| I2C5 J_EXP | PD0, PD1 | A7/M4 |
| SPI4 J_EXP | PE12, PE13, PE14, PE4 | A7 spidev0 |
| SPI1 field (M4) | PZ0, PZ1, PZ2, PZ3, PG10, PG9 | M4 |
| SPI2 AO (M4) | PI1, PI2, PI3, PI0, PI8, PG0, PG1 | M4 |
| TIM1 encoder | PE9, PE11, PE10 | M4 |
| TIM4 PWM x4 | PD12, PD13, PD14, PD15 | M4 |
| SAI2 audio | PI5, PI6, PI7, PE0, PF11 | A7 |
| TIM12 backlight / TIM2 buzzer | PH6 / PA3 | A7 |
| DCMI 8-bit (FULL) | PH9, PH10, PH11, PH12, PH14, PI4, PB8, PE6, PA6, PH8, PB7 | A7 FULL |
| Touch / TE / LEDs / buttons | PH2, PH3, PA13, PA14, PA15, PA0 | A7/M4 |
| Misc | PH7, PG7, PH15, PI11, PC13, PF12 | A7/M4 |
| DDR3L PHY | 32 DQ, 4 DQS pairs, 4 DM, 16 A, 3 BA, CK, CKE, ODT, CS, RAS/CAS/WE, RESET | DDR controller |
