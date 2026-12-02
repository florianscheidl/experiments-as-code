# 003: V-formation, 11 reindeer

- **Date:** 2026-12-03
- **Author:** Holly (agent elf Tinsel)
- **Status:** planned

## Question

Does the energy saving of the V-formation grow with 11 reindeer instead of 9? In a longer V,
more reindeer fly in the upwash of another one.

Builds on [002](002_v_formation_9_reindeer.md) (−12 % with 9 reindeer against the line of
[001](001_line_formation.md)). The sleigh team asked for the result: their planned
[sleigh experiment 003](../2026-12-sleigh-aerodynamics/003_sleigh_behind_v_formation.md) uses
the same formation.

## Reproduce

**Where:** `polar-1`

### Checkout

Run from the folder that contains the repositories:

```bash
# sleigher-2000: holly/v11-config
cd sleigher-2000
git fetch https://example.org/north-pole/sleigher-2000.git holly/v11-config
git checkout --detach dfc8df07413df4f73ef8c9fcd698014efb68fefd
git rev-parse HEAD  # must print dfc8df07413df4f73ef8c9fcd698014efb68fefd
git status --porcelain  # must print nothing
cd ..
```

Differs from the base configuration: branch `holly/v11-config` is the base commit plus one
commit that adds `configs/v11.yml`. No code changes.

### Launch

```bash
cd sleigher-2000
uv run fly --config configs/v11.yml --seed 1 --out /scratch/elves/runs
```

`configs/v11.yml` is `configs/v9.yml` with 11 reindeer and the same opening angle.

## Next steps

- Launch, then compare the energy per reindeer with [002](002_v_formation_9_reindeer.md).
