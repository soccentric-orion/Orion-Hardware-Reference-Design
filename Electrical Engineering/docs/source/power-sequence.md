# Orion rev-A Power Sequence

1. 24 V applied through J_PWR -> SMDJ33CA -> TPS26600 eFuse -> VIN_PROT -> hold-up -> LM61460 +5V.
2. +5V PGOOD enables the STPMIC1 VIN; PONKEY_N is held low through R_PON so turn-on starts without a button.
3. STPMIC1 default NVM order: BUCK3 VDD -> BUCK1 VDDCORE -> BUCK2 VDD_DDR + LDO3 VTT + REFDDR -> BUCK4 V3V3S -> LDO4 VDD_USB (after VDDA1V8_REG) -> LDO5 VDD_SD -> LDO1 V1V8 -> LDO2 EN_V3P -> NRST release.
4. LDO2 EN_V3P (1.8 V enable flag) enables U_V3P TPS62133 -> V3V3P. FT4232H, USB2422 and pull-ups into the SoC therefore rise after VDD is good.
5. Service VBUS only feeds the VBUS_DET divider (no back-power).
6. PMIC watchdog is left disabled in the NVM (verified in T13 by a 10-minute soak with no kick); TF-A writes WDG_EN = 0 if a variant ships enabled.
