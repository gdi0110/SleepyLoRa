# Slat clamp for shutters with a front rod

The original Clamp Styles A and B grip a thin strip beside the slats. This guide is for shutters that have **no side strip, but a wooden tilt rod down the front**. It covers two parts:

- **Slat clamp:** holds one slat near its end and connects it to the actuator arm.
- **Joining bar:** links the upper and lower tilt rods, so one actuator moves a whole panel. So far only its test clips are designed.

![The upper jaw, lower jaw, slat, screws and bearing pulled apart](images/clamp-parts.png)

## Status

| Part | Status |
|---|---|
| Slat gauges | Printed. **Clip 1**, with one notch, fits the slats best |
| Closing test with clip 1 on a slat | Done. The slats still close well, and a gap of about 3 mm still blocks the light |
| Slat clamp | Designed and checked on a computer. **Print one and try it before making the rest** |
| Rod test clips | Designed and checked on a computer, not tested yet |
| Joining bar | Not designed yet. It depends on the rod clip test |

Strength, movement and travel figures on this page are calculated, not measured on a real unit.

## The shutters it was designed for

Check your own shutters against these sizes. The clamp is shaped to this slat, so a different slat needs a changed design.

| Measurement | Size |
|---|---|
| Slat width | 88.9 mm (3.5 in) |
| Slat thickness, just behind the rounded front edge | 6.9 mm |
| Slat thickness, 10 mm back / 20 mm back | 8.5 mm / 10.1 mm |
| Slat spacing | 76 mm |
| Gap between closed slats, without a clamp | varies, 0 to about 3.5 mm |
| Front edge of a level slat to the front of the frame | 29.6 mm |
| Flat front of the upright | 45 mm wide |
| Gap between the slat's end and the frame | about 1 mm |
| Tilt rod | 14.4 mm wide, 10.3 mm deep |
| Space behind the rod, slats closed | one bank card, about 0.8 mm |
| Between the two rods' ends | 121 mm with slats level, 125.5 mm closed |
| Closed rod, front face to the front of the middle rail | 10.6 mm |

Each hinged panel has a middle rail and two sections of six slats, each with its own rod. Both sections may move together, so the plan is one actuator per panel.

## How the clamp works

![Side view of two closed slats, with the clamp between them](images/clamp-closed.png)

- **It closes one way only,** with the front edge of the slats going up.
- **Its upper jaw sets the closed gap.** The jaw is 2.5 mm thick, so the slats can close to about 2.6 mm, plus any tape thicker than 0.1 mm. They can no longer close to 0. Expect about 3 mm in use.
- **Don't fit it to the top slat of a section.** It needs a slat above it to close against.
- **The screw heads don't touch the next slat.** The flat jaw makes contact first.

### Which version and which arm

Left and right are as seen from inside the room. Mount the actuator on the front of the upright that is **away from the hinges**.

| Panel hinged on | Actuator on | Clamp | Actuator arm | Arm's loop points |
|---|---|---|---|---|
| Left | Right upright | RIGHT | **Right** | Up |
| Right | Left upright | LEFT | **Left** | Down |

**This is the opposite of the arm choice for Clamp Styles A and B.** With this clamp, the usual arm would stall before the slats are fully closed. The pairing comes from a simulation, so don't print the arms until one clamp has been tried on the shutter.

For six panels, four on one wall (two hinged left, two hinged right) and two on another (hinged at the outer sides), that makes **three RIGHT and three LEFT** sets.

## Get the files from Fusion

These designs are kept in Fusion, not as STL files in this folder.

1. Open the design in Fusion.
2. In the browser on the left, right-click the item in the table and choose *Save As Mesh*.
3. Set the format to STL or 3MF and the units to millimeters.

| Design | Right-click |
|---|---|
| **SleepyLoRa slat clamp** | The bodies *Slat clamp upper RIGHT* and *Slat clamp lower RIGHT*, or the two LEFT ones |
| **SleepyLoRa rod test clip** | The component *Rod test clips (print these)*, which saves all three clips together |

Don't save a whole design. Each one also contains slats, rods and screws that are only there to check the fit.

To change a size, use *Modify > Change Parameters*. Parameters meant to be changed have a comment that starts with **TUNE**.

## Print settings

For the Kobra S1 with a 0.4 mm nozzle and PETG. The parts open the right way up, so don't rotate or scale them.

| Setting | Slat clamp | Rod test clips |
|---|---|---|
| Layer height, including the first layer | 0.12 mm | 0.12 mm |
| Walls | 4 | 4 |
| Infill | 100% | 100% |
| Supports | Off | Off |
| Brim | **Upper part only:** outer brim, 5 mm | None |
| Seam | Aligned | Aligned |
| Detect thin walls | **On** | On |
| XY contour / hole compensation | 0 / 0.09 mm | 0 / 0.09 mm |
| Minimum layer time | 12 seconds | 12 seconds |
| Outer wall speed | 50 mm/s | 50 mm/s |
| Plate | Supertack, 60 °C | Supertack, 60 °C |
| Time, filament | 1 h 34 min, 25 g per pair, with the cylinder | 1 h 10 min, 13 g for all three |

The times come from the real slicer files, with the Kingroon PETG Matte profile at 245 °C.

### Print a cylinder next to the clamp

**The lower part needs this.** Its small pin is the last thing to print, and each pin layer takes under a second. Without a break, the plastic stays soft and the pin can melt out of shape.

1. Put one upper and one lower part on the plate.
2. Right-click the plate and choose *Add Primitive > Cylinder*.
3. Turn off uniform scaling and make it **20 x 20 x 36.5 mm**, as tall as the pin.
4. Place it about 15-20 mm from the lower part.
5. Set 10% infill **for the cylinder only**. The clamp parts must stay at 100%.
6. Slice, then set the preview to *Layer time*. The top layers should show about 12 seconds, not 1.
7. Check in the preview that the pin is a full ring all the way up.

Throw the cylinder away afterwards.

## Fit the clamp

**Parts for each clamp**

| Item | Qty |
|---|---|
| M2 x 12 mm countersunk screw | 2 |
| M2 x 10 mm pan-head screw and 5 mm washer | 1 |
| Printed bearing, [Bearing_FDM.stl](../FDM_Kobra_S1/Bearing_FDM.stl) | 1 |
| Thin double-sided tape, about 0.1 mm | a small piece |

1. Let the plate cool fully, then take the parts off without pulling on the pin.
2. Scrape off all of the brim, especially along the inside that touches the slat.
3. Put the bearing on the pin, then fit the M2 x 10 screw and washer. Turn it gently and stop when it is snug. **Don't load the pin without this screw.** The plastic is only one line thick there.
4. Choose a slat in the middle of a section. Stick the tape where the jaws touch it. Try the tape on a hidden painted spot first.
5. Put the jaws on the slat with the pin towards the upright, about 0.5 mm in from the slat's end. Fit the two M2 x 12 screws from the top.
6. Open and close the slats by hand. Check that the clamp grips firmly, the slats close to about 3 mm and nothing rubs.

## Set the limits

- **Open limit:** where the slats are **level**, no further. From level to closed already uses about 81-83 mm of the arm's 88 mm.
- **Closed limit:** where the slats **just touch** the clamp, not pressed together. Pressing hard can bend the jaw by about 2 mm and puts extra load on the small gears.

## Rod test clips

![Three clips marked with one, two and three dots, each with a hole for a string](images/rod-clips.png)

Three short clips show which size grips the rod, and whether tape alone can hold the joining bar. They hold the front and sides only, because nothing thicker than a bank card fits behind the rod when the slats are closed.

| Dots | Gap per side on a 14.4 mm rod |
|---|---|
| 1 | 0.1 mm |
| 2 | 0.2 mm |
| 3 | 0.3 mm |

![A clip on the rod from the front, from the side and cut across](images/rod-clip-fitted.png)

1. Without tape, push each clip on from the front, halfway between two staples. Note which one is snug.
2. Close the slats with that clip on. They should close as they did before.
3. Put tape inside both sides and the front. Push on the tightest clip that still fits by hand, with the string hole at the bottom. Press it for 30 seconds and leave it for an hour.
4. Hang a full 1 liter bottle from the hole, just above something soft. Lower it gently, because it may tilt the slats. Check it after a minute and again after a few hours.

To remove a taped clip, warm it with a hair dryer on low, work dental floss down each side, and pull it straight off. Don't pry with metal.

### For the joining bar

- It has to step out in front of the middle rail.
- The rods' ends are 121 mm apart with the slats level, but 125.5 mm apart when closed. A solid bar can't match both, so the two sections may not line up exactly at one end.
- There is a staple right at the end of the rod, so the bar has to attach further along, between two staples.
