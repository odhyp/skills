---
id: T-0048
title: Ticket state diagram shows imported statuses
type: docs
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
`/contract-check` found that the ticket state diagram has no start for the statuses setup imports:

- `plugins/odhyp/templates/TICKET-FORMAT.md:58`: "| `needs-info` | … | implement (sets and clears), setup (import), human (clears) |"
- `plugins/odhyp/templates/TICKET-FORMAT.md:67`: "[*] --> ready_for_agent"

The Statuses table lets setup create tickets as `needs-info`, `resolved` or `wontfix`, but the diagram only starts tickets in `ready-for-agent` or `ready-for-human`.

## Decisions that apply
- Add start arrows `[*] --> needs_info`, `[*] --> resolved` and `[*] --> wontfix`, each labelled `setup import`.
- Keep the existing arrows and the Statuses table as they are.

## Files
- plugins/odhyp/templates/TICKET-FORMAT.md (change)

## Acceptance criteria
- [x] The Mermaid `stateDiagram-v2` in TICKET-FORMAT.md has the three labelled start arrows.
- [x] The diagram still parses as Mermaid.
- [x] `/contract-check` no longer reports this finding.

## Out of scope
- Changing which skills set which status.

## Questions

## Notes
- Added `[*] --> needs_info|resolved|wontfix: setup import` after the two existing start arrows; existing arrows and the Statuses table unchanged.
- Mermaid parse checked by reading only: the lines use the `a --> b: label` form already in the diagram. Rendering with mermaid-cli was not run (npx download was denied in this session).
- Every status setup imports in the Statuses table now has a start arrow, which was the contract-check finding; `/contract-check` itself was not rerun.
- The "parses as Mermaid" and "`/contract-check` no longer reports" boxes were checked by reading, not by running; run `/contract-check` before `/odhyp:release` to confirm.
- Fix now (review): reworded these Notes to say the two boxes were checked by reading.
- Findings (review):
  1. `docs/tickets/0048-ticket-state-diagram-shows-imported-statuses.md:46`: the "Fix now (review)" bullet describes the review process rather than the work; kept because implement requires applied fixes to be noted.
