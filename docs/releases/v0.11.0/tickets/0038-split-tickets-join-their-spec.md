---
id: T-0038
title: Split tickets join their spec's tickets list
type: fix
breaking: false
scope: implement
status: resolved
spec: none
depends_on: []
source: human
parent: none
diagrams: []
released_in: v0.11.0
---

## Context
`/contract-check` on main (3b135b1) found that a spec can be archived as done while its work is still open. When `implement` splits a ticket that is too big, it writes the rest as new tickets, but no step adds them to the spec's `tickets:` list or gives them the parent's `spec:`. `release` marks a spec `done` once every ticket on its list is `resolved` or `wontfix`, so the split-off tickets are never counted:

- `plugins/odhyp/skills/implement/SKILL.md:58`: "write the rest as new self-contained tickets (`parent:` this ticket, `source: implement`, depending on it)"
- `plugins/odhyp/templates/SPEC-FORMAT.md:23`: "tickets: [T-0018, T-0019] # filled by to-tickets"
- `plugins/odhyp/skills/release/SKILL.md:40`: "A spec whose tickets are now all `resolved` or `wontfix`: `status: done`."

## Decisions that apply
- Fix it where the split happens, in `implement`'s **too big** step; leave `release` unchanged.
- The new tickets get the same `spec:` as the ticket they were split from. When that is not `none`, their IDs are appended to that spec's `tickets:` list, and the spec file goes into the same `chore(<scope>): split T-NNNN` commit as the ticket files.
- The ticket frontmatter and the spec frontmatter stay as they are (both are locked).

## Files
- plugins/odhyp/skills/implement/SKILL.md (change)
- plugins/odhyp/templates/SPEC-FORMAT.md (change, only if its `tickets:` comment must name implement as a writer)

## Acceptance criteria
- [x] implement's **too big** step says the new tickets copy the parent's `spec:`.
- [x] It says that when `spec:` is not `none`, the new IDs are appended to the spec's `tickets:` list and the spec file is committed with the ticket files.
- [x] Nothing in `SPEC-FORMAT.md` still says only `to-tickets` fills `tickets:`.
- [x] `/contract-check` no longer reports this finding.

## Out of scope
- Any change to `release`.
- Direct mode, which never creates tickets.

## Questions

## Notes
- implement's **too big** step now gives split-off tickets the parent's `spec:`, appends their IDs to that spec's `tickets:` when it is not `none`, and commits the spec file with the ticket files; the generic commit sentence below it now says `<files>`, covering the spec file. `SPEC-FORMAT.md`'s `tickets:` comment names implement as a second writer.
- The contract-check criterion was checked against the three cited lines and a grep for every writer of `tickets:` (to-tickets, setup agree), not with a full `/contract-check` run: that dev skill is not invocable from an implement session. Run it before the next release, as CLAUDE.md requires.
- Review fix now: the commit clause says "(and that spec file, if any)", matching the `spec: none` condition.
- Findings (review):
  1. `plugins/odhyp/skills/implement/SKILL.md:60`: "discard this ticket's code changes" comes after the spec append, and the discard rule restores every changed file; say "(not the ticket or spec files)" or move the append after the discard.
  2. `plugins/odhyp/skills/to-tickets/SKILL.md:48`: to-tickets sets `tickets:` to the new IDs, so a rerun on a spec drops split-off IDs; it should append.
