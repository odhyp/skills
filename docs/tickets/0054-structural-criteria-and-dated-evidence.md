---
id: T-0054
title: Criteria that check structure, and evidence dated to when it was written
type: feat
breaking: false
scope: tickets
status: ready-for-agent
spec: none
depends_on: []
source: to-tickets
parent: none
diagrams: []
released_in:
---

## Context
Tickets often carry evidence that is true only on the day they are written: `path:line` details, line counts and test counts. Some tickets also turn a count into an acceptance criterion.

Example from gemi's T-0066 (2026-12-24):
- In Context: "`kode-barang.tsx:52-56` invalidating …", "the four route files … 978 lines", "`kode-rekening.test.tsx` has 4 tests".
- As a criterion: "The four route files together are at least 300 lines shorter than the 978 they total now."

Two problems:
- **Drift.** When another ticket lands first (T-0063 or T-0064 there), the line numbers and counts stop being true. A fresh agent may then build against a premise that is gone.
- **Gameable criteria.** A line-count target can be met by squashing code together. The real goal is structural, and that ticket already states it in another criterion: "No Master Data route file defines its own paging, delete mutation, download handler or `apiError`."

## Decisions that apply
- `to-tickets` writes acceptance criteria that check behaviour or structure: what exists, what no longer exists, which tests pass. It never uses a line, file or test count as a criterion.
- Counts and `path:line` details may stay in `## Context` as evidence, marked with the date they were true (for example "as of 2026-12-24").
- Before building, `implement` re-checks a ticket's dated evidence in `## Context` against the code:
  - **Premise gone** (the duplication, bug or gap no longer exists): set `needs-info` with a question, using the existing unclear path.
  - **Details only moved** (lines shifted, counts changed): note the drift in one line under `## Notes` and build.
- `code-review` judges the acceptance criteria, not the dated evidence. Evidence that has drifted is not a finding.

## Files
- plugins/odhyp/skills/to-tickets/SKILL.md (change)
- plugins/odhyp/skills/implement/SKILL.md (change)
- plugins/odhyp/templates/TICKET-FORMAT.md (change, the `## Context` and `## Acceptance criteria` guidance)
- plugins/odhyp/skills/code-review/SKILL.md (change, only if needed for the last decision)

## Acceptance criteria
- [ ] `to-tickets` forbids count-based acceptance criteria and asks for dated evidence in `## Context`.
- [ ] `TICKET-FORMAT.md` states the same rule next to the body sections.
- [ ] `implement` has a re-check step before step 2's build that separates "premise gone" (`needs-info`) from "details moved" (note, then build).
- [ ] `code-review` does not report drifted evidence as a finding.
- [ ] `/contract-check` reports no disagreement about acceptance criteria or evidence.

## Out of scope
- Rewriting existing tickets in any project.
- Light tickets (T-0053).
- Automatic checking of evidence, such as scripts that verify line references.

## Questions

## Notes
