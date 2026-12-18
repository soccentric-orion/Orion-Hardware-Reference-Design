# Verification

- ERC: 0 violations
- DRC: 0 violations, 86 unconnected, 0 parity errors

## Enclosure fit check: 11/11 pass

- [PASS] 1 no interference, board inside cavity, pedestal gaps, FPC connectors in slot (interference=[], pedestal=[], slot=True, bottom=True)
- [PASS] 2 board on 6 standoffs (contact <= 0.05 mm), display FPC route/bend (max gap 0.020 mm, standoffs 6, fpc=True)
- [PASS] 3 every connector/LED/button/bulkhead has window/hole/pipe; transform sample (verified=20, NOT VERIFIED=0 [])
- [PASS] 4 board-edge-to-inner-wall equals YAML 2.0 +/-0.1 on all four sides (gaps X 2.00/2.00, Y 2.00/2.00)
- [PASS] 5 openings match YAML, clearance rule, webs >= min_web, light pipe holes (min web 1.60 mm, bulkhead min 2.50 mm, [])
- [PASS] 6 pedestal heights/compression 20-40 %, clear of mid-frame, no unlisted parts (compressions ['30%', '30%', '30%', '30%', '30%'], [])
- [PASS] 7 gasket compression 25-35 % at panel 1-6 mm with clamps at torque (compression 26.7 %, panel range 1.0-6.0 mm)
- [PASS] 8 body passes cut-out >=1.0 per side; bezel lip overlap >=6 mm worst case (body clear 1.0/1.0, lip 8.0/14.0 mm)
- [PASS] 9 service door card travel/finger access, plate covers, bosses clear ([])
- [PASS] 10 pin access O2.0 x 5.5 reaches SW_RST/SW_REC; travel >=0.2 (depth 5.5 mm, [])
- [PASS] 11 IP20 with plugs/dust caps; large openings reported (caps required) (empty openings >12.5 mm: J_ETH1, J_ETH2, J_USBA, J_SVC; caps/plugs fitted)
