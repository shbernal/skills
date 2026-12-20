---
name: ephemeral-plan
description: use when starting a big structured task with sequential steps, or when working with ephemeral plan files, directories or follow-ups
---

# EPHEMERAL PLAN

An ephemeral plan is a dir named `EPHEMERAL-PLAN-{TOPIC}` holding the implementation steps for a large task, as markdown files with the format `NN-{NAME-OF-THE-PHASE}`.

Once a slice of the plan is implemented, it is removed and the implementation spec is distilled into documentation. Do not document unrealized goals. Treat the plan as resumable working memory.

The plan is implemented step by step. You read only the file for the step you are implementing. Steps are clearly delimited and allow focused commits.

Each step file is independent from the others and self-contained. When a step file is finished, you give a small summary to the user.

When you commit, the plan internals and labels do not go in commit messages ("Phase 2","Step 3", "Batch 4"): they die with the plan. State what was implemented on its own terms. Same rule for code comments and documentation.

The plan is not your personal changelog where you ramble about what you implemented. It is meant to be **deleted**.

# FOLLOW UPS

The `FOLLOW-UPS-{TOPIC}/` directory is meant for remarks during implementation. It goes on the repo root and is git excluded as well. Each entry is its own markdown file in it.

Side quests that go in `FOLLOW-UPS-{TOPIC}/`:
- Issues unrelated to the core of the implementation: bugs, refactors over a part of the codebase that could be beneficial, duplications, code smells
- Feature and ideas that are unblocked by this new implementation or improvements in the repo tooling
- Upstream issues that we could raise to the maintainers on GitHub

**Write them down and keep going.** Don't take the side quest over the main task.

If the discovery genuinely blocks the step you are on, it is an obstacle. Depending on the size of it, handle it or stop and ask.

Each entry is a file named after a short kebab-case ID naming the issue, not its place in the list: `stale-lockfile.md`, `com-release-leak.md`. The ID is a handle for talking about the entry and for cross-referencing between entries — it is not an order and not a queue. Never number them, never rename to reorder, never reuse an ID once its file is gone. If an entry drifts far enough that its ID lies, write a new file and delete the old one.

The IDs, as well as mentions of the follow ups directory, do not appear in commit messages.

`FOLLOW-UPS-{TOPIC}/` outlives the plan, but it is ephemeral as well. Follow up entries are deleted and distilled into documentation as soon as they are implemented or dismissed. It is not a checklist nor a journal: don't mark entries as done nor comment about what you implemented. Once an entry's status is decided (implemented or dismissed), delete its file. When no entry is left, remove the directory.

The directory holds a `README.md` restating its principles (ephemeral, one file per entry, no mention in commits). It is not an entry: when it is the only file left, the directory goes.

# Git exclude policy

Both the ephemeral plan and follow ups directories are kept excluded from git with `.git/info/exclude` (not `.gitignore`).

Better use a glob so further directories are automatically excluded as well: `/EPHEMERAL-PLAN-*/` and `/FOLLOW-UPS-*/`
