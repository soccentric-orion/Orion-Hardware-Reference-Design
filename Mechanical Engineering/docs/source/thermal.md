# Orion rev-A Thermal Design

## Inputs (EE 6.2 L3 design maximum: 24.59 W internal)
SoC 2.00 W; DDR3L + SoC DDR I/O 0.90; eMMC/NOR/SD 0.60; STPMIC1 loss 0.62;
V3V3P loads 4.49 + converter loss 0.50; backlight 3.00 + boost loss 0.41;
isolated comms 2.70; audio + buzzer 1.45; encoder supply 1.50; U_5V loss 2.06;
LTE module + U_M2PWR 3.75 (FULL); DAC8760 x2 0.60. Sum 24.59 W internal =
30.09 W input - 5.50 W leaving through USB-A ports.

## Paths
Backlight 3.4 W -> mid-frame -> bezel/glass front: 0.03 m2 x 8 W/m2K = 0.24 W/K -> dT 14.2 K.
Other 21.19 W -> thermal pads/pedestals and board spreading -> rear cover -> fins:
effective area 0.0661 m2 x 9 W/m2K = 0.595 W/K -> dT 35.6 K at L3, 24.5 K at L2.

| Node | L3 at 40 C ambient | L2 at 50 C ambient | Limit | Margin at rating |
|---|---|---|---|---|
| Rear cover | 75.6 C | 74.5 C | — | — |
| SoC Tj (2.0 W, 4.5 K/W) | 87.1 C | 86.0 C | 125 C | >= 38 K |
| DDR3L case (0.9 W) | 76.3 C | 75.3 C | 95 C | >= 18 K |
| STPMIC1 (0.7 W) | 82.4 C | 81.3 C | 125 C | >= 40 K |
| U_5V (2.2 W) | 80.2 C | 79.1 C | 125 C | >= 40 K |
| M.2 module FULL | 76.3 C | 75.2 C | module limit ⚠ verify | verify |
| Display back | 54.2 C | 64.2 C | 70 C | 5.8 K at L2 |

## Ambient-vs-power derating

| Ambient | <=18.0 W (L2) | <=24.6 W (L3) | Enforcement |
|---|---|---|---|
| -20 C | allowed | allowed | — |
| +40 C | allowed | allowed | — |
| +50 C | allowed | not allowed | A7 governor limits to L2 at 80/90 C thresholds |

Prototype chamber test: -20 C, +40 C (L3 script), +50 C (L2 script); thermocouples
on SoC case, DDR, PMIC, 5 V buck, display back, glass front; pass >=5 K margin.
