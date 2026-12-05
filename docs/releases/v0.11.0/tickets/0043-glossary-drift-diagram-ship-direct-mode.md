---
id: T-0043
title: Glossary drift in diagram, ship and direct mode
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
`/contract-check` on main (3b135b1) found three glossary drifts.

1. The **Diagram** entry says only shape triggers a diagram, but survey does too:
   - `GLOSSARY.md:72`: "Drawn only on request or when **Shape** settles structural work."
   - `plugins/odhyp/skills/diagram/SKILL.md:8`: "Create a diagram only when the user asks or `shape` or `survey` calls for one"
2. "ship" is an `_Avoid_` word for **Release** (`GLOSSARY.md:59`: "_Avoid_: deploy, ship"), but skills use it:
   - `plugins/odhyp/skills/release/SKILL.md:19`: "Only the `resolved` ones are **shipped**", and again at lines 24, 38 and 76 ("shipped")
   - `plugins/odhyp/skills/to-adr/SKILL.md:9`: "`implement` shipped it"
3. "direct mode" and "finding" are used across skills (`implement/SKILL.md:12`, `diagnose/SKILL.md:44`, `session-review`, `code-review`), but the glossary defines neither, and shape, to-spec and to-tickets read the glossary for their words.

## Decisions that apply
- The Diagram entry reads: "Drawn only on request, when **Shape** settles structural work, or when **Survey** drafts the missing views of an existing codebase."
- In release, "shipped" becomes "released"; in to-adr, "`implement` shipped it" becomes "`implement` committed it". No other wording changes.
- Glossary entries to add under `### Work items`, in the GLOSSARY-FORMAT layout:
  Glossary:
  ```
  **Finding**:
  One numbered problem that a review, **Diagnose** or a **Contract check** reports with its evidence; the user picks findings by number for `implement` or `to-tickets`.
  _Avoid_: issue, remark

  **Direct mode**:
  The way `implement` builds small, well-understood work found in this session from a **Brief** with no **Ticket**; it never creates one.
  _Avoid_: quick mode, ad-hoc mode
  ```

## Files
- GLOSSARY.md (change)
- plugins/odhyp/skills/release/SKILL.md (change)
- plugins/odhyp/skills/to-adr/SKILL.md (change)
- plugins/odhyp/skills/setup/SKILL.md (change)

## Acceptance criteria
- [x] The Diagram entry names survey.
- [x] `grep -rni ship plugins/odhyp/skills plugins/odhyp/templates` finds no use of "ship" as a word.
- [x] GLOSSARY.md has **Finding** and **Direct mode** entries as above.
- [ ] `/contract-check` no longer reports these three findings.

## Out of scope
- A glossary entry for ADR (the glossary says "decisions"; separate call).
- Any other rewording.

## Questions

## Notes
- Diagram entry reworded; **Finding** and **Direct mode** added under `### Work items` after **Release**.
- release: four "shipped" → "released"; to-adr: "shipped it" → "committed it".
- Also changed `setup/SKILL.md:38` "not shipped in a release" → "not released": the ticket missed it, and the grep criterion requires it. Same rule as release, so no new wording.
- Checked with `grep -rniw 'ship|shipped|ships|shipping'` over skills and templates (no hits). Criterion 4 is left unchecked: `/contract-check` has `disable-model-invocation: true`, so an agent cannot run it. The user runs it before `/odhyp:release`, as CLAUDE.md already requires.
- Review fix now: added setup/SKILL.md to `## Files`; unchecked criterion 4 (see above).
- Findings (review):
  1. `docs/tickets/0043-glossary-drift-diagram-ship-direct-mode.md:52`: criterion 4 is still open. The user has to run `/contract-check` and check the box before release.
