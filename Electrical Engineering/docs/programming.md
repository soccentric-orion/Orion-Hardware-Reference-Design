# Orion rev-A Programming and Recovery

- Production boot setting: SW_BOOT 010 (eMMC, SDMMC2).
- Recovery/DFU: SW_BOOT 000; connect J_SVC USB-C to host, apply 24 V, run STM32CubeProgrammer with the release `flashlayout.tsv`.
- UART serial boot: UART4 on FT4232H channel A (ttySTM0), 115200 8N1.
- JTAG/SWD: J_TC Tag-Connect TC2050 (fitted) or J_JTAG 10-pin Cortex (DNP); FT4232H channel C MPSSE.
- Console UARTs: FT ch A UART4 (Linux ttySTM0), FT ch B UART7 (M4 console).
- FT ch D controls NRST, BOOT0-2 override and PONKEY_N.
- Field updates: SWUpdate A/B on eMMC; QSPI NOR holds backup FSBL/FIP and U-Boot env.
- Secure boot OTP keys are NOT programmed at the CM unless a separate provisioning flow is contracted.
