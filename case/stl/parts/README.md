# Printed parts

Final parts, exported with `export_stl()` from `case/fusion/spinning_platform_case.py`.
PLA, 3–4 walls, 5+ top/bottom layers, 0.2 mm layers, no supports. The STLs are in model
orientation, so flip where noted.

| File | Print | Infill | Notes |
|---|---|---|---|
| `shell.stl` | flip: top on the bed | 20–25 % | After printing: 3× M3×5.7 inserts into the column ends, 4× M3×3 into the bearing holes in the top. |
| `collar-ring.stl` | flat | 100 % | Glue into the seat in the shell top with CA glue. |
| `platform.stl` | flip: top face on the bed | 20–25 % | |
| `floor-plate.stl` | as modelled, bottom on the bed | 40 %+ | Cell post: 2× M4×20 pan head from underneath into the cell's fixed end (its M4 holes). |
| `foot-plate.stl` | as modelled, bottom on the bed | 40 %+ | Pillar: 2× M5×25 button head from underneath into the cell's free end (its M5 holes, the end the wires run toward). |

The screw-head pockets are 3 mm deep with flat bottoms, so use button head (ISO 7380) or pan head, not
socket cap or countersunk. An M4 pan head (3.1 mm) sits 0.1 mm proud, which the 1 mm float gap allows; an M5
pan head would need feet taller than 1.5 mm.

Assembly steps: [`../../ASSEMBLY.md`](../../ASSEMBLY.md).

Load cell: the face with the arrow and the wires goes to the back (the USB-C side), arrow pointing
down; the wires then run toward the end with the HX711. The front face is only 1.9 mm from the motor.
