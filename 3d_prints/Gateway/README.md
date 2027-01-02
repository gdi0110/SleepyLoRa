# Gateway case

A small box for the gateway: a bare **Heltec Wireless Stick Lite V3, without header pins soldered on**, and its LoRa antenna. You need one for the whole house.

![The closed case with the USB-C opening at one end and the RST hole beside it](images/gateway-closed.png)

**Status: designed and checked on a computer, not printed yet.** The board size comes from Heltec's drawing. The heights of its parts are partly estimated from photos, so try the board in the printed base before closing the lid.

## What you need

| Item | Qty | Notes |
|---|---|---|
| Heltec Wireless Stick Lite V3, 902-928 MHz in the US | 1 | No header pins. A board with pins soldered on won't fit |
| 915 MHz flexible antenna, 75 x 5 mm | 1 | Same type as in the master |
| M2 x 8 mm countersunk self-tapping screw | 1 | Holds the lid |
| USB-C cable and 5 V phone charger | 1 | 1 A or more |

No battery, circuit board or other electronics are needed.

## Printing

Use Fusion to save the two parts as meshes:

1. Open the **SleepyLoRa gateway case** design in Fusion.
2. In the browser on the left, right-click the body named in the table and choose *Save As Mesh*.
3. Set the format to STL or 3MF and the units to millimeters, then save it.
4. Do the same for the other body, then open both files in your slicer.

| Part | Fusion body | Rotate in slicer | Supports | Time, filament |
|---|---|---|---|---|
| Base | Gateway base | None, floor on the plate | No | about 29 min, 15 g |
| Lid | Gateway lid | **X 180°**, outside face on the plate | No | about 21 min, 8 g |

Use PETG with 0.20 mm layers, 2 walls, 15% infill, no brim and 0.09 mm hole compensation. The closed case is 89 x 39 x 16 mm. To change the design, edit the user parameters in Fusion (*Modify > Change Parameters*). If the board or wall size changes a lot, move the three labels by hand.

## Assembly

![The open base from above, with the board on its ledges and the antenna along the far wall](images/gateway-open.png)

1. **Load the gateway firmware first**, with the board out of the case. Don't power it without the LoRa antenna connected, because transmitting without one can damage the radio.
2. Stick the antenna to the inside of the long wall marked SETUP, behind the button guide.
3. Lower the board in with the metal shield facing up and the USB-C socket in its opening.
4. Push the antenna plug onto the **LoRa** socket, the one nearest the USB-C end. The socket at the other end is for WiFi and stays empty. Keep spare cable in the empty end of the box.
5. Tilt the lid, hook its front edge in above the USB-C opening, then lower the back and fit the screw. Stop when it is snug.

![The lid, board and base pulled apart](images/gateway-exploded.png)

## Power and placement

It runs from USB-C and has to stay plugged in. Place it indoors within WiFi range, away from large metal objects. To fix it to a wall or shelf, use double-sided tape on the base.

## The two button holes

Press the buttons through the holes with a straightened paperclip.

| Hole | Press | What it does |
|---|---|---|
| RST | Briefly | Restarts the gateway |
| SETUP | Under 5 seconds | Turns on the `SleepyLoRaGateway` WiFi network, to change settings |
| SETUP | **Over 5 seconds** | **Erases all settings, including the security keys** |

Download the security keys during setup and keep a copy. If the settings are erased, upload that file to the gateway again, or the masters can't talk to it.

[First-time setup](../../SleepyLoraGateway/README.md#configuration--usage) is described with the gateway firmware.
