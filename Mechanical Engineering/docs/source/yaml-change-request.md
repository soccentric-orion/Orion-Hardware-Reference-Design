# Orion rev-A YAML Change Request

No geometry change is required for rev-A. Observations for rev-B:
- Define explicit `fins` block (count, pitch, x/y bounds) in interface.yaml; current ME text says 30 fins at 6 mm pitch over 160 mm, which cannot both hold exactly (deviation DEV-03).
- Add `bezel_window_w/h` and `gasket_groove` fields so the ME does not have to infer the glass rebate from bezel/glass outlines.
- Add explicit `panel_clamp_positions` and `speaker` block (currently ME section 5.1 only gives board x/y).
