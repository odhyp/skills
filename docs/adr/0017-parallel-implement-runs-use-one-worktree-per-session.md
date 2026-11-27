# Parallel implement runs use one worktree per session

To build several tickets at once, run each `implement` session in its own git worktree, on its own branch, started with an explicit `T-NNNN`; the user merges each branch into `main` by hand. The skills get no lock, claim step or merge step for this. In one shared working tree, parallel runs break: a bare `/implement` picks the `in-progress` ticket first, so a second session resumes the first one's ticket; the dirty-tree refusal stops every session but the first; and `code-review` judges, and step 5 commits, the whole uncommitted diff, so each ticket would be reviewed and committed with the other sessions' code. A worktree gives each run its own tree, diff and commits, so ADR-0016's known state holds in each one without any change to the skills.

## Considered options

- A claim or lock in `implement` (a committed `in-progress`, a lock file, or a new status): it needs shared state across sessions, a commit nobody pushes, or a change to the locked ticket format, and worktrees make it unnecessary.
- A merge step in `implement` or a new skill: tickets that don't block each other often still edit the same files (in this repo, mostly the same `SKILL.md`), and merge conflicts in skill text need a person to resolve them.

## Consequences

- Run tickets in parallel only when they touch different files; `depends_on` tracks order, not file overlap.
- Each parallel session names its ticket; a bare `/implement` in every worktree would pick the same lowest `ready-for-agent` ticket.
- Merged text that resolved a conflict was never reviewed by `code-review`.
