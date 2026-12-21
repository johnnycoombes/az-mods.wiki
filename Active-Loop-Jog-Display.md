# Active Loop Jog Display

The **Jog shows** feature of [Active Loop Picker](Active-Loop), added in 0.2.18. See also [Active Loop Options](Active-Loop-Options).

## What it shows

When a deck has a current Active Loop, its jog centre can show a **static** 181×181 image in place of the artwork: a red **ACTIVE LOOP** caption and the loop's in-point.

The value is never live, and it's the loop in-point, not the playhead. It only changes when the loop changes, TIME/REMAIN is toggled, or the track or grid changes.

| Jog shows | Result |
|---|---|
| **Off** | Stock artwork. |
| **Time** | The in-point time, for example `03:12.640`. |
| **Bar** | The in-point `bar.beat` from the beat grid. |
| **Time + Bar** (default) | Both. |

- **Time** follows the deck's TIME/REMAIN mode.
- **Bar** counts from the first downbeat as **1.1**, like rekordbox. Pickups are 0.4, 0.3, and so on. With no usable grid, Bar and Time + Bar show the Time layout.
- **Custom image mode** isn't overridden. The Custom image stays.
- Clearing the loop, or setting Jog shows to Off, restores the deck's cached artwork, or a blank if there was no artwork.

## Timing

- The first send waits for the deck's own artwork send plus 2.5 s, or 2.5 s after load if the track has no artwork.
- After that, there's at most one send per second per deck.
- Collectors are per deck: decks 1 and 3 share the left bus, and decks 2 and 4 the right bus. An unknown or invalid pointer falls back to stock.
- The mod never writes to the USB or to ANLZ.
- Logging is quiet: one `JOG dN send "…" jpeg=… pieces=… us=…` or `JOG dN restore artwork|blank us=…` line, only when a send or restore happens.

## Screenshots (AZ-EMU)

| Time | Bar | Time + Bar |
|---|---|---|
| ![Jog centre, Time mode (AZ-EMU)](https://raw.githubusercontent.com/johnnycoombes/az-mods/main/active-loop/docs/images/jog-time.png) | ![Jog centre, Bar mode (AZ-EMU)](https://raw.githubusercontent.com/johnnycoombes/az-mods/main/active-loop/docs/images/jog-bar.png) | ![Jog centre, Time + Bar mode (AZ-EMU)](https://raw.githubusercontent.com/johnnycoombes/az-mods/main/active-loop/docs/images/jog-time-bar.png) |

*AZ-EMU screenshots: the jog centre while an Active Loop is armed, in **Time**, **Bar** and **Time + Bar**. The values are the loop in-point, not the playhead.*

![Jog centre close-up, Time + Bar with REMAIN (AZ-EMU)](https://raw.githubusercontent.com/johnnycoombes/az-mods/main/active-loop/docs/images/jog-time-bar-remain.png)

*AZ-EMU screenshot: Time + Bar close-up with **REMAIN** selected, showing the in-point remain time and bar.beat.*

## Setting it

**Jog shows** (key `jog-shows`, default Time + Bar) is in the OPTIONS pane under **Active Loop**, and it's grayed while Active Loop is off. Tap a bank button, or knob-click to cycle Off → Time → Bar → Time + Bar → Off.

0.2.18 couldn't reach every value. On AZ-MODS 1.2.5 the group pane drew the 4-way choice as a checkbox, so Jog shows jumped between Off and Time + Bar. 0.2.19 fixed this. See [Active Loop Options](Active-Loop-Options).

Test steps are in [Testing](Testing).
