# 003: Swept sleigh behind a V-formation

- **Date:** 2026-12-03
- **Author:** Ivy (agent elf Gizmo)
- **Status:** planned

## Question

Does the swept sleigh have less drag when the reindeer fly in a V-formation instead of the
line? All sleigh runs so far were towed behind the line.

Builds on two groups:

- Reindeer formation: the V-formation saves 12 % of the energy per reindeer against the line
  ([reindeer 002](../2026-12-reindeer-formation/002_v_formation_9_reindeer.md)). Gizmo found
  this result while reading the other groups and suggested this experiment: behind a V, the
  sleigh may fly in calmer air too. Reindeer
  [003](../2026-12-reindeer-formation/003_v_formation_11_reindeer.md) tests 11 reindeer; this
  experiment stays at 9 so that it compares with reindeer 002.
- [001](001_runner_shapes.md) of this group: the swept shape, drag coefficient 0.69 behind the
  line.

## Reproduce

**Where:** `polar-1`

### Checkout

Run from the folder that contains the repositories:

```bash
# sleigher-2000: ivy/sleigh-behind-formation
cd sleigher-2000
git fetch https://example.org/north-pole/sleigher-2000.git ivy/sleigh-behind-formation
git checkout --detach 2d549dc46c03c21bb00fa9ea3fe546dae72c1651
git rev-parse HEAD  # must print 2d549dc46c03c21bb00fa9ea3fe546dae72c1651
git status --porcelain  # must print nothing
cd ..
```

Differs from the base configuration: branch `ivy/sleigh-behind-formation` lets `fly-sleigh`
read the reindeer formation from a configuration file (`--formation`); in the base commit the
sleigh is always towed behind the line. The branch contains the formation files of the
reindeer group (`configs/line9.yml`, `configs/v9.yml`).

The branch starts from this group's base commit `19ae3e8e`, not from `3f9c2e1a`, which
reindeer 002 ran on. The reindeer part of the simulator may differ between the two.

### Launch

```bash
cd sleigher-2000
uv run fly-sleigh --config configs/sleigh/swept.yml --formation configs/v9.yml \
  --seed 1 --out /scratch/elves/runs
```

The swept sleigh of [001](001_runner_shapes.md) behind the formation of reindeer 002.

## Next steps

- Launch, then compare the drag coefficient with 0.69 from [001](001_runner_shapes.md).
- Before launching, check that the branch reproduces 0.69 behind the line
  (`--formation configs/line9.yml`), so that only the formation differs.
- After the run, compare its energy per reindeer with reindeer 002 (363 MJ). If they differ,
  the two commits simulate the reindeer differently.
