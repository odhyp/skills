---
id: T-0039
title: A MUST-FIX review keeps every finding in the ticket
type: fix
breaking: false
scope: implement
status: resolved
spec: none
depends_on: [T-0038]
source: human
parent: none
diagrams: []
released_in: v0.11.0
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
- [x] Step 4's MUST-FIX branch in ticket mode writes the review's Medium and Low findings under `## Notes` as `Findings (review):`.
- [x] A second review's MUST-FIX keeps the first review's `Findings (review):` entry and continues its numbering.
- [x] The step 1 refusal still counts only `Must-fix (review):` and `Blocked:` entries.
- [ ] `/contract-check` no longer reports this finding.

## Out of scope
- Changing what counts as blocking.
- `code-review` itself.

## Questions

## Notes
- Step 4's MUST-FIX branch now also writes the review's open non-blocking findings as `Findings (review):`, numbered as in step 6, into the existing entry when there is one. A second review's findings are already written by the PASS branch before its verdict is acted on, so the MUST-FIX branch notes they are already there instead of adding them twice.
- Step 1's refusal is unchanged and still counts only `Must-fix (review):` and `Blocked:` entries.
- AC 4 left unchecked: `/contract-check` is user-invoked only (`disable-model-invocation: true`), so the agent could not run it. The SKILL.md:78 line it flagged now records every finding, matching ADR-0016; run `/contract-check` before `/odhyp:release` to confirm.
- Fix now (review): the PASS branch's first `Findings (review):` write now also goes into an existing entry and continues its numbering, so a resumed run after a MUST-FIX does not start a second list at 1.
- Findings (review):
  1. `plugins/odhyp/skills/implement/SKILL.md:79`: chat numbering starts at 1 while the ticket's `Findings (review):` continues from an earlier run, so `/implement N` and the ticket can name different findings. Say the chat numbers carry on from the existing entry.
  2. `plugins/odhyp/skills/implement/SKILL.md:78`: a finding a MUST-FIX saved and a resumed run's review raises again is saved twice under two numbers. Needs a replace-or-merge rule (own ticket).
  3. `docs/tickets/0039-must-fix-keeps-every-finding.md:35`: AC 4 stays unchecked until the user runs `/contract-check`.
