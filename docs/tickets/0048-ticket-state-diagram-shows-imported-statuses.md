---
id: T-0048
title: Ticket state diagram shows imported statuses
type: docs
breaking: false
scope: templates
status: ready-for-agent
spec: none
depends_on: []
source: human
parent: none
diagrams: []
released_in:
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
- [ ] The Mermaid `stateDiagram-v2` in TICKET-FORMAT.md has the three labelled start arrows.
- [ ] The diagram still parses as Mermaid.
- [ ] `/contract-check` no longer reports this finding.

## Out of scope
- Changing which skills set which status.

## Questions

## Notes
