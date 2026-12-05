---
id: T-0045
title: Release marks only split specs done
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
- [x] release step 5 sets `status: done` only on an `accepted` spec whose `tickets:` is non-empty and all `resolved` or `wontfix`.
- [x] Nothing in release archives a `draft` spec.
- [ ] `/contract-check` no longer reports this finding.

## Out of scope
- Changing the spec statuses or SPEC-FORMAT.md.

## Questions

## Notes
- Release step 5 now sets `done` only on an `accepted` spec with at least one ticket, all `resolved` or `wontfix`, and states that a `draft` spec is never set `done`. Step 6 archives only `done` specs, so it needs no change.
- `/contract-check` is user-only (`disable-model-invocation`), so it was not run and criterion 3 stays open until the user's pre-release run confirms it. By reading, the finding's three quotes no longer conflict: a `draft` spec with `tickets: []` is not `accepted`.
- Fix now (review): unticked criterion 3, which was ticked without the check being run.
