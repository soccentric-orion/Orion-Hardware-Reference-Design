# Orion rev-A Enclosure Requirements

| ID | Requirement | Source | Verification |
|---|---|---|---|
| REQ-001 | Front bezel 204 x 150 x 6 mm, black anodise/powder, 196 x 142 x 3 mm cover glass | ME §1/4/5 | export fit check 8, drawings |
| REQ-002 | Rear cover body 185 x 119 mm, wall 2.5 mm, inner 180 x 114 mm | ME §4, YAML | fit check 4 |
| REQ-003 | Board edge to inner wall 2.0 mm on all four sides | YAML board_edge_to_wall | fit check 4 |
| REQ-004 | Mid-frame 1.5 mm sheet at Z 8.5, 6 standoffs PEM SO-M3-5, 5 mm PCB gap | ME §4/5 | fit check 2/6 |
| REQ-005 | Terminal/edge/service windows from YAML cutouts, clearance 0.30 per side, min web 1.5 mm | ME §6, YAML | fit check 5 |
| REQ-006 | Five thermal pedestals with 30 % pad compression 20-40 % | ME §6/8, YAML | fit check 6 |
| REQ-007 | Service door 54 x 46 plate, cards travel along -X >= 4 mm free, bosses clear | YAML, ME §6 | fit check 9 |
| REQ-008 | Light pipes D2.0 in D2.1 holes, pitch >= 4.0, web >= 1.5 | YAML | fit check 5 |
| REQ-009 | SW_RST/SW_REC pin access O2.5 x 5.5, travel >= 0.2 | YAML access | fit check 10 |
| REQ-010 | IP65 front gasket compression 25-35 % at panel 1-6 mm; IP20 rear with caps/plugs | ME §3/6 | fit check 7/11 |
| REQ-011 | Panel cut-out 187 x 121 +1/0, corner R <= 3, body passes >= 1 per side, lip >= 6 | YAML/ME §6 | fit check 8 |
| REQ-012 | Left-wall 3 x D6.5 bulkhead holes, web >= 1.5 | YAML | fit check 3/5 |
| REQ-013 | Rear fins, label recess 80 x 40, speaker pocket D28 x 4 + grille, rear inner Z 36.6, depth 47.1 | ME §4/5 | model/exports |
| REQ-014 | Thermal rating -20..+50 C at L2 18 W, +40 C at L3 24.6 W | EE 6.2, ME 8 | docs/enclosure/thermal.md |
