---
id: T-0050
title: One numbering for findings, also after clear
type: fix
breaking: false
scope: skills
status: ready-for-agent
spec: none
depends_on: []
source: human
parent: none
diagrams: []
released_in:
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
- [ ] implement's mode rule and direct mode accept `T-NNNN N` and read the findings from that ticket's `Findings (review):` entry.
- [ ] to-tickets' Input accepts `T-NNNN N` the same way, with `source: code-review` and `parent: T-NNNN`.
- [ ] Both skills say a bare `N` means the most recent numbered findings list, and that implement's report supersedes code-review's.
- [ ] `/contract-check` no longer reports these two findings.

## Out of scope
- Changing code-review's output format.
- Changing how implement numbers or stores `Findings (review):` entries.

## Questions

## Notes
