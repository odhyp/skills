---
id: T-0044
title: Code-review accepts untested docs and skill-text criteria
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
`/contract-check` found that code-review blocks every ticket that changes only docs or skill text:

- `plugins/odhyp/skills/implement/SKILL.md:52`: "Changes with no testable behaviour (docs, skill text) skip red/green."
- `plugins/odhyp/skills/code-review/SKILL.md:26`: "Every acceptance criterion is met by the code and covered by a test."
- `plugins/odhyp/skills/code-review/SKILL.md:42`: "A finding that breaks a row above is at least High."

A reviewer following the text rates every untested docs or skill-text criterion High and returns MUST-FIX, so those tickets can never pass.

## Decisions that apply
- In code-review's Acceptance row, a criterion with no testable behaviour (docs, skill text) is met by the changed text and needs no test. Every other criterion still needs a test.
- Use the same words as implement ("no testable behaviour (docs, skill text)") so the two files match.
- implement stays unchanged.

## Files
- plugins/odhyp/skills/code-review/SKILL.md (change)

## Acceptance criteria
- [x] code-review's Acceptance row exempts criteria with no testable behaviour (docs, skill text) from "covered by a test".
- [x] The "at least High" rule and the other rows are unchanged.
- [ ] `/contract-check` no longer reports this finding. (pending: user runs `/contract-check` before release)

## Out of scope
- Any change to implement's red/green rule.

## Questions

## Notes
- Added to code-review's Acceptance row: "a criterion with no testable behaviour (docs, skill text) is met by the changed text and needs no test", in implement's words. Other rows and the "at least High" rule untouched.
- `/contract-check` is user-invoked only (`disable-model-invocation`), so it was not run here; the two sides it flagged (implement:52 and code-review:26) now agree. Confirm at the next `/contract-check` before release.
- Fix now (review): unticked the `/contract-check` box, since it was not run.
- Findings (review): 1. `docs/tickets/0044-code-review-accepts-untested-text-criteria.md:36` the `/contract-check` box stays unticked until the user runs it before release (Low).
