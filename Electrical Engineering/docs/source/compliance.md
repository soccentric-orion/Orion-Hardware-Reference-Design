# Orion rev-A Compliance and Protection

| Area | Requirement | Design consequence |
|---|---|---|
| Safety | IEC 61010-2-201 / IEC 62368-1, SELV/PELV only | metal rear cover, no hazardous voltages |
| EMC | IEC 61000-6-2 / -6-4 Class A, CISPR 32 Class A | metal enclosure, 2.0 mm board-to-wall gap |
| Surge | IEC 61000-4-5 ±0.5 kV line-to-line, ±1 kV line-to-earth | SMDJ33CA TVS + TPS26600 eFuse |
| ESD | IEC 61000-4-2 ±8 kV air / ±4 kV contact | TVS/ESD arrays on all external ports |
| Radio FULL | RED / FCC part 15 / ISED | module certifications (1DX, EM05-G) |
| Ingress | IP65 front, IP20 rear with ports mated or capped | panel gasket + dust caps |
| Climate | -20..+50 C (L2), +40 C at L3 24.6 W, -30..+70 C storage | thermal derating table |
| Materials | RoHS 3, REACH, WEEE | compliant BOM |

## Protection coordination table (EE 6.4)

| Step | Value | Margin / check |
|---|---|---|
| Operating input | 18–32 V DC | SELV/PELV |
| D_TVS SMDJ33CA (bidirectional) | standoff 33 V >= 32 V; breakdown 36.7-40.6 V | bidirectional blocks reverse supply |
| U_EF TPS26600 | OVP 34.5 V (±2 % = 33.8-35.2 V), ILIM 2.0 A | lowest OVP > 32 V |
| Hold-up caps | 3 x 470 uF 50 V | 50 V rated vs 35.2 V max: 14.8 V margin |
| U_5V / U_M2PWR VIN abs max | >= 36 V | margin >= 0.8 V after OVP at 35.2 V |
| Reverse polarity | -32 V | eFuse blocks; bidirectional TVS does not conduct |
| 24V_IO | F_IO 3 A fuse -> Q_IO reverse FET -> SMBJ28CA | separate from VIN_PROT |
