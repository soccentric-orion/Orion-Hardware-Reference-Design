# Orion rev-A Contract Change Proposal

Per EE §1.4, the following org contract changes are proposed (no org repo file has been changed):

1. `board_name`/manifest: change "DK2" to "Orion rev-A"; camera description "MIPI CSI" to "DCMI parallel camera" (FULL).
2. CAN wording "bxCAN" -> "FDCAN".
3. GPIO line for `gpio-can0-term`: `gpiochip0 line 17` does not exist (each STM32MP1 bank is 16 lines); use PA10 = line 10 and add `gpio-can1-term` PA4 = line 4.
4. `ttySTM2` modes add `["rs485"]` (USART6 RS-485 #1) and add `ttySTM3` (USART1 RS-485 #2) with `rs485`; `ttySTM1` remains RS-232 (USART2).
5. Add `eth1` (LAN7800), `wwan0` (FULL), `has_tpm: true` on FULL.
6. `spidev0.0` is J_EXP SPI4 (aliased in DT so it enumerates as spidev0).
7. Document that CAN and RS-485 are Linux-owned in rev A (D10).
8. HAL header: correct memory to 1 GB, GPU to 3D GC Nano, USB to EHCI/OHCI + DWC2 OTG, remove UNICAM/NVMe/Hailo PCIe; `CPU_MAX_FREQ_MHZ 650` is correct for FAA3.
9. `Orion-OS/kas/boards/orion.yaml`: add machine `stm32mp157f-orion` and DT pinmux per docs/dt-pinmux.md; wic A/B layout requires eMMC >= 32 GB.
