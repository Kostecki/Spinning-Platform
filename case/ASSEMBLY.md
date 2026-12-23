# Assembly

How the Spinning Platform V2 goes together. The printed parts and their print settings are in
[`stl/parts/README.md`](stl/parts/README.md). The case model is
[`fusion/spinning_platform_case.py`](fusion/spinning_platform_case.py).

The whole case is weighed, like a kitchen scale:

```
table → feet → FOOT PLATE → pillar → load cell → post → FLOOR PLATE → PCB/columns → SHELL
```

The shell, floor plate and PCB hang on the load cell, about 1 mm above the foot plate. Nothing
may touch between those two groups (apart from the overload stops under a heavy push), or the
scale reads wrong.

## Screws and inserts

| Qty | Screw | For |
|---|---|---|
| 2 | M4 × 20 pan head | floor plate post → load cell (M4 end) |
| 2 | M5 × 25 button head | foot plate pillar → load cell (M5 end) |
| 3 | M3 × 10 button head | floor plate + PCB → column inserts |
| 1 | M3 × 8 button head + M3 nut | H1 corner: floor plate + PCB, nut on top of the PCB |
| 4 | M3 × 4 button head | bearing bottom plate → top inserts (no longer than 5 mm) |
| 2 | M3 × 4 button head | motor ears → top (thread into the plastic) |
| 2 | M3 × 6 button head | HX711 → its posts (thread into the plastic) |
| 2 | M2 × 6 pan head + M2 nuts | USB-C board → back panel |

Plus 4 feet, at least 1.5 mm tall (rubber or printed TPU, about Ø12 × 2 mm), stuck near the
corners of the foot plate, clear of the two M5 screw pockets.

No countersunk screws in the floor and foot plates: the head pockets have flat bottoms.

Heat-set inserts (CNC Kitchen M3), in the shell:

| Insert | Qty | Where |
|---|---|---|
| M3 × 5.7 (long) | 3 | the open ends of the 3 tall columns inside the shell |
| M3 × 3 (short) | 4 | the 4 holes in the top face, for the bearing |

## Before you start

- Shell: inserts in (see above), collar ring glued into its seat in the top with CA glue.
- MT3608 boost module: remove the A/B solder bridges and check that it puts out 5.0 V before it
  goes on the board.
- Main board: solder everything. The XIAO, the ULN2003, the charger module and the boost module
  sit in sockets or headers.
- HX711 lead: cut a 5-pin JST-XH lead and solder 4 of its wires to the HX711 pads. Cut the 5th
  wire short.

  | J7 pin | Net | HX711 pad |
  |---|---|---|
  | 1 (square pad) | 3V3 | VCC |
  | 2 | GND | GND |
  | 3 | HX_DOUT | DAT |
  | 4 | HX_SCK | CLK |
  | 5 | not connected | (cut short) |

## Assembly

Work with the shell upside down on a towel: then every screw goes in from above.

1. **Inside the shell**
   - Motor: shaft through the hole in the top, ears against the top. 2× M3 × 4 into the pilot
     holes, snug but not forced.
   - HX711: onto its two posts, components facing the posts. 2× M3 × 6.
   - Pot: into the front wall from the inside, shoulder against the wall, nut on the outside.
2. **Load cell onto the floor plate**
   - The cell's M4 end goes on the post (the shorter block, on the floor plate).
   - The face with the arrow goes to the back (the edge with the notch), arrow pointing down.
     The front face is only 1.9 mm from the motor.
   - 2× M4 × 20 from underneath, tight. The wires now run toward the M5 end, over the
     rectangular opening.
3. **PCB onto the floor plate**
   - Board on the 4 standoffs, the post and the opening through its two cutouts.
   - H1 corner: M3 × 8 from under the floor plate, through the standoff and the PCB, nut on top.
4. **Wire up**
   - J6 MOTOR: the motor's 5-pin lead.
   - J4 POT SW: the pot's switch (2 wires, either way round).
   - J5 POT: the pot's outer legs to 3V3 and GND, the middle leg (wiper) to POT. Swap the outer
     legs if the speed goes the wrong way.
   - J7 HX711: the 5-pin lead from the HX711 (keyed).
5. **Floor plate into the shell**
   - Lower it in, cell first, notch to the back (the side with the USB-C opening).
   - 3× M3 × 10 through the standoffs and the PCB into the column inserts.
6. **Foot plate**
   - USB-C board into the back panel from the inside, 2× M2 × 6 with nuts behind the plate.
   - RGB LED: press-fit into its hole from behind, rim against the wall.
   - Wire J1 (USB-C, `+` and `−`) and J8 (LEDs: `+` to the LED's common anode, `R` and `G` to
     the red and green legs, blue unused). The wires go up through the notch in the floor plate.
   - Lower the foot plate into the shell's open bottom, pillar first. The pillar goes through the
     floor plate opening onto the cell's M5 end.
   - 2× M5 × 25 from the top (the foot plate's underside), tight.
   - Stick on the feet.
7. **Check the float**: stand it the right way up.
   - Only the feet touch the table.
   - There is a visible gap, about 1 mm, between the foot plate and the shell's skirt all round.
   - A light press on the top feels like a stiff spring, with no scraping. A hard press stops on
     the bumps after less than 1 mm.
8. **Bearing and platform**
   - Bearing bottom plate on the top, 4× M3 × 4 into the short inserts. Turn the bearing's top
     plate 45° to reach the screw holes.
   - Drop the platform on: its two pins go into the bearing's top plate, its hub onto the motor
     shaft. It lifts off for cleaning.

### Test fit without the PCB

Same steps, skipping 3 and 4 and the wiring in 6. Without the PCB the floor plate stack is
1.6 mm short, so tighten the column screws gently.

## Firmware and calibration

Upload `firmware/spinning-platform` (board: Seeeduino XIAO). On the SAMD21 an upload erases the
stored calibration, so calibrate after every upload.

Serial monitor at 115200, platform empty:

1. `t`: tare.
2. `m`: force run. This also stops the auto-zero from tracking the test weight.
3. Put a known weight on the platform.
4. `c <grams>`, for example `c 357`.
5. `m`: back to normal.

`s` prints noise statistics over the last 50 readings.
