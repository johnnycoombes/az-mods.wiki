# JC's AZ Mods

Community mods for the Pioneer DJ **XDJ-AZ** running [AZ-MODS](https://github.com/Kyle-Hosman/xdj-az-mods), built with the [AZ-MODS SDK](https://github.com/Kyle-Hosman/az-mods-sdk) and written to its [Guidelines](https://github.com/Kyle-Hosman/az-mods-sdk/blob/main/docs/GUIDELINES.md).

Repository: [johnnycoombes/az-mods](https://github.com/johnnycoombes/az-mods) · [Releases](https://github.com/johnnycoombes/az-mods/releases)

## The mods

| Mod | Latest | Status | Firmware | AZ-MODS | What it does |
|---|---|---|---|---|---|
| [Active Loop Picker](Active-Loop) (`active-loop`) | [0.2.19](https://github.com/johnnycoombes/az-mods/releases/tag/active-loop-0.2.19) (21 Nov 2026) | Release | XDJ-AZ 2.00 / 2.01 | 1.2.3 or newer | Arms the rekordbox Active Loop (or the next stored loop) at track load so it engages when the playhead reaches it. SHIFT+MEMORY picks the next loop, SHIFT+pad arms and saves a hot cue loop (red pad), DELETE+pad deletes a loop. Optional jog-centre display of the armed loop. |
| [Custom Tempo Range](Tempo-Range) (`tempo-range`) | [0.1.21](https://github.com/johnnycoombes/az-mods/releases/tag/tempo-range-0.1.21) (15 Nov 2026) | Release | XDJ-AZ 2.00 / 2.01 | 1.2.3 or newer | Remaps the TEMPO RANGE slots ±6/±10 to ±4/±8 (±16 and WIDE stay stock), so the cycle is 4/8/16/WIDE. Draws the BPM with two decimals and a colour-coded range label. |
| [Fader Start](Fader-Start) (`fader-start`) | [0.0.7](https://github.com/johnnycoombes/az-mods/releases/tag/fader-start-0.0.7) (15 Nov 2026) | **BETA** | XDJ-AZ 2.00 / 2.01 | 1.2.3 or newer | Channel fader start: bringing a closed channel fader up plays its deck, exiting a loop first (never reloops). Off by default. |

All mods support **firmware 2.00/2.01 only** (firmware tag `ep147-9e9454e357389ece`). The deck won't load them on any other firmware. Every mod declares `min_core` 1.2.3 and `hooks: true`, so each one patches the deck software's code or behaviour.

## Quick links

- [Installing Mods](Installing-Mods): install from the deck's Mod Menu.
- [Active Loop Picker](Active-Loop), with [Options](Active-Loop-Options) and [Jog Display](Active-Loop-Jog-Display).
- [Custom Tempo Range](Tempo-Range)
- [Fader Start](Fader-Start)
- [Building from Source](Building-from-Source)
- [Testing](Testing)
- [Changelog](Changelog)
- [License](License)

## Safety

Mods run with full access to the deck. Install only what you trust, and keep a spare stick for trying new mods.

AZ-MODS and these mods are community projects. They aren't made, supported or endorsed by Pioneer DJ or AlphaTheta.

☕ [Support on Ko-fi](https://ko-fi.com/johnnycoombes)
