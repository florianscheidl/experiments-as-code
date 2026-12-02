# Sleigh aerodynamics

- **Started:** 2026-12-01
- **People:** Ivy; agent elves Sprocket and Gizmo
- **Status:** active

*Fictional example group.*

## Scope

Which sleigh shape and flight height have the least aerodynamic drag on the Christmas Eve
route? Less drag means less work for the reindeer.

## Earlier work

- [Reindeer formation](../2026-12-reindeer-formation/README.md): a V-formation saves 12 % of
  the energy per reindeer against the line
  ([reindeer 002](../2026-12-reindeer-formation/002_v_formation_9_reindeer.md)). The sleigh
  flew behind the line in all sleigh runs so far; see [003](003_sleigh_behind_v_formation.md).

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
git checkout --detach 19ae3e8e5df28fb36d4e020e267318b40af47f49
git rev-parse HEAD  # must print 19ae3e8e5df28fb36d4e020e267318b40af47f49
git status --porcelain  # must print nothing
cd ..
```

Simulator `sleigher-2000` on the cluster `polar-1`, sleigh-only mode (`fly-sleigh`): the sleigh
is towed behind 9 reindeer in line formation at 120 m, seed 1. Sleigh shapes are configuration
files in `sleigher-2000/configs/sleigh/`.

## Experiments

| # | Question | Status | Result |
|---|---|---|---|
| [001](001_runner_shapes.md) | Which of three sleigh shapes has the least drag? | done | swept: drag coefficient 0.69 (flat 0.82, curved 0.74) |
| [002](002_low_flight.md) | Less drag when flying lower, at 40 m? | failed | aborted: the sleigh hit a rooftop at 58 m |
| [003](003_sleigh_behind_v_formation.md) | Does the sleigh have less drag behind a V-formation? | planned | |

## Findings so far

- The swept shape has the least drag of the three shapes tested
  ([001](001_runner_shapes.md)).
- 40 m is too low: the sleigh hit a rooftop at 58 m ([002](002_low_flight.md)). The lowest
  safe height is not known.
