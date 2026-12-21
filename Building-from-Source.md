# Building from Source

Each mod is a folder with its own `Makefile`, `azmod.json`, `LICENSE` and `icon.png`: [active-loop](https://github.com/johnnycoombes/az-mods/tree/main/active-loop), [tempo-range](https://github.com/johnnycoombes/az-mods/tree/main/tempo-range) and [fader-start](https://github.com/johnnycoombes/az-mods/tree/main/fader-start).

## Requirements

- The [AZ-MODS SDK](https://github.com/Kyle-Hosman/az-mods-sdk). Releases are built in the SDK container `az-mods-sdk:1`.
- For the host tests: clang, and gcc for `active-loop/test/run_unit.sh`.

## Build a package

From the repository root:

```sh
azmod-pack build active-loop      # or tempo-range, fader-start
azmod-pack validate tempo-range
```

Each Makefile documents these targets:

| Command | Where | What it does |
|---|---|---|
| `<sdk>/tools/azmod-pack build .` | from a mod folder | Builds in the container (recommended). |
| `make` | inside the container, or another aarch64 Ubuntu 18.04 toolchain | Builds `<mod>.so`. `azmod-pack` runs this. |
| `make DEBUG=1 OUT=out-debug` | container | A copy with debug info (`-g`) for `addr2line`, with the same code at the same addresses. |
| `make test [SAN=plain\|asan\|tsan]` | host, with clang | Runs the SDK's test harness. See [Testing](Testing). |
| `make test-harness` | host | Test-only harness build. See [Testing](Testing). |
| `make unit` | host | fader-start only: its unit tests. |
| `make clean` | | Removes the output folder. |

The Makefile flags follow the SDK Guidelines. For example, `-fvisibility=hidden` exports only `az_mod_v1_entry`, and `-Wl,--no-undefined` makes a missing function fail the build rather than the deck.

## Releases

Releases are built with `azmod-pack build` in the SDK container and attached to a [GitHub release](https://github.com/johnnycoombes/az-mods/releases) by hand. Each release is tagged `<mod>-<version>`, for example `active-loop-0.2.19`.

## Older instructions

The Active Loop README has an older *Build* section, next to its 0.1.4 notes, that shows `make CC=aarch64-linux-gnu-gcc` followed by `python3 ../../az-mods-sdk/tools/azmod_pack.py package .`. The current root README and Makefiles use `azmod-pack build`.
