---
id: T-0045
title: Release marks only split specs done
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
`/contract-check` found that release marks a draft spec that has never been split as `done` and archives it:

- `plugins/odhyp/skills/release/SKILL.md:40`: "A spec whose tickets are now all `resolved` or `wontfix`: `status: done`."
- `plugins/odhyp/skills/to-spec/SKILL.md:20`: "`status: draft`, `tickets: []`"
- `plugins/odhyp/templates/SPEC-FORMAT.md:31`: "| `draft` | Written, not yet split into tickets |"

A draft spec with `tickets: []` meets "all resolved" vacuously, so release sets it `done` and step 6 archives it before any ticket exists.

## Decisions that apply
- Only an `accepted` spec with at least one ticket, every one `resolved` or `wontfix`, becomes `done`.
- A `draft` spec is never set `done` or archived by release.

## Files
- plugins/odhyp/skills/release/SKILL.md (change)

## Acceptance criteria
- [ ] release step 5 sets `status: done` only on an `accepted` spec whose `tickets:` is non-empty and all `resolved` or `wontfix`.
- [ ] Nothing in release archives a `draft` spec.
- [ ] `/contract-check` no longer reports this finding.

## Out of scope
- Changing the spec statuses or SPEC-FORMAT.md.

## Questions

## Notes
