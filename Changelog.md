# Changelog

Release notes for the published versions. The full list of releases is on the [Releases](https://github.com/johnnycoombes/az-mods/releases) page.

## Active Loop Picker

### 0.2.19 (21 Nov 2026): Jog shows reaches all four values

On AZ-MODS 1.2.5, the group pane draws every member as a checkbox and never shows the 4-way bank buttons, while a tap still hits the invisible bank rects. In 0.2.18 that made **Jog shows** jump between Off and Time + Bar. 0.2.19 drops the `settings` group and makes the enable toggle the single **Active Loop** heading. **Jog shows** is now a 4-way bank in the OPTIONS pane: tap a value, or knob-click to cycle Off → Time → Bar → Time + Bar → Off. The key `jog-shows` and the default Time + Bar are unchanged.

The package description is under 599 bytes (the deck truncates at 599). The 30 s timing line always reports `evdrop`. The **Time + Bar** bank button is clipped at the right edge of the OPTIONS pane, but it still works.

Source: [CHANGES-0.2.19.md](https://github.com/johnnycoombes/az-mods/blob/main/active-loop/CHANGES-0.2.19.md)

### 0.2.18 (not published on its own): a static Active Loop image on the jog

Added **Jog shows** (Off / Time / Bar / Time + Bar, default Time + Bar). While an Active Loop is armed, the jog centre can show a static 181×181 image with a red ACTIVE LOOP caption and the loop's in-point. See [Active Loop Jog Display](Active-Loop-Jog-Display).

Source: [CHANGES-0.2.18.md](https://github.com/johnnycoombes/az-mods/blob/main/active-loop/CHANGES-0.2.18.md)

### 0.2.17 (not published on its own): one Mod Menu heading

Grouped every setting under one **Active Loop** heading. The rows, their keys, defaults and behaviour were unchanged. 0.2.19 replaced this group with the top-level enable toggle.

Source: [CHANGES-0.2.17.md](https://github.com/johnnycoombes/az-mods/blob/main/active-loop/CHANGES-0.2.17.md)

### 0.2.16 (7 Nov 2026): the overview marker can pulse, on all four decks

Added **Pulse overview marker** (default off, menu only). It breathes the overview marker at the current Active Memory or Cue Loop on decks 1–4, including layer switches 1/3 and 2/4.

### 0.2.15 (3 Nov 2026): one SHIFT per DELETE hold, and pop-ups can be switched off

Fixed the deck getting stuck in SHIFT mode after deleting pads: the mod now holds SHIFT once for the whole DELETE hold. A DELETE tap within 0.3 s of a DELETE+pad isn't passed on. Added the **Pop-up messages** row (default on). 0.2.15 shows the same pop-ups as 0.2.13.

### 0.2.14: fewer pop-ups

Superseded in 0.2.15. Only the Pop-up messages row was kept.

### 0.2.13: DELETE + pad works on the deck

Fixed DELETE+pad removing nothing on the real deck in 0.2.12. The pad is now sent as a proper SHIFT+pad: SHIFT alone for 40 ms, then SHIFT+pad for 40 ms.

### 0.2.12: slower, and all the way out

The armed pad's breath now takes 4 seconds per cycle and fades all the way to off.

### 0.2.11: the armed pad breathes

The armed pad fades red (about 2 s per cycle in this version). Added the **Pulse armed pad** row.

### 0.2.10: nothing of yours is ever deleted

After AZ-EMU found that 0.2.9 could delete one of your own memory loops, the mod now deletes only a saved copy it stored itself in this session and then saw in the track's analysis file.

### 0.2.9: the Active Loop is kept, and its pad is red

SHIFT+pad saves the loop as a flagged memory copy through the firmware's own store, and the pad turns red. Where this differs from 0.2.10, 0.2.10 wins.

### 0.2.8: arm a loop pad with SHIFT+pad, delete with DELETE+pad

SHIFT+pad arms a hot cue loop, and DELETE+pad deletes a hot cue. An empty pad is swallowed. An Active Loop never outlives its track.

### Earlier

0.2.0 redesigned the combos. 0.2.1 read stored loops from the analysis files at load and added exit detection and Auto-advance. 0.2.2 armed the rekordbox Active Loop at load. 0.2.3 to 0.2.6 built memory loops on every deck, removed the need for a template, and made the release build. The 0.1.x series covered deck binding, toasts and the frame filter.

## Custom Tempo Range

### 0.1.21 (15 Nov 2026): BETA flag removed

0.1.21 is 0.1.20 with `"beta": true` removed from the manifest. Only the version and the startup log line change, and the code is functionally identical.

### 0.1.20 (15 Nov 2026): colour-coded range label

The ±NN label background is green for ±4 and orange for ±8. This is the deck-tested build.

### 0.1.19: range slots are on/off rows (bug fix)

Each slot row had the same `std/4/8/16` list, so switching the ±10 slot to `std` and back gave ±4%, and the cycle became 4, 4, 16, WIDE. Now each row has one target: **+/-6% becomes +/-4%** (`use4`) and **+/-10% becomes +/-8%** (`use8`), both on by default. The old `pct6`/`pct10`/`pct16` settings are ignored.

### 0.1.18: ±8% moves in 0.02% steps

0.1.16 and 0.1.17 tried 0.01% steps for ±8%, but on the deck the fader skipped values unevenly.

### 0.1.17: one Mod Menu group

Every setting sits under one **Custom Tempo Range** group.

### 0.1.16 (1 Nov 2026): finer ±8%

±8% was quantised to 0.01% instead of 0.05% (changed again in 0.1.18). The published 0.1.16 was the 0.1.15 code with the BETA flag removed. The development builds 0.1.16 to 0.1.19 weren't released on their own, and 0.1.20 includes all of them.

### Earlier

0.1.11 draws the BPM with two decimals. 0.1.12 covers decks 3 and 4 and layer following.

## Fader Start (BETA)

### 0.0.7 (15 Nov 2026): first published release

- The loop object is learned from your LOOP press, so no memory scan runs. 0.0.6's scan slowed the deck's filters on real hardware.
- The mod's own loop-exit calls never count as learning.
- A Play object is only accepted if the full set of four decks checks out.
- The log's FILTERS lines report the longest fader-start action time (`act_max_us`).

### Earlier test builds

- 0.0.6 learned decks from PLAY/STOP without DECK SELECT, and fixed a false disarm on slow fader moves.
- 0.0.5 read the loop state with the deck's own has-loop check.
- 0.0.4 fixed the fader position being read as an integer instead of a float.
