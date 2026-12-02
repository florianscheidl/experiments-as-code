# 001: Line formation, 9 reindeer (reference)

- **Date:** 2026-12-01
- **Author:** Holly (agent elf Pixel)
- **Status:** done

## Question

How much energy does each reindeer need on the Christmas Eve route in the usual line
formation? This is the reference for every other formation in this group.

Nothing related in this repository.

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
uv run fly --config configs/line9.yml --seed 1 --out /scratch/elves/runs
```

No changes: the base configuration with the line formation.

## Retrieve

| Where | Run ID | Launched |
|---|---|---|
| `polar-1` | `line9-k3x7` | 2026-12-01 |

Outputs: `/scratch/elves/runs/line9-k3x7/`. Logs: `/scratch/elves/runs/line9-k3x7/fly.log`.

## Results

| Metric | Value |
|---|---|
| Energy per reindeer | 412 MJ |
| Route time | 31.0 h |

From `summary.json` in the outputs.

## Conclusion

The reference for this group: 412 MJ per reindeer in line formation.

## Next steps

- Compare a V-formation with the same 9 reindeer: [002](002_v_formation_9_reindeer.md).
