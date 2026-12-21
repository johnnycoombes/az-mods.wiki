# Fader Start (`fader-start`) — BETA

**Latest:** [0.0.7 BETA](https://github.com/johnnycoombes/az-mods/releases/tag/fader-start-0.0.7) (15 Nov 2026) · **Firmware:** XDJ-AZ 2.00 / 2.01 (`ep147-9e9454e357389ece`) · **AZ-MODS:** 1.2.3 or newer (tested under 1.2.9)

## What it does

Channel fader start for the XDJ-AZ. Bringing a closed channel fader up plays the deck on that channel (channel n = deck n) from where it stands, using the same call the deck's own PLAY makes.

- If the deck is looping and **Exit loop on fader up** is on, the loop is exited first, and play is called only if the deck is paused.
- **Reloop is never called.**
- It patches the deck software's behaviour. It hooks the mixer's fader handler as a pass-through, with the deck running first, and calls the deck's own play and loop-exit functions.
- It uses no network and writes only its own log file.

**Status: BETA.** Its manifest carries `"beta": true`, so the deck may mark it BETA. It's the GitHub release, not a GitHub prerelease. It has passed the AZ-EMU emulator tests and JC's deck tests, but it's new, so try it on a spare stick first.

## Setup

1. **Install and Allow.** On the deck, open **Mod Menu > Community Mods** and pick **Fader Start** under **johnnycoombes/az-mods** in **Browse**. Install it, press **Allow** when the deck asks about the new mod, then press **Reload now**.
2. **Turn it on.** The **Fader Start** master row (Mod Menu > Fader Start) is **off by default**. While it's off, the mod only logs what it would have done.
3. **Press PLAY once on each deck.** The mod learns each deck from your first PLAY press on it after loading.
4. **Press LOOP once to teach the loop exit.** One LOOP press on a deck teaches the mod that deck's loop object. Until then, a paused deck in a loop still plays on fader up, but can't exit the loop first.

Then close a channel fader (fully down for a moment) and bring it up: the deck plays.

## Rows (Mod Menu > Fader Start)

| Row | Default | |
|---|---|---|
| Fader Start | **off** | Master. Off: fader moves are only logged. |
| Exit loop on fader up | on | Off: a looping deck is treated like any other (play if paused). |
| Logging | on | `/tmp/azmod-community/fader-start.log` (saved with the deck's log export). |
| On-Air hook (Reload) | off | Record-only timing hook. Leave it off. |

## How it decides

- A fader counts as "brought up" after sitting closed (≤ 16/1023) for at least 250 ms and then passing 64/1023. There's one action per fader edge.
- Nothing happens in the first 2 s after the mod loads, or 2 s after a track loads on that deck.
- Channels 3 and 4 follow the deck's own On-Air input rule.
- If the deck isn't playing, it plays. If it's already playing, nothing happens. If it's looping with Exit loop on, the loop is exited first, then it plays if paused.
- Every object is re-checked before each call. If any check fails, the mod **disarms** (a banner shows) and does nothing until you switch the master row off and on again.
- It refuses to act while the automix mod hooks the deck's Play function.

## Known limits

- Firmware 2.00/2.01 only.
- Each deck must see one PLAY press after every mod load, plus one LOOP press for loop exit.
- Not compatible with automix while automix hooks Play.

## Package

`fader-start-0.0.7.azmod`, 94159 bytes, sha256 `1c66c0ef505b5d745aa25c9a682e4bc92ac593674045b3b681928f0a9b497656`. It was built in the SDK container (`az-mods-sdk:1`) and passed `azmod-pack validate`. These are the exact bytes tested on the deck.

Source: [fader-start/README.md](https://github.com/johnnycoombes/az-mods/blob/main/fader-start/README.md) · History: [Changelog](Changelog)
