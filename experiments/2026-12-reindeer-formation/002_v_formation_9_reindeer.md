# 002: V-formation, 9 reindeer

- **Date:** 2026-12-02
- **Author:** Holly (agent elf Tinsel)
- **Status:** done

## Question

Does a V-formation save energy per reindeer on the Christmas Eve route, compared with the line
formation of [001](001_line_formation.md)? Migrating birds save energy this way, because each
one flies in the upwash of the one in front.

Builds on [001](001_line_formation.md): same simulator commit, reindeer, route and seed; only
the formation differs.

## Reproduce

**Where:** `polar-1`

### Checkout

Run from the folder that contains the repositories:

```bash
# sleigher-2000: main
cd sleigher-2000
git fetch https://example.org/north-pole/sleigher-2000.git main
git checkout --detach 3f9c2e1a37dfe702393e0fa6c8bbc2a299e490bb
git rev-parse HEAD  # must print 3f9c2e1a37dfe702393e0fa6c8bbc2a299e490bb
git status --porcelain  # must print nothing
cd ..
```

### Launch

```bash
cd sleigher-2000
uv run fly --config configs/v9.yml --seed 1 --out /scratch/elves/runs
```

`configs/v9.yml` puts the 9 reindeer in a V with an opening angle of 70°. Everything else is
the base configuration.

## Retrieve

| Where | Run ID | Launched |
|---|---|---|
| `polar-1` | `v9-a1b2` | 2026-12-02 |

Outputs: `/scratch/elves/runs/v9-a1b2/`. Logs: `/scratch/elves/runs/v9-a1b2/fly.log`.

## Results

| Metric | 001 line | 002 V | Change |
|---|---|---|---|
| Energy per reindeer | 412 MJ | 363 MJ | −12 % |
| Route time | 31.0 h | 30.6 h | −1 % |

From `summary.json` in both runs' outputs.

## Conclusion

The V-formation saves 12 % of the energy per reindeer at about the same route time. One run
each: the run-to-run spread is not known yet.

## Next steps

- Does the saving grow with more reindeer? [003](003_v_formation_11_reindeer.md), 11 reindeer.
- Repeat 001 and 002 with two more seeds to measure the spread.
