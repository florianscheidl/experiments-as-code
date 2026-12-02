# 001: Drag of three sleigh shapes

- **Date:** 2026-12-01
- **Author:** Ivy (agent elf Sprocket)
- **Status:** done

## Question

Which of the three sleigh shapes in the simulator has the least aerodynamic drag: flat,
curved or swept? The answer sets the shape for the following experiments of this group.

Nothing related in this repository.

## Reproduce

**Where:** `polar-1`

### Checkout

Run from the folder that contains the repositories:

```bash
# sleigher-2000: main
cd sleigher-2000
git fetch https://example.org/north-pole/sleigher-2000.git main
git checkout --detach 19ae3e8e5df28fb36d4e020e267318b40af47f49
git rev-parse HEAD  # must print 19ae3e8e5df28fb36d4e020e267318b40af47f49
git status --porcelain  # must print nothing
cd ..
```

### Launch

```bash
cd sleigher-2000
for shape in flat curved swept; do
  uv run fly-sleigh --config configs/sleigh/$shape.yml --seed 1 --out /scratch/elves/runs
done
```

No changes: the base configuration with each of the three shapes.

## Retrieve

| Where | Run ID | Launched |
|---|---|---|
| `polar-1` | `flat-9q2w` | 2026-12-01 |
| `polar-1` | `curved-4m8z` | 2026-12-01 |
| `polar-1` | `swept-7c1d` | 2026-12-01 |

Outputs: one folder per run in `/scratch/elves/runs/`, named after the run ID, each with its
log `fly.log`.

## Results

| Shape | Drag coefficient |
|---|---|
| flat | 0.82 |
| curved | 0.74 |
| swept | 0.69 |

From `summary.json` in each run's outputs.

## Conclusion

The swept shape has the least drag, 16 % less than the flat one. Following experiments of this
group use it.

## Next steps

- Does flying lower reduce drag further? [002](002_low_flight.md).
