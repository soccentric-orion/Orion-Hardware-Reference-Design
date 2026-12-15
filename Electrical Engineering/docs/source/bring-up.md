# Orion rev-A Bring-Up

1. Visual inspection and rail shorts check on 24 V, +5V, +3V3P, VDDCORE, VDD_DDR.
2. Apply 24 V current-limited 0.5 A; verify +5V, VDDCORE 1.2 V, VDD_DDR 1.35 V, V3V3S/VDD 3.3 V and V3V3P 3.3 V.
3. Check PONKEY_N low, PMIC INTn, NRST release and EN_V3P rising after VDD.
4. Connect J_SVC; verify VBUS draws no current back into unpowered board; confirm FT4232H channels A-D enumerate.
5. Set SW_BOOT 000 for DFU; flash eMMC via STM32CubeProgrammer using the release flashlayout.tsv.
6. Set SW_BOOT 010 (production) and boot TF-A/OP-TEE/U-Boot/Linux; console on FT ch A (UART4 ttySTM0).
7. Run DDR stress at 25 C; run T1..T16 per docs/test-spec.md.
8. Program board EEPROM, LAN7800 MAC and FT4232H EEPROM product string `Orion-SVC`.
