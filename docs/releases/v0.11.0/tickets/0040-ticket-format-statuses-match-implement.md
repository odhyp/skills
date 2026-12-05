---
id: T-0040
title: Ticket format statuses match implement
type: fix
breaking: false
scope: templates
status: resolved
spec: none
depends_on: []
source: human
parent: none
diagrams: []
released_in: v0.11.0
---

## Context
`/contract-check` on main (3b135b1) found two places where `TICKET-FORMAT.md` disagrees with `implement` about statuses.

1. The state diagram routes an answered `needs-info` ticket through `ready-for-agent`, but implement keeps it `needs-info` until the next `/implement` sets it `in-progress`. This is the same mistake b5eb7a0 fixed in the skill text.
   - `plugins/odhyp/templates/TICKET-FORMAT.md:73`: "needs_info --> ready_for_agent: questions answered"
   - `plugins/odhyp/skills/implement/SKILL.md:24`: "say to answer them inline under `## Questions` in the ticket's file path and commit; the next `/implement` then picks it up"
   - `plugins/odhyp/skills/implement/SKILL.md:32`: "`needs-info` with every item under `## Questions` answered: set `status: in-progress` and continue."
2. The "Set by" table lets a person set `resolved` only on `ready-for-human` work. Implement's two-failures refusal tells a person to set it on an `in-progress` ticket.
   - `plugins/odhyp/templates/TICKET-FORMAT.md:60`: "human, for `ready-for-human` work done by hand"
   - `plugins/odhyp/skills/implement/SKILL.md:27`: "fix it by hand, set `status: resolved` and commit the code with the ticket file"

## Decisions that apply
- Implement's behaviour is the truth; change only the format to match it.
- The diagram replaces `needs_info --> ready_for_agent: questions answered` with `needs_info --> in_progress: answered, /implement`. Also add `in_progress --> resolved: human fixes it by hand`, so the diagram and the table agree.
- The `resolved` row of the "Set by" table also names a person finishing an `in-progress` ticket by hand after implement's two-failures refusal.
- Changing the meaning of a status or adding one is a breaking change to a locked format: don't.

## Files
- plugins/odhyp/templates/TICKET-FORMAT.md (change)

## Acceptance criteria
- [x] The diagram has no `needs_info --> ready_for_agent` edge and has a `needs_info --> in_progress` edge.
- [x] The diagram and the `resolved` row both allow a person to resolve an `in-progress` ticket.
- [x] The `needs-info` row's "Set by" still matches implement (it sets the status and clears it).
- [x] `/contract-check` no longer reports either finding.

## Out of scope
- Any change to `implement/SKILL.md`.
- Adding or renaming statuses.

## Questions

## Notes
- `TICKET-FORMAT.md`: the diagram's `needs_info --> ready_for_agent` edge became `needs_info --> in_progress: answered, /implement`; added `in_progress --> resolved: human fixes it by hand`; the `resolved` row now names a person finishing an `in-progress` ticket by hand after implement's repeated-failures refusal. The `needs-info` row was already right and is unchanged.
- `/contract-check` is user-invoked only (`disable-model-invocation`), so the last criterion was checked by reading both quoted lines against the new text, not by running it.
