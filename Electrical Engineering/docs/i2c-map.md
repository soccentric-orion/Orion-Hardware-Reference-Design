# Orion rev-A I2C Address Map (EE 7.2)

| Bus | Device | Address |
|---|---|---|
| I2C1 (`i2c-1`) | TLV320AIC3104 codec | 0x18 |
| I2C1 | touch controller GT911 / ILI2511 | 0x5D (alternate 0x14) |
| I2C1 | TMP1075 temperature | 0x48 |
| I2C1 | camera SCCB (FULL) | 0x3C |
| I2C2 (`i2c-2`) | TCA6416A #1 | 0x20 |
| I2C2 | TCA6416A #2 | 0x21 |
| I2C2 | 24AA025E48 board EEPROM / EUI-48 | 0x50 |
| I2C2 | SLB9673 TPM (FULL) | 0x2E |
| I2C4 (secure) | STPMIC1 | 0x33 |
| I2C5 | J_EXP external | — |

All internal buses have 4.7k pull-ups to +3V3P; no duplicate addresses per bus.
