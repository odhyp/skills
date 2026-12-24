---
id: T-0052
title: Implement reports saved memories the ticket makes wrong
type: fix
breaking: false
scope: skills
status: resolved
spec: none
depends_on: []
source: session-review
parent: none
diagrams: []
released_in: v0.12.0
---

## Context
`implement` keeps diagrams, specs and the glossary in step with the code (step 3,
"Keep the records true"), but never checks the agent's saved memories
(Claude Code auto-memory, `~/.claude/projects/<project>/memory/`). In the Gemi
project, T-0044 moved the database from Postgres in Docker to SQLite and was
resolved, yet the memory `skip-docker-image-builds.md` still said: "Docker is used
only for the database (`docker compose up -d db`) … Tests run against Postgres at
`127.0.0.1:5432`." It was found only by chance in a later session. A stale memory
is loaded into every session and can lead a later `implement` run to start Docker
or point tests at a database that no longer exists.

When the agent then tried to delete the memory on its own initiative
(`rm` + `sed -i` on files outside the project), Claude Code's auto-mode classifier
blocked it as an unrequested destructive action. So the fix must report and
propose, not delete silently.

## Decisions that apply
- Check in step 3: after the code works, read the memory index (`MEMORY.md`) if
  one is in context, and flag each memory that names a tool, command, service,
  path, port or setup that this ticket removed or changed.
- Never edit or delete a memory file inside `implement`. List the stale memories
  in the step 6 report, one line each (file, what is now wrong, proposed
  update or delete), and ask the user to OK the change.
- No memory in context or none affected: say nothing.
- Direct mode follows the same rule.

## Files
- plugins/odhyp/skills/implement/SKILL.md (change)

## Acceptance criteria
- [x] Step 3 of `plugins/odhyp/skills/implement/SKILL.md` has a memory bullet that follows the decisions above.
- [x] Step 6 says how stale memories are reported and that applying the change needs the user's OK.
- [x] Nothing in the skill tells the agent to write, edit or delete memory files on its own.

## Out of scope
- Checking memories in `release`, `code-review` or `session-review`.
- Fixing the stale Gemi memory itself; the user does that.

## Questions

## Notes
- Step 3 gains a **Memory** bullet: read the memory files whose `MEMORY.md` line touches the changed area, note stale ones, never write memory files. Direct mode points to it. Step 6 lists each stale memory in one line and applies a change only on the user's OK.
- Review fix now: the check reads the memory file itself, since an index line can omit the stale detail (Gemi's "Docker runs only the DB" did not mention Postgres or `127.0.0.1:5432`).
- Not checked: whether applying a memory change after the user's OK gets past Claude Code's auto-mode classifier in a real run.
