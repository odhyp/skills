---
id: T-0051
title: Close contract-check handoff gaps
type: fix
breaking: false
scope: skills
status: ready-for-agent
spec: none
depends_on: []
source: code-review
parent: none
diagrams: []
released_in:
---

## Context
`/contract-check` found five gaps between the odhyp skills and the ticket format.

1. to-tickets never marks the review findings it turns into tickets (`handoff`):
   - `plugins/odhyp/skills/to-tickets/SKILL.md:15`: "`T-NNNN N` (e.g. `T-0012 2`, `T-0012 1,3`, `T-0012 all`): findings from that ticket's `Findings (review):` entry under `## Notes`, so it works after a `/clear`; lines marked `(fixed)` are skipped."
   - `plugins/odhyp/skills/to-tickets/SKILL.md:50`: "Stage only those files: `git add` the ticket files, the spec file, and any diagram `shape` drew in this conversation"
   - `plugins/odhyp/skills/implement/SKILL.md:45`: "lines marked `(fixed)` are skipped, and `all` means every line not marked `(fixed)`."

   Only `implement` writes `(fixed)`, so after `/to-tickets T-0012 2` a later `/implement T-0012 all` builds finding 2 directly anyway, and a second `/to-tickets T-0012 all` writes a duplicate ticket for it.
2. to-tickets sends the user to `/clear` while other findings exist only in the session (`handoff`):
   - `plugins/odhyp/skills/diagnose/SKILL.md:45`: "one line each when the findings are mixed. Add that the summary exists only in this session, so run the next skill before any `/clear`."
   - `plugins/odhyp/skills/to-tickets/SKILL.md:55`: "Next step: `/clear`, then `/implement @<tickets>/NNNN-slug.md` for the first written ticket."

   When a diagnosis or session review splits its findings between `/to-tickets N` and `/implement N` and the user runs `/to-tickets` first, the `/clear` loses the findings still waiting for `/implement N`.
3. diagnose requires a failing test even for findings with no testable behaviour (`contradiction`):
   - `plugins/odhyp/skills/diagnose/SKILL.md:43`: "`` `CLAUDE.md` `` (a missing or wrong line in the project's instructions), or `` `odhyp skill` `` (the odhyp skill text or templates)."
   - `plugins/odhyp/skills/diagnose/SKILL.md:44`: "`### Failing test to write first`: the test that goes red on this bug and green once fixed."
   - `plugins/odhyp/skills/implement/SKILL.md:55`: "A diagnose ticket (`source: diagnose`, `fix` or `perf`) starts with its `## Failing test to write first`; ... Changes with no testable behaviour (docs, skill text) skip red/green."

   For a `CLAUDE.md` or `odhyp skill` finding, diagnose makes up a test that implement is told both to start with and to skip.
4. Ticket types are called "identical to commit types" but leave out `revert` (`contradiction`):
   - `plugins/odhyp/templates/TICKET-FORMAT.md:42`: "Identical to commit types."
   - `plugins/odhyp/templates/commit-msg:11`: the regex allows `revert`; the types table has no `revert` row and no SemVer bump for it.
5. The `parent` field is written but no skill reads it (`unread`):
   - `plugins/odhyp/templates/TICKET-FORMAT.md:30`: "parent: none # ticket this was split from or follows up, or none"
   - `plugins/odhyp/skills/to-tickets/SKILL.md:30` and `plugins/odhyp/skills/implement/SKILL.md:61` set it.

   ADR-0008 keeps the frontmatter locked only because the odhyp skills parse it, so a field no skill reads has no reason to exist.

## Decisions that apply
- 1: When to-tickets writes a ticket from a `T-NNNN N` finding, on approval it appends `(ticketed T-MMMM)` to the end of that finding's line in T-NNNN's `Findings (review):` entry and stages T-NNNN's file in the same commit. to-tickets and implement skip lines marked `(fixed)` or `(ticketed T-MMMM)` alike: a number marked either way is refused, and `all` takes only unmarked lines. Same for a bare `N` whose finding also has a line in a ticket's `Findings (review):` entry.
- 2: to-tickets step 5: when the input was findings from a numbered list in this conversation and that list has findings this run did not ticket and that were not already applied, list their numbers and say to run their next skill (e.g. `/implement N`) before any `/clear`, since they exist only in this session. Findings that also sit in a ticket's `Findings (review):` entry may instead use `T-NNNN N` after the `/clear`.
- 3: diagnose writes `### Failing test to write first` as `none (no testable behaviour)` for `CLAUDE.md` and `odhyp skill` findings, and a real test only for `code` findings. to-tickets copies it as is; implement skips red/green when it reads `none`.
- 4: TICKET-FORMAT says the types are the commit types except `revert`, which tickets never use (a revert is a commit, not planned work). Do not add a `revert` row.
- 5: Keep `parent` (no frontmatter change). implement (ticket mode) and code-review, when the ticket's `parent:` is not `none`, read that parent ticket's `## Context` and `## Notes` as background only, like the spec: it never widens the ticket's scope. TICKET-FORMAT's `parent` comment and the field description say who reads it.
- Not breaking: no locked field is added, removed or renamed.

## Files
- plugins/odhyp/skills/to-tickets/SKILL.md (change)
- plugins/odhyp/skills/implement/SKILL.md (change)
- plugins/odhyp/skills/diagnose/SKILL.md (change)
- plugins/odhyp/skills/code-review/SKILL.md (change)
- plugins/odhyp/templates/TICKET-FORMAT.md (change)
- GLOSSARY.md (change, only if a term such as Direct mode or Finding states the skipped markers)

## Acceptance criteria
- [ ] to-tickets marks each `T-NNNN N` finding it tickets `(ticketed T-MMMM)` in T-NNNN's file and commits that file with the tickets.
- [ ] to-tickets and implement both skip `(fixed)` and `(ticketed …)` lines, for a named number and for `all`.
- [ ] to-tickets step 5 names unticketed findings from the same list and says to handle them before `/clear`.
- [ ] diagnose writes `none (no testable behaviour)` as the failing test for `CLAUDE.md` and `odhyp skill` findings, and implement skips red/green on `none`.
- [ ] TICKET-FORMAT no longer claims the types are identical to commit types, and says `revert` is excluded.
- [ ] implement and code-review read a non-`none` `parent:` ticket as background, and TICKET-FORMAT says so.
- [ ] `sh tests/commit-msg.test.sh`, `claude plugin validate .` and `claude plugin validate plugins/odhyp` pass.
- [ ] `/contract-check` no longer reports findings 1–5.

## Out of scope
- The weaker wording gaps the check left out (`released_in` on `wontfix` tickets, the glossary's "this session only" wording for direct mode).
- Version bump and CHANGELOG (done by `/odhyp:release`).

## Questions

## Notes
