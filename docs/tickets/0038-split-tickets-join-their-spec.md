---
id: T-0038
title: Split tickets join their spec's tickets list
type: fix
breaking: false
scope: implement
status: ready-for-agent
spec: none
depends_on: []
source: human
parent: none
diagrams: []
released_in:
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
- [ ] implement's **too big** step says the new tickets copy the parent's `spec:`.
- [ ] It says that when `spec:` is not `none`, the new IDs are appended to the spec's `tickets:` list and the spec file is committed with the ticket files.
- [ ] Nothing in `SPEC-FORMAT.md` still says only `to-tickets` fills `tickets:`.
- [ ] `/contract-check` no longer reports this finding.

## Out of scope
- Any change to `release`.
- Direct mode, which never creates tickets.

## Questions

## Notes
