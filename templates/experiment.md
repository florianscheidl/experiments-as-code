<!--
NEW EXPERIMENT FILE

1. Copy this file to experiments/<group>/<NNN>_<short_description>.md, with NNN the next free
   three-digit number in the group.
2. Replace every <placeholder>. Delete sections that don't apply instead of leaving them empty.
   A planned experiment has Question, Reproduce and Next steps. Add Retrieve right after
   launching, Results and Conclusion once the outputs exist.
3. The Checkout block must match the group README's "Base configuration". Change a repository's
   branch or commit only if this experiment deliberately differs, and say why below the block.
4. Commit and push every configuration file and code change the launch needs before you pin
   the commit (AGENTS.md, "Planning an experiment").
5. Add a row for this experiment to the group README's index.
6. Delete this comment.
-->

# <NNN>: <Short title: what is measured, scale, key setting>

- **Date:** <YYYY-MM-DD>
- **Author:** <name> (<agent>, if an agent planned, ran or wrote parts of it)
- **Status:** <planned | running | done | failed (one-line reason)>

## Question

<What does this experiment answer, and why does it matter? One or two sentences.>

<What it builds on: related experiments in this repository, with links. "Nothing related" if
there is nothing.>

## Reproduce

**Where:** `<machine, cluster or laptop>`

### Checkout

Run from the folder that contains the repositories:

```bash
# <repository>: <branch>
cd <repository>
git fetch <repository URL that everyone can fetch from> <branch>
git checkout --detach <full 40-character commit hash>
git rev-parse HEAD  # must print <full 40-character commit hash>
git status --porcelain  # must print nothing
cd ..
```

### Launch

```bash
cd <repository>
<the exact command that runs, with every option and configuration path>
```

<What differs from the base configuration, and why. "No changes" for a plain base run.>

## Retrieve

| Where | Run ID | Job ID | Launched |
|---|---|---|---|
| `<machine>` | `<run id>` | `<job id>` | <YYYY-MM-DD> |

Outputs: `<path>`. Logs: `<path>`.

<One row per run. Drop the Job ID column if runs don't go through a batch scheduler.>

## Results

| Metric | Value |
|---|---|
| <metric> | <value> |

<Where the numbers come from: file, log line, plot.>

## Conclusion

<What the results mean and whether they answer the Question. Separate what was measured from
what you think it means.>

## Next steps

- <Follow-up experiment or open question>
