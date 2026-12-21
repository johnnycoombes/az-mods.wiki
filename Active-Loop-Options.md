# Active Loop Options

The Mod Menu settings of [Active Loop Picker](Active-Loop) 0.2.19. See also [Active Loop Jog Display](Active-Loop-Jog-Display).

## Menu layout (0.2.19)

**Active Loop** is the top-level enable toggle. Its other settings sit in its scrolling **OPTIONS** pane. 0.2.17 had grouped everything under a `settings` heading, but 0.2.19 dropped that group. On AZ-MODS 1.2.5 the group pane drew a 4-way choice as a checkbox, which stopped **Jog shows** reaching all four values.

Every setting is a child of the enable toggle, so each one is grayed while **Active Loop** is off. The keys are unchanged, so existing `active-loop:<key>` lines in `MODS/azmods.cfg` still apply.

The combo, pad-arm and clear actions have no menu rows. They're always on while Active Loop is on. There's no logging or debug row. The help page with the combo list is unchanged.

## Rows

| # | Row | Key | Default | What it does |
|---|---|---|---|---|
| 1 | **Active Loop** | `enable` | on | Master switch. Off: the mod is stock, so SHIFT+pad deletes a hot cue, loops included. |
| 2 | **Auto-advance** | `auto-advance` | on | After the Active Loop is exited, the next stored loop ahead becomes Active (flagged memory first, then any stored loop ahead). |
| 3 | **Re-arm** | `rearm` | on | When an earlier loop still sits in LoopState, which normally blocks auto-engage, the armed loop engages at its in point and replaces that loop. |
| 4 | **Pulse armed pad** | `pulse` | on | The armed pad breathes red. Off: solid red. |
| 5 | **Pulse overview marker** | `overview-pulse` | **off** | Breathes the track-overview marker at the current Active Memory or Cue Loop, on decks 1–4 including layer switches 1/3 and 2/4. Menu only, with no key combo. |
| 6 | **Pop-up messages** | `popups` | on | Off: no text pop-ups at all. The pads, including the pulsing armed pad, still show the state. |
| 7 | **Jog shows** | `jog-shows` | **Time + Bar** | Off / Time / Bar / Time + Bar. See [Active Loop Jog Display](Active-Loop-Jog-Display). |

**Jog shows** is a 4-way bank. Tap a value, or knob-click to cycle Off → Time → Bar → Time + Bar → Off. The **Time + Bar** bank button is clipped at the right edge of the OPTIONS pane, but it still works by tap or knob.

![Active Loop page with Enable and the OPTIONS pane (AZ-EMU)](https://raw.githubusercontent.com/johnnycoombes/az-mods/main/active-loop/docs/images/options-pane.png)

*AZ-EMU screenshot: **Active Loop** is the top-level enable toggle. Its other settings, including **Jog shows**, sit in the scrolling OPTIONS pane.*

![OPTIONS pane scrolled to Jog shows (AZ-EMU)](https://raw.githubusercontent.com/johnnycoombes/az-mods/main/active-loop/docs/images/options-pane-scroll.png)

*AZ-EMU screenshot: **Jog shows** set to Time + Bar. The rightmost bank button is clipped at the pane edge, but it's still tappable and the knob still reaches this value.*

## Pulse overview marker

Added in 0.2.16.

- At load, a rekordbox ACTIVE Memory loop's marker pulses.
- **SHIFT+pad** on a Cue Loop moves the marker there, and the old position stops pulsing.
- **SHIFT+that pad again** hides the marker.
- **SHIFT+DELETE** still clears the picker and leaves the saved rekordbox loop as the fallback.
- On a normal exit with **Auto-advance** on, the marker moves to the next loop ahead. The playhead doesn't jump.
- With no loop ahead, or Auto-advance off, the marker hides. A loop already behind the playhead isn't brought back.
- Deck identity is read from the bar each time. Switching layers (1/3 and 2/4) puts the old layer's marker back to solid before the new deck's marker pulses.
- **Caveat:** when you move between SOURCE and WAVEFORM, the pulse can take about 1–2 seconds to follow. That timing comes from an earlier emulator run.
- Off: the marker stays solid, and it still moves with the picker.

## Pop-up messages

Added in 0.2.15. 0.2.15 shows the same pop-ups as 0.2.13. The "once per change" filtering described for 0.2.14 isn't part of 0.2.15.
