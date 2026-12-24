# Ticket format

This format is the contract the odhyp skills write and read.

A ticket is the handoff between fresh contexts. A fresh agent must be able to finish it from the ticket alone; the spec is background reading only.

**The frontmatter is locked:** exactly the fields below, in this order, and no skill adds its own. The odhyp skills parse it, so changing it is a breaking change. The body is free Markdown; the sections under Body are the recommended structure. Blank template: `ticket.md`.

- **One file per ticket**, flat in the tickets folder (path in the odhyp block in `CLAUDE.md`): `NNNN-short-slug.md` (e.g. `0018-dashboard-layout.md`).
- **Link by ID, never by path**, so archiving into `releases/` breaks nothing.
- **Size:** one ticket fits one fresh session. Bigger → split.

## IDs

`T-NNNN`, zero-padded, never reused. The next ID is the highest existing `T-` ID in the tickets folder and in the releases archive, plus one; the first is `T-0001`. Specs count separately (`S-NNNN`).

## Frontmatter

```yaml
---
id: T-0018
title: Dashboard layout
type: feat                # see Types
breaking: false
scope: dashboard          # commit scope, lowercase-kebab
status: ready-for-agent   # see Statuses
spec: S-0005              # or none
depends_on: [T-0017]      # or []
source: to-tickets        # to-tickets | diagnose | code-review | implement | session-review | human
parent: none              # ticket this was split from or follows up (implement and code-review read it as background), or none
diagrams: [architecture]  # diagram files this changes (no extension), or []
released_in:              # set by /release, or by setup on imported done items
---
```

No dates (git has them), no assignee (status covers it), no priority.

`parent` names the ticket this one was split from or follows up. When it is not `none`, implement and code-review read that ticket's `## Context` and `## Notes` as background, like the spec; it never widens this ticket's scope.

`title` is plain text: no `:` or `#`, it starts with a letter or digit, and it is not a lone YAML keyword, number or date (such as `true`, `yes`, `no`, `on`, `null`, `1.0`, `2026-11-24`), so YAML reads it unquoted as text. Reword to fit (`Walking skeleton — source in, diagram out`), never quote.

## Types

The commit types, except `revert`: a revert is a commit, not planned work, so no ticket uses it.

| type | SemVer bump |
|---|---|
| `feat` | minor |
| `fix`, `perf` | patch |
| `refactor`, `test`, `docs`, `build`, `ci`, `chore`, `style` | none |

`breaking: true` means a major bump for any type. Before 1.0.0, breaking bumps the minor version.

## Statuses

| status | Meaning | Set by |
|---|---|---|
| `ready-for-agent` | Fully specified; an agent can do it | to-tickets, implement, setup (import), human |
| `ready-for-human` | Needs a person (credentials, DNS, design call, manual test) | any skill, human |
| `needs-info` | Blocked on the questions in `## Questions`; eligible for an agent again once all are answered | implement (sets and clears), setup (import), human (clears) |
| `in-progress` | An agent is working on it (crash recovery) | implement |
| `resolved` | Code and tests committed | implement, in the same commit as the code; human, for `ready-for-human` work done by hand or an `in-progress` ticket finished by hand after implement refuses it for repeated failures; setup, for imported done items |
| `wontfix` | Dropped (incl. duplicates); reason in `## Notes` | human, setup (imported dropped items) |

Dependencies are not a status: `implement` refuses to start until every `depends_on` ticket is `resolved`.

```mermaid
stateDiagram-v2
    [*] --> ready_for_agent
    [*] --> ready_for_human
    [*] --> needs_info: setup import
    [*] --> resolved: setup import
    [*] --> wontfix: setup import
    ready_for_agent --> in_progress: /implement
    in_progress --> resolved: done + committed
    in_progress --> resolved: human fixes it by hand
    in_progress --> needs_info: unclear
    in_progress --> ready_for_agent: too big → split
    needs_info --> in_progress: answered, /implement
    ready_for_human --> resolved: human does it
    ready_for_human --> ready_for_agent: human decides, agent builds
    ready_for_agent --> wontfix
    needs_info --> wontfix
    ready_for_human --> wontfix
    in_progress --> wontfix
    resolved --> [*]
    wontfix --> [*]
```

## Body

```markdown
## Context
What and why, readable without the spec.

## Decisions that apply
Choices copied from the spec that this ticket must follow.

## Files
- path (new | change)

## Acceptance criteria
- [ ] …

## Out of scope
What NOT to build here.

## Questions
<!-- only when needs-info; the human answers inline -->

## Notes
<!-- implement appends what it did; wontfix reason -->
```

**Diagnose tickets** (`source: diagnose`, `type: fix` or `perf`), which `to-tickets` writes from a diagnose finding, add four sections right after `## Context`: `## Reproduction`, `## Expected / Actual`, `## Root cause`, `## Failing test to write first`.
**Trivial-bug `fix` tickets** (cause known without a diagnosis) skip those four and state the cause in one line in `## Context`.

**Criteria and evidence.** Acceptance criteria check behaviour or structure: what exists, what no longer exists, which tests pass. Never a line, file or test count: a count can be met without reaching the goal, and it stops being true when other work lands. Counts and `path:line` details may stay in `## Context` as evidence, each marked with the date it was true (`as of 2026-12-24`). `implement` re-checks the evidence against the code before building (premise gone: `needs-info`; details moved: a note, then build); `code-review` judges the criteria, not the evidence.

### Light tickets

A **light ticket** has the same frontmatter and a shorter body: only `## Context`, `## Acceptance criteria` and `## Out of scope` are required; `## Decisions that apply`, `## Files`, `## Questions` and `## Notes` may be left out. Use it for a small agreed change or a trivial-bug `fix`: one or two files, and no spec decisions or glossary entries to copy. Anything with spec decisions, glossary entries or a diagnose finding keeps the full body. A light ticket is still self-contained.

Every skill reads a missing optional section as empty: no extra decisions, no fixed file list, no questions, no notes. A skill that writes to a missing `## Questions` or `## Notes` adds the section at the end of the body first.

```markdown
## Context
Uploads over 10 MB fail with a bare 500. The handler has no size check.

## Acceptance criteria
- [ ] An upload over 10 MB gets a 413 with "File too large", covered by a test.

## Out of scope
- Making the limit configurable.
```

## Example: `feat`

```markdown
---
id: T-0018
title: Dashboard layout
type: feat
breaking: false
scope: dashboard
status: ready-for-agent
spec: S-0005
depends_on: [T-0017]
source: to-tickets
parent: none
diagrams: [architecture]
released_in:
---

## Context
Logged-in users land on an empty page. S-0005 adds a dashboard; this ticket builds
only its layout shell: a header, a sidebar with nav links, and a main area that
renders a placeholder card. Widgets come in T-0019.

## Decisions that apply
- Layout uses CSS grid, no layout library.
- Sidebar collapses below 768px into a top menu button.
- The route is `/dashboard`; `/` redirects there when logged in (T-0017 added the auth check).

## Files
- src/dashboard/layout.html (new)
- src/dashboard/layout.css (new)
- src/routes.py (change)
- tests/test_dashboard_layout.py (new)

## Acceptance criteria
- [ ] GET /dashboard while logged in returns 200 with header, sidebar and main area.
- [ ] GET / while logged in redirects to /dashboard.
- [ ] Below 768px the sidebar is hidden and a menu button is shown.
- [ ] architecture.mmd shows the dashboard module and its dependency on auth.

## Out of scope
- Widgets and real data (T-0019).
- User settings link target.

## Questions

## Notes
```

## Example: `fix` (from a diagnose finding)

```markdown
---
id: T-0023
title: Export drops rows with a comma in the name
type: fix
breaking: false
scope: export
status: ready-for-agent
spec: none
depends_on: []
source: diagnose
parent: none
diagrams: []
released_in:
---

## Context
CSV export silently loses customers whose name contains a comma. Reported with
"Acme, Inc." missing from a 40-row export.

## Reproduction
1. Create a customer named `Acme, Inc.`.
2. Run `python -m app export customers out.csv`.
3. `grep -c Acme out.csv` → 0.

## Expected / Actual
- Expected: the row is present, with the name quoted: `"Acme, Inc."`.
- Actual: the row is missing; no error is logged.

## Root cause
`export.write_rows` joins fields with `",".join(...)` instead of using `csv.writer`.
The importer used for the round-trip check then sees too many columns and
`skip_bad_rows=True` drops the row without logging.

## Failing test to write first
`tests/test_export.py::test_name_with_comma_round_trips`: export one customer
named `Acme, Inc.`, read it back with `csv.reader`, assert the name is unchanged.

## Decisions that apply
- Use the stdlib `csv` module; no new dependency.
- Leave `skip_bad_rows` as is; it is used elsewhere.

## Files
- app/export.py (change)
- tests/test_export.py (change)

## Acceptance criteria
- [ ] The failing test above passes.
- [ ] Names with commas, quotes and newlines all round-trip.

## Out of scope
- Logging dropped rows in the importer (separate ticket if wanted).

## Questions

## Notes
```
