# Testing

The mods are tested at three levels: host tests on your computer, the AZ-EMU emulator, and a real XDJ-AZ. Host and emulator results don't prove deck timing.

## Host tests

All three Makefiles provide:

- `make test [SAN=plain|asan|tsan] AZ_SDK=/path/to/az-mods-sdk` builds the mod for the host with clang and runs it under the SDK's test harness (`tools/harness/sanitize.sh`), plain, with ASan+UBSan, or with TSan. The default is all three.
- `make test-harness` runs the same harness on `test/harness_build.c`. That's a **test-only** build with `-DAZ_HARNESS` (firmware tags `{"any"}`, no hooks or filters), and it's never packaged. It's needed because the stock `make test` expects `"firmware": ["any"]` and no `claim_hook`, so the shipped builds can't pass it. The harness covers tick, draw, rows and threads. Hooks are covered by the unit tests, the emulator and the deck.

Root README example:

```sh
make -C active-loop test AZ_SDK=/path/to/az-mods-sdk
```

### Active Loop unit suites

`active-loop/test/run_unit.sh [suite ...]` runs the suites with gcc, each one plain, under ASan+UBSan and under TSan:

`jog_test`, `shift_release_test`, `anlz_test`, `anlz_tracks_test`, `echeck_test`, `ring_test`, `filter_test`, `deletepad_deck_test`, `delete_test`, `persist_test`, `load_test`, `led_test`, `ovp_gate_test`, `filter_fuzz`, `filter_bench`

It looks for the SDK headers in `$AZ_SDK_INCLUDE` (default `/workspace/az-mods-sdk/include`). `jog_test` covers jog-display formatting (time, remain, bar.beat including pickups), the throttle and restore plan, a JPEG smoke test and the Jog shows cycle. `filter_bench` times the filter paths, and `filter_fuzz` runs with several argument sets.

```sh
cd active-loop && sh test/run_unit.sh
```

### Fader Start and Tempo Range unit tests

- **Fader Start:** `make unit` builds and runs `test/unit_test.c` and `test/unit_test_007.c` with clang under ASan/UBSan. They cover the decision gates, never-reloop, learning, actions, disarm and decode.
- **Tempo Range:** `test/sel_test.c` covers the hook body.

## Active Loop 0.2.19 AZ-EMU test plan

The full 18-step plan is in [active-loop/TESTPLAN.md](https://github.com/johnnycoombes/az-mods/blob/main/active-loop/TESTPLAN.md). In summary:

- **Setup:** firmware 2.00/2.01 only, with per-mod logging on for the JOG lines. Don't write to the USB library or set a new loop that would save ANLZ. Instead, CALL an already-saved loop or arm one the mod already saved.
- **Pre-existing behaviour:** saved-loop auto-arm is pre-existing. The frame filter can trip off after about 3 s (200 µs × 8), and a track with no usable saved loop won't auto-arm. Don't treat either as a 0.2.19 regression.
- **Steps cover:**
  - boot and idle, checking `loaded 0.2.19`, the jog hooks and `evdrop 0`
  - loading a track with artwork
  - arming a loop and checking the static jog image
  - playback not updating the image
  - TIME/REMAIN toggling
  - visiting **Time**, **Bar**, **Time + Bar** and **Off**, and back
  - clearing the loop
  - a track with no artwork
  - Custom image mode being left alone
  - all four decks and layer switches
  - reboot persistence of `active-loop:jog-shows`
  - idle with no repeated JOG lines
  - the UCOM artwork piece count
- **Fail and stop if:**
  - there's a crash or freeze
  - the 0.2.17 combos misbehave
  - Custom is overwritten
  - a loop image is sent while Jog shows is Off
  - the image ticks with the playhead
  - ANLZ or the library is written
  - a send happens on load without the 2.5 s wait
  - `evdrop` climbs while idle
  - Jog shows can't visit all four values

## Tempo Range: emulator or deck checks

1. Under **Community Mods → Repositories**, confirm the firmware tag is `ep147-9e9454e357389ece`. On any other tag the mod stays off.
2. Install the mod and check `/tmp/azmod-community/tempo-range.log` for `hooked recompute`. A refused claim shows its reason there.
3. In Mod Menu → **Custom Tempo Range**, leave **+/-6% becomes +/-4%** and **+/-10% becomes +/-8%** on.
4. On a loaded deck, press TEMPO RANGE. The cycle should be 4% (green label) → 8% (orange label) → 16% → WIDE. Move the pitch fader to the end in the 4% slot: the % readout and the track's BPM should reach about ±4%, not ±6%. Switch a row off and on again: the cycle stays 4/8/16.
5. Switch to WIDE. Behaviour must be unchanged (±100%).
6. Turn SYNC on. Pitch must snap to 0.
7. Link: a second player syncing to this deck should follow the new tempo-adjusted BPM.
8. Power-cycle. The saved rows restore from the USB. Move the fader once to re-apply, because the hook runs on the next `recompute`.

## What has been tested

| Mod | Deck | Emulator |
|---|---|---|
| Active Loop 0.2.19 | Tested by Johnny on his XDJ-AZ on 21 Nov 2026 ("Works perfectly on the AZ"). | Jog shows walked through Off / Time / Bar / Time + Bar. The screenshots are from that run. |
| Tempo Range 0.1.21 | 0.1.20, the same code without the BETA flag, was tested on JC's XDJ-AZ (fw 2.00/2.01, AZ-MODS 1.2.9) on 15 Nov 2026. | 0.1.15 was also run on the emulator. |
| Fader Start 0.0.7 | Tested by JC on his XDJ-AZ (fw 2.00/2.01, AZ-MODS 1.2.9) on 15 Nov 2026. | Passed the AZ-EMU test script. |
