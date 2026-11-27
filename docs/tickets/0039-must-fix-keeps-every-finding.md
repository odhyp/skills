---
id: T-0039
title: A MUST-FIX review keeps every finding in the ticket
type: fix
breaking: false
scope: implement
status: ready-for-agent
spec: none
depends_on: [T-0038]
source: human
parent: none
diagrams: []
released_in:
---

## Context
`/contract-check` on main (3b135b1) found that `implement` breaks ADR-0016. On a MUST-FIX verdict, ticket mode writes only the Critical and High findings to the ticket. The Medium and Low findings exist only in chat and are lost on `/clear`:

- `plugins/odhyp/skills/implement/SKILL.md:78`: "Add one `Must-fix (review):` entry under `## Notes` for this run, listing each Critical and High finding"
- `docs/adr/0016-implement-leaves-a-known-state-after-every-run.md:3`: "Every finding and every reason for stopping is written to the ticket, never only to chat."

## Decisions that apply
- ADR-0016: every finding and every reason for stopping is written to the ticket, never only to chat.
- On a MUST-FIX verdict in ticket mode, the review's open non-blocking findings also go under `## Notes` as `Findings (review):`, with each `path:line`, numbered as step 6 numbers them (the same shape the PASS branch already uses).
- `Must-fix (review):` keeps its meaning (one entry per failed run, Critical and High only), so the two-failures refusal in step 1 still counts correctly.
- Direct mode is unchanged: it has no ticket, and it already tells the user that `/clear` loses the findings.

## Files
- plugins/odhyp/skills/implement/SKILL.md (change)

## Acceptance criteria
- [ ] Step 4's MUST-FIX branch in ticket mode writes the review's Medium and Low findings under `## Notes` as `Findings (review):`.
- [ ] A second review's MUST-FIX keeps the first review's `Findings (review):` entry and continues its numbering.
- [ ] The step 1 refusal still counts only `Must-fix (review):` and `Blocked:` entries.
- [ ] `/contract-check` no longer reports this finding.

## Out of scope
- Changing what counts as blocking.
- `code-review` itself.

## Questions

## Notes
