# Installing Mods

## From the deck (recommended)

[johnnycoombes/az-mods](https://github.com/johnnycoombes/az-mods) is listed in the official AZ-MODS community index, [Kyle-Hosman/az-mods-index](https://github.com/Kyle-Hosman/az-mods-index). So every XDJ-AZ running AZ-MODS shows it by default, with nothing to add.

1. Open **Mod Menu > Community Mods** on the deck.
2. Under **Repositories**, find **johnnycoombes/az-mods**.
3. In **Browse**, pick the mod you want and install it.
4. Press **Allow** if the deck asks about a new build.
5. Press **Reload now**.

The index only lists the repository. The mods themselves come from this repository's [GitHub releases](https://github.com/johnnycoombes/az-mods/releases).

## Requirements

- **Firmware:** XDJ-AZ 2.00 or 2.01 only (tag `ep147-9e9454e357389ece`). The deck won't load the mods on any other firmware.
- **AZ-MODS:** 1.2.3 or newer (`min_core` in each manifest).

## After installing

| Mod | Next steps |
|---|---|
| [Active Loop Picker](Active-Loop) | The **Active Loop** row is on by default. See [Active Loop Options](Active-Loop-Options). |
| [Custom Tempo Range](Tempo-Range) | Both remap rows are on by default. Turn the `bpm2dp` mod off while it's on. |
| [Fader Start](Fader-Start) | **Off by default.** Switch the **Fader Start** row on, press PLAY once per deck, and press LOOP once to teach the loop exit. |

## The repository index (`azmods-repo.json`)

The repository root holds `azmods-repo.json`, the index AZ-MODS reads to list the mods. For each mod it records:

- `id`, `name`, `version` and `author`
- `summary` and `description`
- the `package` (`.azmod`) and `icon` URLs on the matching GitHub release, plus the package `sha256` and `size`
- `firmware`, `min_core`, `hooks`, `category` and `license`
- `beta` (Fader Start only)

The versions listed there match each mod's own `azmod.json`:

| Mod | `azmods-repo.json` | `azmod.json` | Release tag |
|---|---|---|---|
| active-loop | 0.2.19 | 0.2.19 | `active-loop-0.2.19` |
| tempo-range | 0.1.21 | 0.1.21 | `tempo-range-0.1.21` |
| fader-start | 0.0.7 (`beta: true`) | 0.0.7 (`beta: true`) | `fader-start-0.0.7` |

## Packages

| Mod | Package | Size (bytes) | sha256 |
|---|---|---|---|
| Active Loop Picker 0.2.19 | `active-loop-0.2.19.azmod` | 303752 | `e2e4214f07f6f6a37fd08c9da09d7e8727c25f09bed6e5e08ab0b014fe8028f0` |
| Custom Tempo Range 0.1.21 | `tempo-range-0.1.21.azmod` | 65994 | `a75da7696e250001295a01851c96ede7058336979bff626289682dc273519d77` |
| Fader Start 0.0.7 | `fader-start-0.0.7.azmod` | 94159 | `1c66c0ef505b5d745aa25c9a682e4bc92ac593674045b3b681928f0a9b497656` |

The sizes and hashes are from `azmods-repo.json`. Releases are built with `azmod-pack build` in the SDK container (`az-mods-sdk:1`) and attached to a GitHub release by hand.

## Safety

Mods run with full access to the deck. Install only what you trust, and keep a spare stick for trying new mods.
