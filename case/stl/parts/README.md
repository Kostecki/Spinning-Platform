# Printed parts

Final parts, exported with `export_stl()` from `case/fusion/spinning_platform_case.py`.
PLA, 3–4 walls, 5+ top/bottom layers, 0.2 mm layers, no supports. The STLs are in model
orientation, so flip where noted.

| File | Print | Infill | Notes |
|---|---|---|---|
| `shell.stl` | flip: top on the bed | 20–25 % | After printing: 3× M3×5.7 inserts into the column ends, 4× M3×3 into the bearing holes in the top. |
| `collar-ring.stl` | flat | 100 % | Glue into the seat in the shell top with CA glue. |
| `platform.stl` | flip: top face on the bed | 20–25 % | |

Still to come (waiting for the load cell): `floor-plate.stl`, `foot-plate.stl` (40 %+ infill).
