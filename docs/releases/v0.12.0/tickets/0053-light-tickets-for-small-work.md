---
id: T-0053
title: Light tickets for small work
type: feat
breaking: false
scope: tickets
status: resolved
spec: none
depends_on: []
source: to-tickets
parent: none
diagrams: []
released_in: v0.12.0
---

## Context
Every ticket gets the full body today: Context, Decisions that apply, Files, Acceptance criteria, Out of scope, Questions and Notes. That's the right shape for a feature slice or a refactor across several files. For a small change it is mostly empty ceremony.

Evidence from a project that uses odhyp (gemi, 2026-12-24):
- 96 of the hub repo's 159 commits are `docs(tickets)`.
- A one-line upload size check (T-0060 there) went through the same full template as a refactor of four pages (T-0066 there, about 90 lines of ticket).

The frontmatter stays locked. Only the body gets a lighter form.

## Decisions that apply
- `TICKET-FORMAT.md` defines a light ticket:
  - It keeps the same frontmatter.
  - Its body needs only `## Context`, `## Acceptance criteria` and `## Out of scope`.
  - `## Decisions that apply`, `## Files`, `## Questions` and `## Notes` may be left out.
  - `implement` adds `## Notes` (and `## Questions` when needed) when it writes to them.
- A light ticket suits a small agreed change or a trivial-bug `fix`: one or two files, and no spec decisions or glossary entries to copy. Anything with spec decisions, glossary entries or a diagnose finding keeps the full body.
- `to-tickets` picks the light form by itself when the work fits. It still has to be self-contained: a fresh agent finishes it from the ticket alone.
- `implement` and `code-review` read a missing section as empty ("no extra decisions", "no fixed file list"). They neither refuse nor ask because of it.
- `ticket.md` stays the full blank template. The format doc shows the light form as a short example.

## Files
- plugins/odhyp/templates/TICKET-FORMAT.md (change)
- plugins/odhyp/skills/to-tickets/SKILL.md (change)
- plugins/odhyp/skills/implement/SKILL.md (change)
- plugins/odhyp/skills/code-review/SKILL.md (change, only if it assumes the sections exist)
- GLOSSARY.md (change, only if "light ticket" earns an entry)

## Acceptance criteria
- [x] `TICKET-FORMAT.md` names the required and optional body sections of a light ticket, says when to use one, and has a short example.
- [x] `to-tickets` says when to draft a light ticket and when the full body is required.
- [x] `implement` and `code-review` state that a missing optional section means none, and build or review without refusing.
- [x] The frontmatter section of `TICKET-FORMAT.md` is unchanged.
- [ ] `/contract-check` reports no disagreement about ticket sections.

## Out of scope
- Any frontmatter change, such as a `size:` field.
- Changing how many commits a ticket takes. Gemi's separate resolve commit is a project rule in its own `CLAUDE.md`, not an odhyp default.
- Rules for acceptance criteria and dated evidence (T-0054).

## Questions

## Notes
- TICKET-FORMAT.md: new `### Light tickets` under Body, with when to use one, the missing-section rule (read as empty; a skill writing to a missing `## Questions` or `## Notes` adds it at the end first) and an upload-limit example. Frontmatter untouched.
- to-tickets: a `Light ticket` bullet in step 2 (picked on its own, start from `ticket.md` and delete the optional sections); the self-contained bullet allows a missing `## Files`.
- implement step 2 and code-review's Acceptance row read a missing optional section as empty.
- GLOSSARY.md: added **Light ticket**, because three skills and the format now use the term.
- `/contract-check` is user-invoked only (`disable-model-invocation`), so the agent could not run it. I checked ticket-section readers and writers by hand instead. Run `/contract-check` before release to tick the last criterion.
