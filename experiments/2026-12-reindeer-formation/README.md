# Reindeer formation

- **Started:** 2026-12-01
- **People:** Holly; agent elves Tinsel and Pixel
- **Status:** active

*Fictional example group.*

## Scope

How much energy does each reindeer need on the Christmas Eve route, depending on the
formation? A lower energy per reindeer means a longer route without a stop at the North Pole.

## Earlier work

Nothing related in this repository.

## Setup

Clone the simulator next to this repository:

```bash
git clone https://example.org/north-pole/sleigher-2000.git
```

## Base configuration

Experiments use this configuration unless their file says otherwise. Run from the folder that
contains the repositories:

```bash
# sleigher-2000: main
cd sleigher-2000
git fetch https://example.org/north-pole/sleigher-2000.git main
git checkout --detach 3f9c2e1a37dfe702393e0fa6c8bbc2a299e490bb
git rev-parse HEAD  # must print 3f9c2e1a37dfe702393e0fa6c8bbc2a299e490bb
git status --porcelain  # must print nothing
cd ..
```

Simulator `sleigher-2000` on the cluster `polar-1`: the full Christmas Eve route, 9 reindeer,
seed 1. Formations are configuration files in `sleigher-2000/configs/`.

## Experiments

| # | Question | Status | Result |
|---|---|---|---|
| [001](001_line_formation.md) | Energy per reindeer in the usual line formation? | done | 412 MJ per reindeer (reference) |
| [002](002_v_formation_9_reindeer.md) | Does a V-formation of 9 reindeer save energy? | done | 363 MJ, −12 % against 001 |
| [003](003_v_formation_11_reindeer.md) | Does the saving grow with 11 reindeer in V-formation? | planned | |

## Findings so far

- The V-formation saves 12 % of the energy per reindeer against the line
  ([002](002_v_formation_9_reindeer.md) against [001](001_line_formation.md)), one run each.
