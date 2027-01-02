# Motor control: jams, STOP, calibration and first tests

The master and the slaves share the motor code in this folder. This page explains how it behaves, and how to test a new unit safely.

**Status: tested with a simulated motor, and the master, slave and gateway firmware all build. It has not run on a real motor yet.** Do the [first motor test](#first-motor-test) before mounting a unit for good.

## What the motor does

| Situation | What happens | Last Move Status in Home Assistant |
|---|---|---|
| The move finishes | The motor stops, then reverses briefly to release the gears | OK |
| Blocked within 2% of the target, such as slats pressed together | Stops as a normal end of the move | OK |
| Blocked anywhere else | Stops as a jam | **TIMEOUT**, until a later move finishes or is stopped with STOP |
| STOP during a move | Stops, then releases the gears | OK |
| STOP while the shutter is still | Nothing | OK |
| The shutter is already where you send it, within 0.5% | Nothing | OK |
| A new command during a move | Stops, then starts the new move | The new move's result |

- **How a jam is found:** the arm has to keep moving towards the target every second, by *Stall Threshold* x *Stall Sample Count* sensor units. If it doesn't, the motor stops.
- **How long it pushes:** up to about 1.7 seconds if it's blocked from the start, and 1 to 2.5 seconds if it's blocked later. That is with the default *Engage Time* of 500 ms. **A longer *Engage Time* means a longer push at full power.**
- **A real obstruction in the last 2% also shows as OK,** because it looks the same as slats pressing together. The reported position is still the true one.

## Setting the limits

Set the closed limit where the slats **just touch**, not pressed together. The motor pushes for about a second against anything that stops it short, and doing that every day wears the small printed gears. With the [slat clamp](../../3d_prints/Slat_clamp/README.md#set-the-limits), set the open limit at level.

## Calibration

Calibration finds how long the motor needs to engage and release the gears. **You don't need it if the slats stay put after a move and turn freely by hand.** If you do:

1. In the web portal, set *Engage Time* to 2500 ms.
2. Make sure nothing blocks the slats, then press *Calibrate*.
3. Repeat until the times stop changing, usually 3 to 5 times.

| Problem | Fix |
|---|---|
| The times don't change after calibrating | It found no engagement. Check that *Engage Time* is 2500 and try again |
| The slats drift back after a move | Lower *Disengage Time*, or calibrate again |
| *Engage Time* and *Disengage Time* both show 5000 | Older firmware saved them after a failed calibration. Set *Disengage Time* to 1000 and *Engage Time* to 2500, then calibrate |
| A healthy move shows TIMEOUT | Raise *Min PWM*, especially if it happens on a low battery |

## First motor test

Do steps 1 to 4 on the bench or with one panel. **Be ready to cut the power.**

1. **Direction.** Start with small moves. Open must open and Close must close. Both limits must be within 88 mm of the arm's fully retracted position.
2. **Jams.** Gently hold the arm partway through an opening move, then a closing move. The motor should stop within 2 to 3 seconds, reverse briefly and go quiet. Home Assistant should show TIMEOUT. If it keeps pushing, cut the power.
3. **STOP.** Try it early in a move, halfway through, and with the shutter still. The motor should go quiet within about a second, and not start at all if the shutter was still.
4. **Drift.** Watch the slats for two seconds after a move. They should stay put and turn freely by hand.
5. **Closing.** Send Close five times in a row. The slats should stay closed, with no grinding or long humming.
6. **Position, master only.** With the shutter still, compare the position shown with the web portal open and after it closes. If they differ, limits set in the portal will be wrong. The position sensor's reference may be affected by WiFi.
7. **After sleep.** Cause a jam, then wait a few minutes. Home Assistant should still show TIMEOUT. Check the master and one slave.
8. **Gears.** After about 20 open and close cycles, look for worn or cracked teeth, especially on the 10-tooth gears.
9. **Low battery.** Repeat a full open and close with a partly used battery.

## Known limits

- Right after a change of direction, the motor can push a little longer before it stops: up to 3.4 seconds in the longest simulated case.
- If the sensor reads fewer than about 1000 units between open and closed, 1% steps become coarse. Steps of 5% or more still work well.
- Pressing STOP just after changing direction can leave the gears partly engaged. The slats may feel stiff by hand until the next move.

## Building

The three `platformio.ini` files use `espressif32@6.12.0`. Without that version, PlatformIO installs a newer one that can't build this code.
