# Experiments as code

A git repository as the shared ledger of a team's experiments. People and coding agents read, write
and review these files like code.

## Start

We recommend to keep this repository separate from the one you run code experiments from to avoid commit interference.

1. Clone the repo:

   ```bash
   git clone https://github.com/florianscheidl/experiments-as-code.git my-experiments
   ```
2. Rewrite this README for your team.
3. Start your first group (see [Workflow](#workflow)).

## Workflow

1. **Plan.** Ask your agent, for example: *"Plan an experiment in
   `experiments/2026-12-learning-rate-sweep/` that repeats 002 with half the learning rate."*
   It reads the related groups, commits and pins the configuration, takes the next free number
   and fills in [`templates/experiment.md`](templates/experiment.md): the Question and the
   Reproduce section (Checkout and Launch).
   A new group starts from [`templates/group-README.md`](templates/group-README.md), with the
   base configuration its experiments share.
2. **Check and launch.** Read the file. Launch the command written in it, or ask the agent to.
3. **Record.** Add the run IDs to Retrieve.
4. **Analysis.** Add tooling that extracts and digests results. Write conclusions about the experiments.
5. **Share.** Commit on a branch and open a merge or pull request, so others can review the
   record like code.

## Layout

```text
AGENTS.md                         rules for people and coding agents (CLAUDE.md imports it)
templates/
  experiment.md                   start of every experiment file
  group-README.md                 start of every group README
experiments/
  README.md                       one line per group
  <YYYY-MM-topic>/                one folder per group of experiments
    README.md                     scope, base configuration, index of experiments
    001_<short_description>.md    one file per experiment
```

## Rules in short

The full rules are in [`AGENTS.md`](AGENTS.md). Adapt to your needs. Here's a summary of the current rules.

- One file per experiment. Failed runs stay, marked `failed` with a reason.
- Commit and push the configuration before launching. Pin full commit hashes, fetched by
  repository URL and checked with `git rev-parse HEAD`.
- The launch command in the file is the command that ran.
- Before planning, read the experiments from related groups and connect results.
- Write for a colleague who hasn't seen your chat.
