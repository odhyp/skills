---
id: T-0042
title: Record that survey writes the glossary
type: docs
breaking: false
scope: adr
status: wontfix
spec: none
depends_on: []
source: human
parent: none
diagrams: []
released_in: v0.11.0
---

## Context
`/contract-check` on main (3b135b1) found that `survey` writes glossary terms, while ADR-0010 says only `implement` writes the glossary file. ADR-0013, which created survey, amends neither ADR-0010 nor ADR-0009 (ADR-0009 lists the skills that read the glossary and doesn't name survey either):

- `plugins/odhyp/skills/survey/SKILL.md:23`: "Add only terms the file does not have; when the file is missing, create it at that path"
- `docs/adr/0010-glossary-changes-travel-with-the-work.md:13`: "only `implement` writes the glossary file."
- `docs/adr/0009-only-term-writing-skills-read-the-glossary.md:5`: "`shape`, `to-spec` and `to-tickets` read the glossary"

This needs a person: only `/odhyp:to-adr` writes ADRs, and only after the user confirms each amend link. An existing ADR's body is never rewritten.

## Decisions that apply
- Record a new ADR that amends ADR-0010 (survey also writes the glossary, only adding terms that are missing) and, if you confirm it, ADR-0009 (survey also reads it).
- The reason is already stated in ADR-0013: survey drafts missing terms from the code and never rewrites existing ones.
- The skills stay unchanged; the record is what is wrong.

## Files
- docs/adr/0018-<slug>.md (new, via /odhyp:to-adr)
- docs/adr/0010-glossary-changes-travel-with-the-work.md (change: `Amended by` back-link only)
- docs/adr/0009-only-term-writing-skills-read-the-glossary.md (change: back-link only, if amended)

## Acceptance criteria
- [ ] A new ADR amends ADR-0010, and ADR-0009 if confirmed, with the back-links that to-adr writes.
- [ ] `/contract-check` no longer reports this finding.
- [ ] Set this ticket `status: resolved` and commit it with `Refs: T-0042`.

## Out of scope
- Changing what survey does.
- Editing the body of ADR-0009, ADR-0010 or ADR-0013.

## Questions

## Notes
- Wontfix: dropped by the user. No ADR was recorded, so ADR-0009 and ADR-0010 still don't mention survey, and `/contract-check` will keep reporting this.
