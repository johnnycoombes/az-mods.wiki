# Active Loop Picker (`active-loop`)

**Latest:** [0.2.19](https://github.com/johnnycoombes/az-mods/releases/tag/active-loop-0.2.19) (21 Nov 2026) · **Firmware:** XDJ-AZ 2.00 / 2.01 (`ep147-9e9454e357389ece`) · **AZ-MODS:** 1.2.3 or newer

See also: [Active Loop Options](Active-Loop-Options) · [Active Loop Jog Display](Active-Loop-Jog-Display) · [Changelog](Changelog)

## What it does

Active Loop Picker lets you choose which of a track's stored loops is the Active Loop, without the playhead jumping.

- When a track loads, the loop you flagged as Active Loop in rekordbox is armed. If none is flagged and Auto-advance is on, the first stored loop ahead is armed instead. The armed loop engages when the playhead reaches it.
- With **Auto-advance** on, the next stored loop ahead takes over after you exit the loop. It prefers the next flagged loop ahead, then any stored loop ahead. If nothing is ahead, or Auto-advance is off, the Active Loop is cleared so an exited loop can't trap you again on a later pass.
- It reads the USB's rekordbox analysis files read-only. It uses no network.
- The mod writes no file itself. When you press SHIFT+pad, it asks the deck's own software to store a memory loop with the Active Loop flag, exactly as the stock MEMORY button stores a cue. The deck then writes that to the USB's library and analysis data, as it does for any cue you set yourself. Try it on a copy of a test track first.
- It patches the deck software's code (hooks).

## Combos

| Combo | Action |
|---|---|
| **SHIFT + MEMORY** | The next stored loop ahead of the playhead becomes the Active Loop. Press again to cycle. The MEMORY bit is cleared for the hold. |
| **SHIFT + DELETE** | Clears the Active Loop. The DELETE bit is cleared for the hold. |
| **SHIFT + pad** on a hot cue that holds a **loop**, first press | Arms that loop as the Active Loop and, **when no loop of yours would be lost**, saves it. The pad turns **red**, and the deck's own software stores a memory loop with the Active Loop flag. The pad press is eaten, so the stock delete doesn't run. The strip says *Active Loop saved: hot cue at ...*, or why the loop was only armed (see below). |
| **SHIFT + the armed pad** again | Turns the Active Loop **off**. A saved copy **this mod made and confirmed** is deleted. A saved flag on any other loop **stays**, and the strip says so. The normal hot cue loop stays. |
| **SHIFT + pad** on a hot cue that is a **point** | Passed to stock (replayed for 40 ms), so the point cue is deleted as it would be without the mod. |
| **DELETE + pad** (hold DELETE, press the pad) | Deletes that hot cue, loop or point. The mod sends the pad to stock as SHIFT+pad. Since 0.2.15 it holds SHIFT once for the whole DELETE hold: SHIFT goes down 40 ms before the first pad, stays down for every pad you delete in that hold, and comes up once when you release DELETE. If the deleted cue was the Active Loop, the Active Loop is cleared, and a saved copy this mod made and confirmed is deleted with it (any other memory loop stays). |
| **DELETE** alone (tap) | Stock DELETE (memory cue), replayed a few milliseconds late when you release it. Since 0.2.15 it isn't replayed within 0.3 s of a DELETE+pad. Deleting the memory loop that is the Active Loop clears the Active Loop too. |
| **SHIFT + pad** in sampler, keyboard or any other pad mode | The mod treats the pad as a hot cue pad. A pad that isn't a loop is replayed to stock, so it still does what stock does. Only a pad that holds a hot cue **loop** is armed instead. A pad whose hot cue slot is **empty** is swallowed (for both SHIFT+pad and DELETE+pad) unless the core reports BEAT LOOP or SLIP LOOP mode. The core can't tell sampler, keyboard, HOT CUE and BEAT JUMP apart, so in those modes SHIFT+empty pad does nothing. |
| Mod row off, or the core has switched the frame filter off | Everything above is stock. **SHIFT+pad then deletes a hot cue, loops included**, as it always did. |

The mod doesn't use SHIFT+CALL.

Notes:

- If several pads are pressed in the same frame under SHIFT, only the lowest one is used. DELETE must be pressed before the pad.
- A plain DELETE tap within 0.3 s of a DELETE+pad isn't passed on to the deck. Tap DELETE again after a moment.

## Saving rules: nothing of yours is ever deleted

Since 0.2.10, **the mod deletes only a saved copy it stored itself in this session and then saw in the track's analysis file** (the read-back, about 5 s later). Everything else is left alone. When you press SHIFT+pad on a hot cue loop, one of these happens:

| What it finds | What happens |
|---|---|
| Nothing in the way | Arms the loop and stores a flagged memory copy (*Active Loop saved*), confirmed by the read-back. |
| A memory loop with the same in/out, not flagged | Armed only: *NOT saved: same loop already in memory*. |
| That loop is already flagged (rekordbox's) | Armed, *already saved*, nothing stored. |
| Another flagged loop this mod didn't store (for example rekordbox's Active Loop) | Armed only: *NOT saved: another loop is saved as Active*. Saving would make the firmware delete that loop. |
| The memory list is full (10 cues, loops and points together) | Armed only: *NOT saved: memory list full*. |
| No store object yet (just after a restart) | Armed only: *not saved yet*. |
| The track's stored loops haven't been read yet | Armed only: *NOT saved yet (reading the track)*. |

On a second press of SHIFT+the armed pad, or on DELETE+pad, the mod deletes its own confirmed copy and nothing else:

- If the saved flag belongs to another loop, the Active Loop is turned off but the flag **stays** (it comes back at the next load), and the strip says so.
- If the mod's copy can't be removed right now (no store object, or the queue is busy), the loop **stays armed**.

A rekordbox memory loop this mod didn't store is never rewritten to move its flag. Choosing another loop for this session only overrides the marker, and reloading the track restores the rekordbox flag.

## Pad colours

- While HOT CUE is the lit pad mode, the pad whose loop is the Active Loop is **red**.
- Since 0.2.12, the **armed** pad breathes on a 4-second cycle, fading from full red all the way to off and back. It's dark only briefly (about a quarter of a second) at the bottom.
- Pads that are saved but not armed stay solid red.
- **Pulse armed pad** off gives solid red.

## Limits

- If AZ-MODS switches the frame filter off (200 µs × 8 overruns in a session), the mod notices within about 3 s, logs it and shows *Active Loop: off (filter stopped)*. Until EP147 restarts, SHIFT+MEMORY, SHIFT+DELETE, SHIFT+pad and DELETE+pad are stock again, so SHIFT+pad deletes a hot cue, loops included.
- If a pad still won't delete: switch the mod off with the **Active Loop** row, delete the pad with stock SHIFT+pad, then switch it back on. Or delete it in rekordbox.
- After a restart, a copy this mod made before the restart isn't remembered as its own.
- An Active Loop never outlives its track. On every content change or eject it's cleared.

### After a failed init or community suspend

```bash
rm -f /home/root/settings/azmod-community/.starting
```

Then **Reload**.

## Source

- [active-loop/README.md](https://github.com/johnnycoombes/az-mods/blob/main/active-loop/README.md)
- [active-loop/TESTPLAN.md](https://github.com/johnnycoombes/az-mods/blob/main/active-loop/TESTPLAN.md)
