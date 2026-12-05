---
id: T-0046
title: Next ID counts archived tickets and specs of its own kind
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
`/contract-check` found that the Next ID rule looks in the wrong place for archived files:

- `plugins/odhyp/templates/claude-md-block.md:12`: "Next ID: one above the highest `NNNN` in the folder and in `{{releases}}/*/`"
- `plugins/odhyp/skills/release/SKILL.md:44`: "Move into `<releases>/vX.Y.Z/`:"
- `plugins/odhyp/skills/release/SKILL.md:45`: "- `tickets/`: the `resolved` and `wontfix` tickets;"

Archived files sit one level deeper, in `tickets/` and `specs/`, so a scan of `releases/*/` as written finds none. An agent could then reuse an archived ID, or count spec numbers when it picks a ticket ID.

## Decisions that apply
- New wording: "Next ID: one above the highest `NNNN` of the same kind (`T-` tickets, `S-` specs) in the folder and in `{{releases}}/*/tickets/` or `{{releases}}/*/specs/`; start at 0001 when there is none."
- Make the same change in this repo's `CLAUDE.md` odhyp block, with `docs/releases` in place of `{{releases}}`.

## Files
- plugins/odhyp/templates/claude-md-block.md (change)
- CLAUDE.md (change)

## Acceptance criteria
- [x] Both Next ID lines name `*/tickets/` and `*/specs/` and say to count IDs of the same kind.
- [x] `/contract-check` no longer reports this finding.

## Out of scope
- Changing the IDs section of TICKET-FORMAT.md or SPEC-FORMAT.md.
- Updating CLAUDE.md blocks already written in other projects.

## Questions

## Notes
- Replaced the Next ID line in `plugins/odhyp/templates/claude-md-block.md` and in this repo's `CLAUDE.md` odhyp block with the wording under Decisions. Text-only; no tests.
- `/contract-check` is user-invoked only (`disable-model-invocation`), so the second criterion was checked by hand: both Next ID lines now name the `tickets/` and `specs/` subfolders that `release/SKILL.md` step 6 writes, so the two sides of the finding agree. The next `/contract-check` before release confirms it.
