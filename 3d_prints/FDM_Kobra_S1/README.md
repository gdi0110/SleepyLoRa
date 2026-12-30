# Printing SleepyLoRa on an FDM printer (Anycubic Kobra S1)

The original parts were designed for resin (SLA) printing. This folder has FDM versions of the parts that needed changes, plus settings for every part.

**Status: checked digitally, not yet printed.** Each part was measured and sliced with OrcaSlicer 2.5.5 (Kobra S1, 0.4 mm nozzle, PETG), and the main moving parts were checked together as an assembly. Real fit depends on your filament and calibration, so do the test prints first.

## Before you start

- **Material:** PETG, dried. Print the Body and Cover from the same spool. A light colour stays cooler in the sun.
- **Plate:** choose *Textured PEI Plate* in the slicer (70 °C). OrcaSlicer may default to the Cool Plate.
- **Don't scale the parts**, and use only the XY compensation listed below. Some clearances are already in the models.

## Test prints (do these first)

1. **One 10-tooth gear.** Measure across the teeth. The model is 7.2 mm and the settings aim for about 7.1 mm. If it measures over about 7.25 mm, reduce flow or recalibrate before continuing.
2. **Both 10-tooth gears, the 12-tooth gear, Gear Carrier and Gear Cage** (about 1 hour). Fit them together with the pins. The gears should turn freely and the carrier should swing both ways by hand.
3. **A 20-30 mm slice of the Body and the Cover**, cut in the slicer around the middle of their length and printed upright. They should slide together without force.
4. **A 25 mm slice of an Actuator arm.** A 2 mm steel dowel should slide along its edge grooves.

## Settings for each part

Files marked **FDM** are in this folder and already turned the right way up. The others are the original files in `3d_prints/`; rotate them as shown.

| Part | File | Rotate | Layer | Walls | XY contour / hole comp. (mm) | Supports | Brim | Time, filament |
|---|---|---|---|---|---|---|---|---|
| Body | **FDM** `Body_FDM.stl` | none | 0.20 | Arachne, 2, 100% infill | -0.05 / 0 | Tree, build plate only | 5 mm | 2 h 32 min, 19 g |
| Cover | `Cover.stl` | Y +90° | 0.20 | Arachne, 2 | -0.05 / 0 | Tree, build plate only | 5 mm | 2 h 06 min, 15 g |
| USB cover | **FDM** `USB_cover_FDM.stl` | none | 0.12 | Classic | 0 / 0 | None | - | 2 min, 0.2 g |
| Actuator Left | **FDM** `Actuator_Left_FDM.stl` | none | 0.12 | Arachne, 4, 40% infill | 0 / 0 | None | - | 35 min, 12 g |
| Actuator Right | **FDM** `Actuator_Right_FDM.stl` | none | 0.12 | Arachne, 4, 40% infill | 0 / 0 | None | - | 34 min, 11 g |
| Bearing | **FDM** `Bearing_FDM.stl` | none | 0.12 | Classic, outer wall 0.36 mm | 0 / 0 | None | 3 mm | 1 min, 0.1 g |
| Gear Cage | **FDM** `Gear_Cage_FDM.stl` | none | 0.12 | Classic | -0.05 / +0.05 | Tree | - | 39 min, 3 g |
| Gear Carrier | **FDM** `Gear_Carrier_edge_orientation.stl` (same shape, turned) | none | 0.12 | Classic | 0 / 0 | None | 3 mm | 10 min, 0.7 g |
| Spur gear 10 teeth A and B | original files (identical) | none | 0.12 | Classic, outer wall 0.36 mm | -0.05 / 0 | None | 3 mm | 3 min each, 0.2 g |
| Spur gear 12 teeth | original file | none | 0.12 | Classic, outer wall 0.36 mm | -0.05 / +0.05 | None | 3 mm | 4 min, 0.3 g |
| Clamp 1 | `Clamp 1.stl` | X +90° | 0.12 | 4, 100% infill | 0 / 0 | Tree | - | 12 min, 2 g |
| Clamp Style A | `Clamp Style A.stl` | X +90° | 0.12 | 4, 100% infill | 0 / 0 | Tree | - | 7 min, 0.9 g |
| Clamp Style B | `Clamp Style B.stl` | X +90° | 0.12 | 4, 100% infill | 0 / 0 | None | - | 6 min, 0.7 g |

- You need one Actuator (left or right) and one Clamp Style (A or B) per unit.
- **The 0.36 mm outer wall matters for the gears.** At the default 0.42 mm, the 10-tooth gear's teeth print as separate islands.
- Print small parts in groups of four or more so each layer can cool. Print spare 10-tooth gears and bearings.
- **Cover seam:** paint it onto an outside face, away from the sliding rails.

## Cleaning up

- **Gear Cage and Body:** remove all support, especially under the cage roof and in the Body slot where the cage sits.
- **Body and Cover:** scrape off every trace of brim. The Cover slides over that edge.
- **10-tooth gears and Gear Carrier:** clear the pin holes with a 1.0 or 1.1 mm drill. Gears must spin freely on the pins. Clear the carrier's centre hole to 3.1 mm and smooth its curved edges.
- **Bearing:** on the printed Clamp 1 pin, ream it to 3.3 mm if it doesn't spin freely.
- **Clamps:** clear the Clamp 1 screw holes to 1.6 mm and the Style A/B holes to 2.3 mm. File the support side of Clamp 1 flat where the Style plate seats.

## Assembly points that matter

- **Fit both M2 x 16 motor screws and tighten until the motor can't move.** The motor holds the Gear Cage down. If the cage can lift, the gears can lose contact with the arm. If the motor still rocks, add a strip of tape beside it.
- **Don't rely on the bare plastic pin on Clamp 1.** Use one of these:
  - *Original Clamp 1:* drill the first 6 mm of the pin hole to 2.0 mm, then fit an M2 x 10 pan-head screw with a 5 mm washer from the pin side.
  - *`Clamp_1_M3_screw_option.stl`:* replaces the pin with an M3 x 10 button-head screw. Rotation: none. Other settings as Clamp 1. Stop turning at first firm contact.
  - Either screw head sticks out further than the original pin (about 1.6 mm further for M3). Check there is room at your shutter.
- **Use M2 x 5 screws for the Style plates.** M2 x 6 would end only about 0.15 mm from the moving arm.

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

## Known limits

- **Gear fit needs a well-calibrated printer.** If each surface prints about 0.09 mm or more oversize, the gears jam inside the cage.
- **A hard motor stall may break the 10-tooth gears.** Estimated tooth stress is at or above the strength of PETG, based on an assumed motor torque.
- **Not tested on a real print:** wear, friction, clip life, long-term heat, and whether the hand-operation (disengage) action feels right.
- **PLA or PLA+** is fine for a quick fit check but may soften and creep beside sunny glass. **ASA** handles the most heat but warps more easily.
