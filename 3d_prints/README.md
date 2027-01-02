# 3D printed parts

This page lists every file to print for one complete SleepyLoRa actuator on an **FDM (filament) printer**. It was prepared for the Anycubic Kobra S1 Combo with a 0.4 mm nozzle and PETG.

Printing in resin? Use the original STL files in this folder with the [resin printing instructions](3D%20Printing%20Instructions%20for%20SleepyLoRa%20Plantation%20Shutter%20Actuator.pdf).

## Result

**All 14 original parts can be printed on an FDM printer, but six need a modified file.** The original resin versions of those six are likely to bind or, for the USB cover, clip poorly.

This was checked digitally by measuring and slicing every part, and by checking the main moving parts together as an assembly. **Two fits have been tested on real prints: the gears turn smoothly by hand, and the full-length Body and Cover slide together.** The motor fit and the other parts are untested, so do the [test prints](FDM_Kobra_S1/README.md#test-prints-do-these-first) before the long ones.

## What to print for one actuator

![All the printed parts of one actuator, pulled apart and labelled](FDM_Kobra_S1/images/assembly-overview.png)

Print everything in this table. One full set takes about 6½ hours and 52 g of PETG.

| Part | Qty | File to print | Version | Rotate in slicer | Supports | Time |
|---|---|---|---|---|---|---|
| Body | 1 | [FDM_Kobra_S1/Body_FDM.stl](FDM_Kobra_S1/Body_FDM.stl) | Modified | None | Yes | 2 h 32 min |
| Cover | 1 | [Cover.stl](Cover.stl) | Original | Y +90° | Yes | 2 h 06 min |
| USB cover | 1 | [FDM_Kobra_S1/USB_cover_FDM.stl](FDM_Kobra_S1/USB_cover_FDM.stl) | Modified | None | No | 2 min |
| Actuator arm | 1 | **Choose one**, below | Modified | None | No | 35 min |
| Bearing | 1 | [FDM_Kobra_S1/Bearing_FDM.stl](FDM_Kobra_S1/Bearing_FDM.stl) | Modified | None | No | 1 min |
| Gear Cage | 1 | [FDM_Kobra_S1/Gear_Cage_FDM.stl](FDM_Kobra_S1/Gear_Cage_FDM.stl) | Modified | None | Yes | 39 min |
| Gear Carrier | 1 | [FDM_Kobra_S1/Gear_Carrier_edge_orientation.stl](FDM_Kobra_S1/Gear_Carrier_edge_orientation.stl) | Original shape, turned for printing | None | No | 10 min |
| 10-tooth gear A | 1 | [Spur gear 10 teeth A.stl](Spur%20gear%2010%20teeth%20A.stl) | Original | None | No | 3 min |
| 10-tooth gear B | 1 | [Spur gear 10 teeth B.stl](Spur%20gear%2010%20teeth%20B.stl) | Original | None | No | 3 min |
| 12-tooth gear | 1 | [Spur gear 12 teeth.stl](Spur%20gear%2012%20teeth.stl) | Original | None | No | 4 min |
| Clamp 1 | 1 | [Clamp 1.stl](Clamp%201.stl) | Original | X +90° | Yes | 12 min |
| Clamp Style | 1 | **Choose one**, below | Original | X +90° | See below | 6-7 min |

**Every part needs its own slicer settings.** Get them from the [settings table](FDM_Kobra_S1/README.md#settings-for-each-part) before slicing. The default settings will not work for the gears.

### Which way up

![Every part in its printing position on the bed](FDM_Kobra_S1/images/print-orientation.png)

### Choose one of each

| Choice | File to print | Notes |
|---|---|---|
| Actuator arm, left | [FDM_Kobra_S1/Actuator_Left_FDM.stl](FDM_Kobra_S1/Actuator_Left_FDM.stl) | Mounted to the **right** of the slats, arm out of the top |
| Actuator arm, right | [FDM_Kobra_S1/Actuator_Right_FDM.stl](FDM_Kobra_S1/Actuator_Right_FDM.stl) | Mounted to the **left** of the slats, unit upside down, arm out of the bottom |
| Clamp Style A | [Clamp Style A.stl](Clamp%20Style%20A.stl) | For a tilt strip with curved, double-scooped notches. Supports on |
| Clamp Style B | [Clamp Style B.stl](Clamp%20Style%20B.stl) | For a tilt strip with a straight edge. No supports |

**Clamp style:** the clamp grips the thin strip that runs up beside the slats and tilts them together, not the slats themselves. Pick the style that matches that strip, and measure it before printing:

| Style | Width inside the clamp | Thickness inside the clamp |
|---|---|---|
| A | 5.6 mm, measured at the deepest part of the notch | 2.2 mm |
| B | 5.6 mm | 3.0 mm |

The strip must be slightly smaller than these sizes. For Style A, the notch must also be at least 19 mm long. If your shutters have a different strip, neither style will fit as it is.

**Shutters with a tilt rod down the front** need the [slat clamp](Slat_clamp/README.md) instead of Clamp 1 and the Clamp Style. It also changes which arm to print, so read that guide first.

![Clamp Style A on a strip with curved notches, and Clamp Style B on a strip with a straight edge, each shown pulled apart, clamped on and cut through](FDM_Kobra_S1/images/clamp-styles.png)

The sizes come from the clamp models. Which strip each style suits is worked out from their shapes and the installation photo, not from the designer's instructions.

**Actuator arm:** left and right of the slats are as seen from inside the room. The left arm matches the installation photo in the [resin printing instructions](3D%20Printing%20Instructions%20for%20SleepyLoRa%20Plantation%20Shutter%20Actuator.pdf). The right arm's position is worked out from its shape, so check it against your shutter before mounting. **With the slat clamp, the arm choice is the other way round.** See [which version and which arm](Slat_clamp/README.md#which-version-and-which-arm).

### One gateway case for the whole house

The gateway is a separate Heltec board that stays plugged into USB. Its two-part case is in [Gateway/](Gateway/README.md) and takes about 50 minutes and 24 g of PETG. Open the design in Fusion and use *Save As Mesh* on each part. It has not been test-printed yet.

### For shutters with a front rod

The [slat clamp guide](Slat_clamp/README.md) covers the clamp, the rod test clips and their print settings. Each clamp takes about 1 h 34 min and 25 g of PETG, including a throwaway cylinder that lets its small pin cool. Use *Save As Mesh* in Fusion to get the files. Print one and try it before making the rest.

### Optional

- **Different Clamp 1:** [FDM_Kobra_S1/Clamp_1_M3_screw_option.stl](FDM_Kobra_S1/Clamp_1_M3_screw_option.stl) replaces the original Clamp 1 and uses an M3 x 10 screw instead of the plastic pin. It needs no rotation.
- **Spares:** print a few extra 10-tooth gears and bearings. They are small, quick to print and the most likely parts to need replacing.

## Do not print these on an FDM printer

These are the resin versions. Use the modified file instead.

| Resin file | Print this instead | Problem with the resin version |
|---|---|---|
| `Body.stl` | `FDM_Kobra_S1/Body_FDM.stl` | The Cover would probably bind |
| `Actuator Left.stl` | `FDM_Kobra_S1/Actuator_Left_FDM.stl` | No clearance on the steel dowels |
| `Actuator Right.stl` | `FDM_Kobra_S1/Actuator_Right_FDM.stl` | No clearance on the steel dowels |
| `Gear Cage.stl` | `FDM_Kobra_S1/Gear_Cage_FDM.stl` | No clearance in the Body, and the gears can jam |
| `bearing.stl` | `FDM_Kobra_S1/Bearing_FDM.stl` | Too tight on its pin and in the arm |
| `USB cover.stl` | `FDM_Kobra_S1/USB_cover_FDM.stl` | The clip barely catches |

`Gear Carrier.stl` is the right shape, but use the turned copy listed above. The files in `Chitubox_files/` are for resin printers only.

## Screws and pins for the printed parts

| Item | Qty | Where it goes | In the [parts list](../Electronics/BOM.CSV)? |
|---|---|---|---|
| M1 x 10 mm steel pin | 2 | 10-tooth gears | Yes |
| M2 x 20 mm steel dowel | 2 | Body, guiding the actuator arm | Yes |
| M2 x 16 mm countersunk screw | 2 | Motor. **Both are essential:** the motor holds the Gear Cage in place | Yes |
| M2 x 5 mm countersunk screw | 3 | Clamp Style to Clamp 1 | Yes |
| M2 x 10 mm pan-head screw and 5 mm washer | 1 | Through the pin on the original Clamp 1. The plastic pin alone is too weak | **No, buy separately** |

These two are the easiest to get wrong:

![Two M2 x 16 screws clamp the motor, which holds the Gear Cage down](FDM_Kobra_S1/images/motor-screws.png)

![Clamp 1 needs a metal screw through its plastic pin](FDM_Kobra_S1/images/clamp-pin.png)

If you print the optional Clamp 1, buy an M3 x 10 mm button-head screw instead of the M2 x 10. The parts list also includes screws that are not covered here.

## More detail

Check the [gotchas list](FDM_Kobra_S1/README.md#gotchas-at-a-glance) before you start. The pictures are computer renderings, not photos of printed parts.

The [FDM print guide](FDM_Kobra_S1/README.md) covers slicer settings, test prints, cleaning up, assembly, what was changed and the known limits.
