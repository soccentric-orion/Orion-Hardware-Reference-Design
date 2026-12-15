# Orion rev-A Boot Modes (DIP SW_BOOT)

Position 1 = BOOT0, 2 = BOOT1, 3 = BOOT2; ON = 1.

| BOOT2..0 | Source | Use |
|---|---|---|
| 0-0-0 | Serial: USB DFU (OTG) / UART4 | recovery, CM programming |
| 0-0-1 | QSPI NOR (backup FSBL + FIP) | recovery |
| 0-1-0 | eMMC (SDMMC2) | PRODUCTION setting |
| 1-0-1 | microSD (SDMMC1) | SD boot / update |
| others | not used | do not use |

The production DIP setting 010 is printed on the service door label and next to SW_BOOT.
FT4232H channel D can drive open-drain overrides on BOOT0..2 (R_BOOTx_FT 10k).
