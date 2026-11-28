# Test prints

Small sections cut from the case model (`case/fusion/spinning_platform_case.py`,
`export_test_stl()`), to check fits before printing whole parts.

Print them with exactly the settings planned for the real parts (PLA, 0.2 mm layers, 3–4 walls,
5+ top/bottom layers, 20–25 % infill, same printer and filament), or the fits don't carry over.
No supports, no brim needed.
The STLs are in model orientation, so flip where noted.

| File | Looks like | Print | Test | Pass if |
|---|---|---|---|---|
| `test-usb-plate.stl` | 42 × 12 mm block, a 10.6 mm tall plate with a rectangular recess and a round hole | as is, bottom on the bed | USB-C board + 2× M2 screws and nuts; flat-top LED pressed in from behind | board sits flush in the recess, screws go through; LED is snug and its rim stops on the back of the wall |
| `test-usb-notch.stl` | thin 50 × 15.5 mm wall strip with a wide notch | lay it flat on its face | slide the USB plate test into the notch | about 1 mm gap above the plate, about 0.5 mm each side, no rubbing |
| `test-pot-wall.stl` | 28 × 25 mm wall with a 7 mm hole and a round boss on one side | lay it flat, boss facing up | pot from the boss side, nut on the other | shoulder sits flat on the boss, nut gets full grip (the real hole prints horizontally and may be a touch tighter at the top) |
| `test-motor-top.stl` | 46 × 36 × 4 mm plate with a big centre hole, a shallow round recess and 2 small holes | flip: recess side on the bed | motor ears to the plate with 2× M3 from the other side; collar ring into the recess | boss drops into the centre hole, ears sit flat, M3 bites in the pilots; ring fits the recess snugly (don't glue the test) |
| `test-column-insert.stl` | 7.2 mm round post, 10.4 mm tall | flip: insert hole up | press in an M3×5.7 insert, then an M3 screw | insert goes in straight without splitting the post, screw holds |
| `test-bearing-insert.stl` | 12 × 12 × 5 mm block with a hole on one face | flip: hole down, top face on the bed | press in an M3×3 insert, then screw a corner of the bearing's bottom plate to it with an M3×4 | insert sits flush, no bulge or hole on the underside, screw holds the plate |
| `test-hub.stl` | 18 × 18 mm square with a 12.8 mm tall round post and a D-shaped hole | flip: square face on the bed | push onto the motor shaft | slides on without force and without wobble, doesn't slip when turned |
| `test-drive-pin.stl` | 13 × 12 mm slab with one short round pin | flip: slab face on the bed | drop the pin into one of the bearing top plate's 4 mm holes | pin drops in without force, little play |
| `collar-ring.stl` | ring, 18 mm outside, 3 mm tall | flat | used with `test-motor-top` | (final part, can be reused) |

Not tested here (dimensions still to come): load-cell post and pillar.
The bearing screw positions and drive-pin positions can't be checked with these pieces; they come from the measured 66 mm hole pitch.
