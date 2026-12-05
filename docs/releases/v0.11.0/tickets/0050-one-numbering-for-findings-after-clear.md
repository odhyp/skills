---
id: T-0050
title: One numbering for findings, also after clear
type: fix
breaking: false
scope: skills
status: resolved
spec: none
depends_on: []
source: human
parent: none
diagrams: []
released_in: v0.11.0
---

## Context
`/contract-check` found two broken handoffs in how findings are numbered and picked.

1. Findings saved in a ticket cannot be picked after `/clear`:
   - `plugins/odhyp/skills/implement/SKILL.md:81`: "the count, in the ticket and in chat alike, starts after its highest number, so `N` names the same finding in both"
   - `plugins/odhyp/skills/implement/SKILL.md:44`: "Restate the selected finding(s) from this session"
   - `plugins/odhyp/skills/to-tickets/SKILL.md:14`: "findings selected from this conversation, from `session-review`, `code-review` or `diagnose`"

   In a fresh session, `/implement N` or `/to-tickets N` looks only at the conversation, so it finds nothing or picks the wrong finding, although the ticket's `Findings (review):` entry holds it.
2. There are two numberings for the same review findings:
   - `plugins/odhyp/skills/code-review/SKILL.md:55`: "### 1. ★ RECOMMENDED — <title>  `High`  `path:line`"
   - `plugins/odhyp/skills/implement/SKILL.md:81` (above)
   - `plugins/odhyp/skills/to-tickets/SKILL.md:14`: "(e.g. `$ARGUMENTS` = `2` or `1,3`)"

   code-review's own `### 2.` and implement's renumbered finding 2 are both in the conversation, and `to-tickets 2` does not say which list it means.

## Decisions that apply
- A bare `N` names a finding in the most recent numbered findings list in this conversation. After an implement run, that list is implement's own step 6 report, which supersedes code-review's numbering.
- `/implement T-NNNN N` and `/to-tickets T-NNNN N` (N = `2`, `1,3` or `all`) pick findings from that ticket's `Findings (review):` entry, so they work after a `/clear`. Lines marked `(fixed)` are skipped.
- `/implement T-NNNN N` runs in direct mode on those findings (`T-` followed by a finding selection is not ticket mode), and its commit carries `Refs: T-NNNN`, as direct mode already does for findings from that ticket's review.
- implement's step 6 report and its MUST-FIX message name both forms: `/implement N` now, `/implement T-NNNN N` after a `/clear`.

## Files
- plugins/odhyp/skills/implement/SKILL.md (change)
- plugins/odhyp/skills/to-tickets/SKILL.md (change)

## Acceptance criteria
- [x] implement's mode rule and direct mode accept `T-NNNN N` and read the findings from that ticket's `Findings (review):` entry.
- [x] to-tickets' Input accepts `T-NNNN N` the same way, with `source: code-review` and `parent: T-NNNN`.
- [x] Both skills say a bare `N` means the most recent numbered findings list, and that implement's report supersedes code-review's.
- [ ] `/contract-check` no longer reports these two findings.

## Out of scope
- Changing code-review's output format.
- Changing how implement numbers or stores `Findings (review):` entries.

## Questions

## Notes
- implement: new first mode rule sends `T-NNNN <selection>` to direct mode; Direct mode now defines bare `N` (most recent numbered list, implement's report superseding code-review's) and `T-NNNN N` (read from `Findings (review):`, `(fixed)` skipped, missing/fixed number stops); MUST-FIX message and step 6 name both forms; argument-hint updated.
- to-tickets: Input gains the `T-NNNN N` form with `source: code-review`, `parent: T-NNNN`; bare `N` rule added; Context may quote the ticket's finding line; argument-hint updated.
- Criterion 4 is unchecked: `/contract-check` is user-invoked only (`disable-model-invocation`), so it was not run here. The cited lines were rechecked by hand; run `/contract-check` before `/odhyp:release` to confirm.
- Fix now (review): both skills also stop when the ticket has no `Findings (review):` entry or `all` has nothing left.
- Findings (review):
  1. A direct run on `T-NNNN N` never marks the fixed line `(fixed)`, so a later `T-NNNN all` repeats it — `plugins/odhyp/skills/implement/SKILL.md:45`
  2. The ticket-mode MUST-FIX message offers `/implement N` / `/implement T-NNNN N` while the blocked diff is uncommitted, so a direct run could commit it; offer only `/to-tickets`, or `/implement T-NNNN N` once the ticket is committed — `plugins/odhyp/skills/implement/SKILL.md:81`
  3. `/to-tickets T-NNNN N` leaves the source line unmarked, so a later `T-NNNN all` duplicates it (same cause as 1) — `plugins/odhyp/skills/to-tickets/SKILL.md:15`
  4. Criterion 4 unchecked until the user runs `/contract-check` — `docs/tickets/0050-one-numbering-for-findings-after-clear.md:46`
