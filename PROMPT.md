# Setup prompt

Paste everything below the line into a coding agent that runs in the folder where your
experiments ledger should live: an empty folder, or a repository that holds only the ledger.

---

Set up an "experiments as code" ledger in this folder, following the template repository
https://github.com/florianscheidl/experiments-as-code.

The ledger is a git repository of its own; the code repositories that experiments run from sit
next to it. If this folder is one of those code repositories, stop and tell me.

1. Read these files of the template: `README.md`, `AGENTS.md`, `templates/experiment.md`,
   `templates/group-README.md`, `experiments/README.md`, and one example group in
   `experiments/`. If you can't access them, stop and tell me.
2. Ask me, in one message:
   - which code repositories the experiments run from (URLs everyone can fetch from, and the
     usual branch);
   - where experiments run (laptop, cluster, cloud) and how a run is launched;
   - where outputs and logs end up, and what identifies a run (run ID, job ID, ...);
   - the topic of the first experiment group, and who works on it.
   Wait for my answers. If you can't ask questions here, use placeholders for everything you
   would have asked.
3. Copy `AGENTS.md`, `templates/experiment.md` and `templates/group-README.md` word for word.
   Then change only what is specific to my project: in the templates, the Checkout block (my
   repositories and their URLs) and the Launch block (the form of my launch commands), and
   drop the Job ID column if my runs don't go through a batch scheduler. Leave the rules in
   `AGENTS.md` as they are.
4. Create:
   - `CLAUDE.md` with the single line `@AGENTS.md`;
   - `experiments/README.md`, with one line for my first group;
   - `experiments/<YYYY-MM-topic>/README.md` for my first group, from the group template;
   - `README.md` for my team, at most 30 lines: what the repository is for, that the rules
     are in `AGENTS.md`, and how to start a new experiment.
   Don't copy the example groups or this prompt. Where you don't know something, such as a
   commit hash, keep the placeholder.
5. If a file you would create already exists, don't overwrite it: show me the difference and
   ask.
6. If this folder is not a git repository, run `git init -b main`. Don't commit or push.
7. List the files you wrote and every placeholder left in them.
