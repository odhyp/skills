---
id: T-0047
title: Glossary format matches who creates the file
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
`/contract-check` found that the glossary format says to skip a missing file, but implement creates it:

- `plugins/odhyp/templates/GLOSSARY-FORMAT.md:5`: "The line and the file are both optional: with either missing, skills skip the glossary silently."
- `plugins/odhyp/skills/implement/SKILL.md:68`: "A missing file is created with a `# Glossary` H1 when the first term arrives."
- `plugins/odhyp/skills/survey/SKILL.md:23` also creates the file when it is missing.

An implement run that follows the format file would drop a ticket's glossary entries when the file does not exist yet.

## Decisions that apply
- If the `Glossary:` line is missing, every skill skips the glossary silently.
- If only the file is missing, skills that read the glossary skip it, and `implement` and `survey` create it with a `# Glossary` H1 when the first term arrives.
- implement and survey stay unchanged.

## Files
- plugins/odhyp/templates/GLOSSARY-FORMAT.md (change)

## Acceptance criteria
- [x] GLOSSARY-FORMAT.md separates the missing-line case from the missing-file case as above.
- [x] `/contract-check` no longer reports this finding.

## Out of scope
- Whether survey may write the glossary (T-0042).

## Questions

## Notes
- Rewrote the optional-line sentence in GLOSSARY-FORMAT.md:5: a missing `Glossary:` line skips everywhere; a missing file is skipped by readers and created by `implement` and `survey`. Skill text only, no red/green.
- `/contract-check` has `disable-model-invocation`, so implement can't run it. Checked by hand instead: the glossary rules in implement, survey, setup, shape, to-spec and to-tickets all agree with the new text.
