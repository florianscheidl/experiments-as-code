# Experiments as code

A git repository as the shared ledger of a team's experiments. Every experiment is one
markdown file: the question, the pinned commits, the exact configuration and launch command,
where the outputs are, the results and the conclusion. People and coding agents read, write
and review these files like code.

## Why

Experiment tracking is often scattered across notebooks, chats, terminals and people's heads.
Then:

- results and the exact configurations behind them get lost, and runs can't be reproduced;
- unintended experiments go unnoticed, and analyses rest on wrong facts;
- nobody has an overview, so people miss each other's results and repeat experiments.

Keeping experiments as files in git helps with all three. Every run has a self-contained,
reviewable record that anyone can reproduce from. Coding agents can follow the same rules: they
write the checkout and launch blocks, read the other experiments before planning a new one, and
connect results across groups.

## Start

The ledger is a repository of its own. The code repositories your experiments run from sit
next to it, in the same folder.

### Option A: copy this template

1. On GitHub, click **Use this template** and create a new repository; it can be private.
   Elsewhere (GitLab, for example), create an empty repository and run:

   ```bash
   git clone https://github.com/florianscheidl/experiments-as-code.git my-experiments
   cd my-experiments
   rm -rf .git
   git init -b main
   git add -A
   git commit -m "Start the experiments ledger"
   git remote add origin <URL of your new repository>
   git push -u origin main
   ```

2. Delete the example groups, the folders `experiments/2026-12-*`, and their two lines in
   [`experiments/README.md`](experiments/README.md). They are fictional. Delete
   [`PROMPT.md`](PROMPT.md) too; it is only for option B.
3. Rewrite this README for your team: say what the repository is for, keep Workflow, Layout
   and Rules in short, and remove the parts about the template (Start, the paragraph on the
   example groups, Origin).
4. Start your first group (see [Workflow](#workflow)).

### Option B: let your coding agent set it up

Paste the prompt in [`PROMPT.md`](PROMPT.md) into a coding agent (Claude Code, Codex, Cursor,
...) running in an empty folder or a repository that will hold only the ledger. It reads this
template, asks you about your setup and writes the files for your project. Review what it wrote
before you commit.

## Workflow

1. **Plan.** Ask your agent, for example: *"Plan an experiment in
   `experiments/2026-12-learning-rate-sweep/` that repeats 002 with half the learning rate."*
   It reads the related groups, commits and pins the configuration, takes the next free number
   and fills in [`templates/experiment.md`](templates/experiment.md): the Question and the
   Reproduce section (Checkout and Launch).
2. **Check and launch.** Read the file. Launch the command written in it, or ask the agent to.
3. **Record.** Add the run IDs to Retrieve, then the Results and the Conclusion. Update the row
   in the group's index.
4. **Share.** Commit on a branch and open a merge or pull request, so others can review the
   record like code.

You can do every step by hand; the agent only saves typing and catches omissions.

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

The two example groups, [reindeer formation](experiments/2026-12-reindeer-formation/README.md)
and [sleigh aerodynamics](experiments/2026-12-sleigh-aerodynamics/README.md), show the files
filled in.

## Rules in short

The full rules are in [`AGENTS.md`](AGENTS.md).

- One file per experiment. Failed runs stay, marked `failed` with a reason.
- Commit and push the configuration before launching. Pin full commit hashes, fetched by
  repository URL and checked with `git rev-parse HEAD`.
- The launch command in the file is the command that ran.
- Before planning, read the related groups and cite what they found.
- Write for a colleague who hasn't seen your chat.
- Small plots go next to the note in `img/`; large outputs stay where they are, referenced by
  path.

## Origin

Distilled from the experiments repository of the
[WeatherGenerator](https://github.com/ecmwf/WeatherGenerator) project, where people and coding
agents record their experiments this way.
