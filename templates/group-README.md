<!--
NEW EXPERIMENT GROUP

1. Copy this file to experiments/<YYYY-MM-topic>/README.md.
2. Replace every <placeholder>. Delete sections that don't apply.
3. Add one line for the group to experiments/README.md.
4. Delete this comment.
-->

# <Topic>

- **Started:** <YYYY-MM-DD>
- **People:** <names>
- **Status:** <active | paused | closed (once no more experiments are planned; one line on
  the outcome)>

## Scope

<The question this group of experiments works on, and why. Two or three sentences.>

## Earlier work

<Related groups and experiments in this repository, and outside sources, each with a link and
the finding that matters here. "Nothing related" if there is nothing.>

## Setup

<One-time steps someone needs before reproducing any experiment of this group: repositories
to clone, accounts, environment. Code blocks that can be copied as they are. Clone with the
default folder names: the Checkout blocks `cd` into them.>

## Base configuration

Experiments use this configuration unless their file says otherwise. Run from the folder that
contains the repositories:

```bash
# <repository>: <branch>
cd <repository>
git fetch <repository URL that everyone can fetch from> <branch>
git checkout --detach <full 40-character commit hash>
git rev-parse HEAD  # must print <full 40-character commit hash>
git status --porcelain  # must print nothing
cd ..
```

<What the base configuration is: which configuration file, which data, which scale.>

## Experiments

| # | Question | Status | Result |
|---|---|---|---|
| [001](001_<short_description>.md) | <question in one line> | <planned / running / done / failed> | <one-line result> |

## Findings so far

<Optional. A few bullets with what the group has learned, each linking to the experiments it
comes from. Update it when a result changes the picture.>
