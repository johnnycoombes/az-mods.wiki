# Custom Tempo Range (`tempo-range`)

**Latest:** [0.1.21](https://github.com/johnnycoombes/az-mods/releases/tag/tempo-range-0.1.21) (15 Nov 2026) · **Firmware:** XDJ-AZ 2.00 / 2.01 (`ep147-9e9454e357389ece`) · **AZ-MODS:** 1.2.3 or newer

## What it does

Custom Tempo Range maps the non-WIDE TEMPO RANGE slots ±6% and ±10% to ±4% and ±8% by default, so the TEMPO RANGE cycle becomes 4% → 8% → 16% → WIDE. ±16% and WIDE (±100%) stay stock. It works on all four decks.

- Each of the two slots has an on/off row in the Mod Menu. Switching a row off gives that slot its stock range back.
- The on-screen range label is **green** for ±4 (`#00C853`) and **orange** for ±8 (`#FF8C00`), with black text on both. ±16 and WIDE are stock, so the label is never redrawn for them.
- It draws the deck BPM to two decimals (`125.00`) in an opaque overlay over the stock digits, which show `125.0`.
- It **patches EP147**. It hooks `TempoCtl::recompute` and re-feeds `ST_SET_TEMPO`, so playback, Pro DJ Link status and SYNC followers follow the new value.
- The quantiser keeps `N × step = mult`: 0.01% steps for ±4%, 0.02% for ±8%, and 0.05% for ±16%. Values are clamped to ±1.0.
- Settings follow the USB (`MODS/azmods.cfg`).

## What it doesn't do

- It doesn't change WIDE.
- It doesn't redraw the pitch-scale artwork. The ticks stay at the stock 6/10/16/100 marks, so a custom range is numerically right but the printed scale won't match.
- It doesn't add a fifth range.

## Mod Menu (Custom Tempo Range group)

All settings sit under one **Custom Tempo Range** group (since 0.1.17).

| Row | Key | Default |
|---|---|---|
| **+/-6% becomes +/-4%** | `use4` | on |
| **+/-10% becomes +/-8%** | `use8` | on |
| **Show range label** | `label` | on |
| **Label outline (align)** | `outline` | off |
| **BPM with 2 decimals** | `bpm2dp` | on |
| **4-deck view shows** | `bpm4` | `range label` (or `BPM 125.00`) |

The defaults for the label, outline and 4-deck rows come from the row flags in `tempo-range.c`. Upgrading from before 0.1.19: the old `pct6`/`pct10`/`pct16` settings are ignored, so if you had switched a slot off, switch it off again.

## Conflicts

**bpm2dp:** tempo-range draws its own two-decimal BPM box over the stock BPM digits, the same place the older `bpm2dp` mod draws. Running both overlaps the digits. Turn bpm2dp off while tempo-range is on, either with `community-mods.bpm2dp = off` in `MODS/azmods.cfg` or by disabling it under Community Mods. The mod logs `bpm2dp=1` at load if it sees bpm2dp on.

## Known limits (read before a gig)

- **4-deck view: labels *or* BPM, not both.** A mod may draw only 4 overlays. In the 2-deck view that's 2 ±NN range labels plus 2 BPM boxes. In the 4-deck and 2/4-deck views the four overlays are one per deck, so **4-deck view shows** picks either `range label` (default) or `BPM 125.00`.
- **The master deck's digits stay white.** The overlay can't tell which deck is master, so its digits are dark on Day and white on dark themes for every deck. Use the stock MASTER indicator instead.
- In the 2-deck view, the label and BPM boxes follow the active layer (1/3, 2/4).
- The printed pitch scale still shows 6/10/16/100.
- The jog-screen BPM, drawn by the deck's MCU, keeps one decimal.
- If there's no track or no BPM, the BPM overlay hides and the stock digits show.

## Troubleshooting: the % readout moves but audio doesn't

The rewrite of `+0x14`/`+0x18` plus a second `ST_SET_TEMPO` matches the original path. If playback doesn't follow:

1. Confirm `ST_SET_TEMPO` is still at `0x1525c80`, and that `TempoControl+0x08 → parent+0x68` is still the state object.
2. Check whether an intermediate call at `0x152cfc8`, made by `recompute` before `ST_SET_TEMPO`, also needs the new value. It was left to the original on purpose.
3. A fallback is to hook `setTempoRange` (`0x149b240`) only to force a recompute after a range change, or to patch the `mult` immediates in place.

Deck and emulator checks are on [Testing](Testing). Source: [tempo-range/README.md](https://github.com/johnnycoombes/az-mods/blob/main/tempo-range/README.md)
