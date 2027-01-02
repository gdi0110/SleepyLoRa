# Printing SleepyLoRa on an FDM printer (Anycubic Kobra S1)

The original parts were designed for resin (SLA) printing. This folder has FDM versions of the parts that needed changes, plus settings for every part.

**Status: two fits have been tested by hand on real prints. The gears turn smoothly, and the full-length Body and Cover slide together. The fit on the real motor and the other parts are not tested yet.** The settings for the gears, Body and Cover come from those prints (Kobra S1, 0.4 mm nozzle, Kingroon PETG Matte). Everything else was only measured, sliced and checked as an assembly on a computer. Real fit depends on your filament and calibration, so do the test prints first.

The pictures are computer renderings made from the part files and the sliced print files, not photos of printed parts. Orange means a part was modified for FDM; blue means its original shape. Neighbouring parts shown only for context are grey.

## Gotchas at a glance

| Watch out for | What goes wrong | See |
|---|---|---|
| Layer time set too short in the filament preset | Gear teeth print incomplete | [Layer time](#layer-time) |
| A tall part with a tiny top, such as the slat clamp's pin, printed alone | The top stays soft and melts out of shape | [Small tops](#small-tops) |
| Default wall width on the gears | Teeth print barely attached | [Gear walls](#gear-walls) |
| Clamp plates printed upright | They are weaker at the thin neck | [Clamp plates](#clamp-plates) |
| Support left in the Gear Cage or Body | The gears rub, or the cage won't seat | [Cleaning up](#cleaning-up) |
| Loose or missing motor screws | The gears can lose contact with the arm | [Motor screws](#motor-screws) |
| Bare plastic pin on Clamp 1 | The pin can snap | [Clamp 1 pin](#clamp-1-pin) |
| M2 x 6 screws in the clamp | They almost touch the moving arm | [Clamp screws](#clamp-screws) |

## Before you start

- **Material:** PETG, dried. Print the Body and Cover from the same spool. A light colour stays cooler in the sun.
- **Plate:** choose *Textured PEI Plate* in the slicer (70 °C). OrcaSlicer may default to the Cool Plate. The test gears were printed on a *Supertack Plate* at 60 °C, which also worked.
- **Layer time:** set it to 12 seconds in the filament preset. See [Layer time](#layer-time).
- **Hole compensation:** if you have calibrated this for your printer, use your own value instead of the one in the table.
- **Don't scale the parts.** Some clearances are already in the models. Adjust gear size only with XY contour compensation, as described in [Gear size](#gear-size).

## Test prints (do these first)

1. **Six 10-tooth gears on one plate** (about 20 minutes). Don't print one alone, because its layers won't have time to cool. Check that every gear has 10 complete teeth, then measure two of them as described in [Gear size](#gear-size).
2. **The 12-tooth gear, Gear Carrier and Gear Cage** (about 50 minutes on one plate). Fit them together with two of the 10-tooth gears. The gears should turn freely and the carrier should swing both ways by hand. No pins or motor yet? See [Testing without the hardware](#testing-without-the-hardware).
3. **A 30 mm slice of the Body and the Cover** (about 40 minutes on one plate). They should slide together smoothly with slight play. See [Body and Cover test slices](#body-and-cover-test-slices).
4. **A 25 mm slice of an Actuator arm.** A 2 mm steel dowel should slide along its edge grooves.

### Gear size

Measure halfway up the gear, because the ends are tapered. Point two opposite tips at the caliper jaws, close the jaws until they just touch, and turn the gear slightly to find the **largest** reading.

![Two ways to hold the 10-tooth gear in calipers. Tip to opposite tip gives the largest, correct reading: 6.9 to 7.2 mm is good. Resting on two teeth each side reads about 0.3 mm too small](images/measure-test-gear.png)

Don't measure the height by mistake. It is 6.75 mm, close enough to be confusing.

| Tip to tip | What to do |
|---|---|
| Under 6.9 mm | Raise XY contour compensation by 0.05 mm |
| 6.9 to 7.2 mm | Good, continue |
| Over 7.2 mm | Lower XY contour compensation by 0.05 mm |

Each 0.05 mm step changes the size by about 0.1 mm. The model is 7.2 mm, but the sharp tips print rounded, so expect a little less. On the test printer:

| XY contour compensation | Tip to tip |
|---|---|
| -0.05 mm | about 6.7 mm (estimated from a photo) |
| 0 | 6.8 mm |
| **+0.05 mm** | **6.9 mm (used)** |

Use the same value for the 12-tooth gear. Don't go higher than you need, because it also thickens the teeth and they can bind.

### Testing without the hardware

- **Pins:** use straightened paperclip wire, 0.9 to 1.05 mm thick, or a 1 mm drill bit.
- **Motor shaft:** use a 2.5 mm hex key in the 12-tooth gear. It may slip, because it is smaller than the hole. Pack the hole with a little paper.

Turn the key slowly both ways. The gears should turn smoothly, without clicks or tight spots. This doesn't test the fit on the motor shaft or the strength of the teeth.

### Body and Cover test slices

Rotate the parts as shown in the [settings table](#settings-for-each-part), then cut them in the slicer:

- **Body:** keep the piece from 25.5 to 55.5 mm above the plate. Higher up, the slot splits the Body into two loose halves.
- **Cover:** keep any 30 mm piece from the middle, for example 65 to 95 mm.

Use the same settings as the full parts, but turn supports off. Scrape off the brim, including inside the small channels, before you try the fit.

![The 30 mm test slices as printed, lined up with the Body turned upside down, and slid together, with close-ups of the two rail corners](images/cover-test-fit.png)

The Cover slides on lengthwise and doesn't snap on from the front. Turn the Body upside down from how it printed, or the rails won't line up. Start both corners together and keep the Cover square.

| How it feels | What to do |
|---|---|
| Smooth, slight play, and the hooks hold when you pull the Cover sideways | Good, print the full parts |
| Loose, or a hook pops out | Raise the Cover's XY contour compensation to 0 |
| Tight | Check for leftover brim first, then lower the Cover's XY contour compensation to -0.10 |

On the test printer, slices printed at -0.05 on both parts slid smoothly with slight play. The full-length parts, printed with the same settings, also slid together. The drawing shows the 0.20 mm gap in the models; -0.05 on both parts makes it about 0.30 mm.

## Settings for each part

[See which way up every part goes](images/print-orientation.png).

Files marked **FDM** are in this folder and already turned the right way up. The others are the original files in `3d_prints/`; rotate them as shown.

| Part | File | Rotate | Layer | Walls | XY contour / hole comp. (mm) | Supports | Brim | Time, filament |
|---|---|---|---|---|---|---|---|---|
| Body | **FDM** `Body_FDM.stl` | none | 0.20 | Arachne, 2, 100% infill | **-0.05** / 0.09 | Tree, build plate only | 5 mm | 2 h 32 min, 19 g |
| Cover | `Cover.stl` | Y +90° | 0.20 | Arachne, 2 | **-0.05** / 0.09 | Tree, build plate only | 5 mm | 2 h 06 min, 15 g |
| USB cover | **FDM** `USB_cover_FDM.stl` | none | 0.12 | Classic | 0 / 0 | None | - | 2 min, 0.2 g |
| Actuator Left | **FDM** `Actuator_Left_FDM.stl` | none | 0.12 | Arachne, 4, 40% infill | 0 / 0 | None | - | 35 min, 12 g |
| Actuator Right | **FDM** `Actuator_Right_FDM.stl` | none | 0.12 | Arachne, 4, 40% infill | 0 / 0 | None | - | 34 min, 11 g |
| Bearing | **FDM** `Bearing_FDM.stl` | none | 0.12 | Classic, outer wall 0.36 mm | 0 / 0 | None | 3 mm | 1 min, 0.1 g |
| Gear Cage | **FDM** `Gear_Cage_FDM.stl` | none | 0.12 | Classic | -0.05 / 0.09 | Tree | - | 39 min, 3 g |
| Gear Carrier | **FDM** `Gear_Carrier_edge_orientation.stl` (same shape, turned) | none | 0.12 | Classic | 0 / 0.09 | None | 3 mm | 10 min, 0.7 g |
| Spur gear 10 teeth A and B | original files (identical) | none | 0.12 | Classic, outer wall 0.36 mm | **+0.05** / 0.09 | None | 3 mm | 3 min each, 0.2 g |
| Spur gear 12 teeth | original file | none | 0.12 | Classic, outer wall 0.36 mm | **+0.05** / 0.09 | None | 3 mm | 4 min, 0.3 g |
| Clamp 1 | `Clamp 1.stl` | X +90° | 0.12 | 4, 100% infill | 0 / 0 | Tree | - | 12 min, 2 g |
| Clamp Style A | `Clamp Style A.stl` | X +90° | 0.12 | 4, 100% infill | 0 / 0 | Tree | - | 7 min, 0.9 g |
| Clamp Style B | `Clamp Style B.stl` | X +90° | 0.12 | 4, 100% infill | 0 / 0 | None | - | 6 min, 0.7 g |

- **Hole compensation of 0.09** is the calibrated value for the test printer. Parts with a hole value of 0 in the table have not been printed yet.
- **Body and Cover on one plate:** about 3 h 10 min and 33 g with the 12-second layer time.
- You need one Actuator (left or right) and one Clamp Style (A or B) per unit.
- **Brim:** set *Brim type* to *Outer brim only*, with the width in the table. An inner brim would block the pin holes and bores. Where the table shows "-", choose *No-brim*, not *Auto*.
- **First layer for the gears:** 0.12 mm high, at 20 mm/s (infill 30 mm/s). Each 10-tooth gear stands on a circle less than 4 mm wide.
- Print small parts in groups of six or so, or on one plate with bigger parts, so each layer can cool. Print spare 10-tooth gears and bearings.
- **Cover seam:** paint it onto an outside face, away from the sliding rails.

### Layer time

In the filament preset, open *Cooling* and set the *Layer time* under *Max fan speed threshold* to **12 seconds**. Keep *Slow printing down for better layer cooling* on.

Some PETG presets use a much shorter time. With 1 second, the gear teeth were drawn at about 130 mm/s and some did not print fully. After slicing, set the preview colours to *Speed*: the gear walls should show roughly 30 to 50 mm/s, not over 100.

### Small tops

The 12-second layer time can't help when the last layers are tiny, because the printer is already at its slowest allowed speed. Print something just as tall beside the part, such as a cylinder, so the nozzle moves away between layers. The [slat clamp guide](../Slat_clamp/README.md#print-a-cylinder-next-to-the-clamp) shows how.

### Gear walls

Set the outer wall to 0.36 mm for the gears. At the default 0.42 mm, each tooth of the 10-tooth gear prints as its own loop, barely joined to the hub.

![One gear layer sliced two ways. At 0.42 mm every tooth is a separate loop; at 0.36 mm one outline runs around all the teeth](images/gear-wall-width.png)

### Clamp plates

Print Clamp Styles A and B flat, not upright. Upright, the load pulls the layers apart at the thin neck.

![Clamp Style A from the side, printed upright with layers across the thin neck, and printed flat with layers along the plate](images/clamp-layer-direction.png)

## Cleaning up

![Gear Cage and Body with the support material in green](images/supports-to-remove.png)

- **Gear Cage and Body:** remove all support, especially under the cage roof and in the Body slot where the cage sits.
- **Body and Cover:** scrape off every trace of brim, and clear the support out of the Cover's USB opening. On the Body, clean the edge of the wide wall about 8 mm up, where a support ends. The Cover slides over that edge.
- **Gears:** pick out any fine strings between the teeth.
- **10-tooth gears and Gear Carrier:** clear the pin holes with a 1.0 or 1.1 mm drill bit, turned by hand. Gears must spin freely on the pins. Clear the carrier's centre hole to 3.1 mm and smooth its curved edges.
- **Bearing:** on the printed Clamp 1 pin, ream it to 3.3 mm if it doesn't spin freely.
- **Clamps:** clear the Clamp 1 screw holes to 1.6 mm and the Style A/B holes to 2.3 mm. File the support side of Clamp 1 flat where the Style plate seats.

## Assembly points that matter

### Motor screws

**Fit both M2 x 16 screws and tighten until the motor can't move.** The motor holds the Gear Cage down. If the cage can lift, the gears can lose contact with the arm. If the motor still rocks, add a strip of tape beside it.

![Motor sitting in the Gear Cage, with two screws through the Body prongs that clamp it](images/motor-screws.png)

### Clamp 1 pin

**Don't rely on the bare plastic pin.** Use one of these:

- *Original Clamp 1:* drill the first 6 mm of the pin hole to 2.0 mm, then fit an M2 x 10 pan-head screw with a 5 mm washer from the pin side.
- *`Clamp_1_M3_screw_option.stl`:* replaces the pin with an M3 x 10 button-head screw. Rotation: none. Other settings as Clamp 1. Stop turning at first firm contact.

Either screw head sticks out further than the original pin (about 1.6 mm further for M3). Check there is room at your shutter.

![Clamp 1 cut through the pin: bare plastic pin, original part with an M2 screw, and the optional M3 version](images/clamp-pin.png)

### Clamp screws

**Use M2 x 5 screws for the Style plates.** M2 x 6 would end only about 0.15 mm from the moving arm.

![An M2 x 6 screw ends almost touching the moving arm; an M2 x 5 screw stays about 1.1 mm clear](images/clamp-screw-length.png)

## What changed from the resin parts

| File | Change | Why |
|---|---|---|
| Body | Rail faces next to the Cover trimmed, for 0.20 mm clearance (was 0.10-0.15) | The Cover would probably bind |
| Actuator Left, Right | Dowel grooves widened by 0.20 mm all round; rack teeth set 0.15 mm deeper | No clearance on the steel dowels; gear tips nearly touched the rack |
| Gear Cage | Sides and shoulder trimmed; V-shaped stop cut back; last inner tooth trimmed on each side | No clearance in the Body; carrier could jam; a gear could hit the last tooth |
| Bearing | Bore 3.25 mm (was 3.10), outside 4.60 mm (was 4.90) | Too tight on the pin and in the arm slot |
| USB cover | Hooks 0.10 mm larger | The clip barely caught |
| Clamp 1 M3 option | Pin replaced by a screw hole with a stop | Printed pin is weak across its layers |

The Cover, gears, Gear Carrier and Clamp Styles keep their original shape.

### Cover and Body

![Cross-section of the sliding rail: the resin Body leaves 0.10 mm at the tightest point, the FDM Body leaves 0.20 mm](images/cover-rail-clearance.png)

### Actuator arm and steel dowel

![Cross-section of the dowel groove: the resin arm touches the dowel, the FDM arm leaves a 0.20 mm gap](images/dowel-clearance.png)

### Gear Cage

![Gear Cage seen from above with the removed material in red: the V-shaped stop, the last inner tooth on each side, and the outer sides](images/gear-cage-changes.png)

## Known limits

- **Gear fit needs a well-calibrated printer.** If each surface prints about 0.09 mm or more oversize, the gears jam inside the cage.
- **A hard motor stall may break the 10-tooth gears.** Estimated tooth stress is at or above the strength of PETG, based on an assumed motor torque.
- **12-tooth gear on the motor shaft: not tested yet.** If it is loose on the real shaft, reprint it with a smaller hole compensation.
- **Not tested on a real print:** wear, friction, clip life, long-term heat, and whether the hand-operation (disengage) action feels right.
- **PLA or PLA+** is fine for a quick fit check but may soften and creep beside sunny glass. **ASA** handles the most heat but warps more easily.
