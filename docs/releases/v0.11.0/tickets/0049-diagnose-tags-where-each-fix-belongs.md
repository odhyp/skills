---
id: T-0049
title: Diagnose tags where each finding's fix belongs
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
`/contract-check` found that diagnose and to-tickets act on an `odhyp skill` tag that diagnose never writes:

- `plugins/odhyp/skills/diagnose/SKILL.md:45`: "**An `odhyp skill` finding outside the odhyp repo** (…): the installed plugin is read-only, so offer only `/to-tickets N` for it."
- `plugins/odhyp/skills/diagnose/SKILL.md:29`: "## 1. <one-line title>"
- `plugins/odhyp/skills/to-tickets/SKILL.md:31`: "**An `odhyp skill` finding outside the odhyp repo** (…): print the ticket with `id: T-XXXX` …; write nothing."
- `plugins/odhyp/skills/session-review/SKILL.md:19`: "Each finding names where its fix belongs: `code`, `CLAUDE.md`, or `odhyp skill`."

The Diagnosis Summary has no tag, so neither diagnose nor to-tickets can tell which findings must not be written as files.

## Decisions that apply
- Each `## N.` title in the Diagnosis Summary ends with a tag, as in session-review: `` `code` ``, `` `CLAUDE.md` `` or `` `odhyp skill` ``, naming where the fix belongs.
- diagnose's rules say how to pick the tag, using session-review's three values and words.
- The `odhyp skill` rules in diagnose and to-tickets keep working as written, now keyed on that tag.

## Files
- plugins/odhyp/skills/diagnose/SKILL.md (change)

## Acceptance criteria
- [x] The Diagnosis Summary template shows the tag after the title.
- [x] diagnose's rules list the three tags and when each applies.
- [ ] `/contract-check` no longer reports this finding.

## Out of scope
- Changing session-review or to-tickets, unless one line in to-tickets is needed to name the tag's place.

## Questions

## Notes
- The template title is now `## 1. <one-line title>  \`code\`` (two spaces, as in session-review), and a **Tag:** rule names the three values. to-tickets needed no change: its `odhyp skill` rule reads the tag as written.
- `/contract-check` is user-only (`disable-model-invocation`), so implement did not run it; the check was by hand: diagnose now writes the tag that `diagnose/SKILL.md` and `to-tickets/SKILL.md` read. Run `/contract-check` before release to confirm.
- Fix now (review): left the third criterion unticked until `/contract-check` runs.
- Findings (review):
  1. `docs/tickets/0049-diagnose-tags-where-each-fix-belongs.md:37`: the third criterion stays open until the user runs `/contract-check` (user-only); run it before `/odhyp:release`.
