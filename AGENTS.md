# Instructions for coding agents

This repository is a ledger of experiments. Every experiment is one markdown file: what was
asked, exactly what ran (pinned commits, committed configuration, the launch command), where
the outputs are, what came out and what it means. You help a person plan, launch and record
experiments here. People and other agents will rely on what you write, often months later.

## Before you plan a new experiment

1. Read [`experiments/README.md`](experiments/README.md) and the README of every group that
   could be related, including groups by other people. Open the experiment files they point to
   when they look relevant.
2. In the new experiment's **Question** section, cite what you found, with links: results to
   build on, settings that worked, failed attempts, open questions. If nothing related exists,
   say so in one line.
3. If you are unsure which group the experiment belongs to, ask the person you work for.

## Where files go

- **Group:** `experiments/<YYYY-MM-topic>/`, kebab-case, for example
  `experiments/2026-12-learning-rate-sweep/`. A new group starts from
  [`templates/group-README.md`](templates/group-README.md) as its `README.md`, and gets one
  line in [`experiments/README.md`](experiments/README.md).
- **Experiment:** one file per experiment, also for repetitions:
  `experiments/<group>/<NNN>_<short_description>.md`, with `NNN` the next free three-digit
  number in the group. Start from [`templates/experiment.md`](templates/experiment.md) and
  follow the comment at its top.
- **Numbers:** take the next free number on the latest main branch of this ledger repository
  (`git fetch`, then look at its default branch, usually `origin/main`), not only on your
  branch. If someone else takes the same number before you
  merge, the later experiment moves to the next free number, and its links move with it.
- **Index:** every experiment has a row in its group README's index table. Update the row
  whenever the status or the result changes.
- A group may use subfolders once it has many experiments; its README says how.

## Status and date

- **Status:** `planned` (file written, not launched) → `running` (launched) → `done` (results
  recorded) or `failed` (with a one-line reason, for example `failed: out of memory at step
  120`). In the index, the Status column has the bare word; the reason goes into the Result
  column.
- **Date:** the day the file was written. The launch date goes into the Retrieve table.
- One experiment can have several runs (seeds, repetitions, a small sweep): one row per run in
  the Retrieve table. Use a new experiment when the question changes.

## Planning an experiment, in this order

0. **New group only:** pin the group's base configuration in its README first (see
   [`templates/group-README.md`](templates/group-README.md)), so its experiments can refer to
   it.
1. **Configuration and code first.** Commit every configuration file the launch reads, and any
   code change, to a branch of the code repository, and push it, so that others can fetch it.
   Ask the person you work for before you push to a repository others use.
2. **Pin the pushed commit.** Take the full hash from `git rev-parse HEAD` in that checkout;
   never type it from memory. Write the Checkout block with it.
3. **Write the launch command** into the file: every option and configuration path.
4. **Add the index row** with status `planned`.

## Reproducibility rules

- **Pin full commit hashes**, never only a branch name. Each Checkout block ends with
  `git rev-parse HEAD` and the hash it must print, then `git status --porcelain`, which must
  print nothing.
- **Fetch by repository URL**, not by a remote name such as `origin`: remote names differ
  between people. Use a URL that everyone who reproduces the experiment can fetch from. A
  local path is fine while you work alone; switch to a hosted URL once others reproduce.
- **Never rebase, force-push or delete a branch that an experiment pins.** Its commit must stay
  reachable.
- **Nothing uncommitted.** Uncommitted configuration makes a run unreproducible. If part of the
  configuration can't live in git, write it into the experiment file in full.
- **The launch command in the file is the command that ran.** Run exactly what the file says.
  If you change the command, change the file.
- Record anything else the result depends on: environment variables, modules, hardware,
  random seeds.

## Launching and recording

- Launch only when the person you work for asks you to.
- Right after launching, set the status to `running`, in the file and in the index row, and
  write the run IDs and the launch date into the **Retrieve** table.
- Report only numbers you read from outputs or logs, and say where they come from. Mark
  estimates as estimates. Don't fill in Results for a run whose outputs you haven't seen.
- Results come first, as numbers. The Conclusion says what they mean and whether they answer
  the Question. Keep what was measured apart from what you conclude, and don't conclude more
  than the runs show.
- Keep failed or aborted runs: status `failed` with a one-line reason, and keep the index row.
  This saves others from repeating dead ends.
- Don't change other people's results or conclusions. If you disagree, say so in your own
  experiment file and link to theirs.

## Writing for the reader

- Write for a colleague who has not seen your conversation. No "as discussed", "the earlier
  run" or "the fix above": name the experiment, link the file, give the path.
- Spell out abbreviations once. Prefer tables for numbers and short sentences for the rest.
- Say what is known, what is assumed and what is open. Don't pad.

## Images and large files

- Small plots (PNG, under about 1 MB) go into an `img/` folder next to the note and are
  linked with a relative path and a real description:
  `![Validation loss of run a1b2 against the baseline](img/loss.png)`.
- Data, checkpoints, logs and other large outputs stay where the run wrote them. The note
  gives the path, the size and, for files others will rely on, a checksum
  (`sha256sum <file>`).

## Git in this repository

- Work on a branch, for example `notes/<topic>`.
- Don't commit or push in this repository, and don't open a merge or pull request, unless the
  person you work for asks. (Committing configuration in the code repositories is part of
  planning; see above.)
