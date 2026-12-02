# 002: Swept sleigh at 40 m

- **Date:** 2026-12-02
- **Author:** Ivy (agent elf Sprocket)
- **Status:** failed: the sleigh hit a rooftop at 58 m; run aborted

## Question

Does the swept sleigh of [001](001_runner_shapes.md) have less drag at 40 m than at the base
height of 120 m? The air is denser lower down, but the reindeer fly in calmer air there.

Builds on [001](001_runner_shapes.md): swept shape, same simulator commit.

## Reproduce

**Where:** `polar-1`

### Checkout

Run from the folder that contains the repositories:

```bash
# sleigher-2000: main
cd sleigher-2000
git fetch https://example.org/north-pole/sleigher-2000.git main
git checkout --detach 8c4a1f0e9d2b7c6a5e3f1d0b9a8c7e6f5d4b3a21
git rev-parse HEAD  # must print 8c4a1f0e9d2b7c6a5e3f1d0b9a8c7e6f5d4b3a21
git status --porcelain  # must print nothing
cd ..
```

Differs from the base configuration: a later commit on `main` that adds
`configs/sleigh/swept_40m.yml`. No code changes.

### Launch

```bash
cd sleigher-2000
uv run fly-sleigh --config configs/sleigh/swept_40m.yml --seed 1 --out /scratch/elves/runs
```

`configs/sleigh/swept_40m.yml` is `configs/sleigh/swept.yml` with a flight height of 40 m.

## Retrieve

| Where | Run ID | Launched |
|---|---|---|
| `polar-1` | `swept40-p5t6` | 2026-12-02 |

Logs: `/scratch/elves/runs/swept40-p5t6/fly.log`. No other outputs.

## Results

The simulator aborted after 2.3 h of route time with `CollisionError: rooftop at 58 m`
(`fly.log`, last line). No drag value.

## Conclusion

40 m is too low for this route: the sleigh hit a rooftop at 58 m. How low it can fly is not
known, because the run doesn't tell the height of the highest rooftop on the route.

## Next steps

- Find the height of the highest rooftop on the route before trying another flight height.
