# Orion rev-A Power Budget and Thermal Levels

| Power level | Internal dissipation | Ambient rating | Enforcement |
|---|---|---|---|
| L2 | <= 18.0 W | -20..+50 C | A7 thermal governor limits backlight to 60 % and USB-A port 2 off at TMP1075 >= 80 C |
| L3 | 24.6 W design maximum | -20..+40 C | every port at limit, LTE TX, backlight 100 % |
| Storage | — | -30..+70 C | — |

The design maximum is 30.09 W input at 24 V (1.25 A nominal; 1.67 A at 18 V) minus 5.50 W that leaves through USB-A = 24.59 W internal.
STPMIC1 total 3.5 W out at 85 % = 4.12 W from +5V; V3V3P 4.49 W at 90 % = 5.00 W;
backlight 3.0 W at 88 % = 3.41 W; USB-A 5.50 W; isolated comms 2.70 W;
audio + buzzer 1.45 W; encoder 1.50 W; LTE 3.75 W; DAC8760 0.60 W.
Hold-up 3 x 470 uF = 1410 uF: E = 0.372 J = 12.3 ms at 30.09 W.
