---
id: T-0041
title: Diagnose perf tickets follow the fix-ticket rules
type: fix
breaking: false
scope: skills
status: resolved
spec: none
depends_on: [T-0039, T-0040]
source: human
parent: none
diagrams: []
released_in: v0.11.0
---

## Context
`/contract-check` on main (3b135b1) found a broken handoff. `to-tickets` writes a diagnose finding about slowness as `type: perf`, but the ticket format allows the four diagnose sections only on `fix` tickets, and `implement` starts only `fix` tickets with their failing test:

- `plugins/odhyp/skills/to-tickets/SKILL.md:30`: "**From a diagnose finding:** `type: fix` (or `perf` for slowness)"
- `plugins/odhyp/templates/TICKET-FORMAT.md:109`: "**`fix` tickets that `to-tickets` writes from a diagnose finding** add four sections"
- `plugins/odhyp/skills/implement/SKILL.md:52`: "A `fix` ticket starts with its `## Failing test to write first`"

## Decisions that apply
- A diagnose ticket is any ticket with `source: diagnose`, whatever its type (`fix` or `perf`). Both the format and implement key on that, not on `type: fix`.
- The four sections (`## Reproduction`, `## Expected / Actual`, `## Root cause`, `## Failing test to write first`) stay the same.
- The frontmatter stays as it is (it is locked).

## Files
- plugins/odhyp/templates/TICKET-FORMAT.md (change)
- plugins/odhyp/skills/implement/SKILL.md (change)

## Acceptance criteria
- [x] TICKET-FORMAT.md says that tickets `to-tickets` writes from a diagnose finding, `fix` or `perf`, add the four sections.
- [x] implement step 2 starts every diagnose ticket, `fix` or `perf`, with its `## Failing test to write first`.
- [x] The trivial-bug `fix` rule (no diagnosis, cause in one line) is unchanged.
- [ ] `/contract-check` no longer reports this finding. (Not run: user-invoked only; check at the next `/contract-check` before release.)

## Out of scope
- Any change to `diagnose` or `to-tickets`.

## Questions

## Notes
- TICKET-FORMAT.md and implement step 2 now key the four diagnose sections and the failing-test-first start on "diagnose ticket (`source: diagnose`, `fix` or `perf`)" instead of `type: fix`. The trivial-bug line is untouched. `/contract-check` is user-invoked only (`disable-model-invocation`), so it was not run here; the three quoted lines now agree, which was the whole finding.
- Fix now (review): unticked the `/contract-check` criterion, since it has not been run; it is verified at the next `/contract-check` before release.
- Findings (review):
  1. `docs/tickets/0041-diagnose-perf-tickets-follow-fix-rules.md:36`: run `/contract-check` before `/odhyp:release` and tick the last criterion.
