---
name: to-tickets
description: Split a spec (S-NNNN), review findings from this conversation, or a small change agreed in it, into self-contained tickets in the project's tickets folder.
disable-model-invocation: true
argument-hint: "[S-NNNN | finding numbers | T-NNNN finding numbers]"
---

Read the odhyp block in `CLAUDE.md` for the paths (No odhyp block: stop and say to run `/odhyp:setup`), then `${CLAUDE_PLUGIN_ROOT}/templates/TICKET-FORMAT.md`: the single source for fields, statuses, sections and both examples. Start each file from `${CLAUDE_PLUGIN_ROOT}/templates/ticket.md`.

**Glossary:** when the odhyp block has a `Glossary:` line and its file exists, read `${CLAUDE_PLUGIN_ROOT}/templates/GLOSSARY-FORMAT.md`, then the file, and use its terms, never an `_Avoid_` word, in the breakdown and the tickets. When the line or the file is missing, skip the glossary silently.

**Input:** one of
- the spec `$ARGUMENTS` (S-NNNN);
- findings selected from this conversation, from `session-review`, `code-review`, `diagnose`, `implement` or a contract check (e.g. `$ARGUMENTS` = `2`, `1,3` or `all`): a bare `N` names findings in the most recent numbered findings list in this conversation; after an implement run that is its report, which supersedes code-review's own numbering. A finding that also has a line in a ticket's `Findings (review):` entry marked `(fixed)` or `(ticketed T-MMMM)` is refused as below, and `all` leaves it out;
- `T-NNNN N` (e.g. `T-0012 2`, `T-0012 1,3`, `T-0012 all`): findings from that ticket's `Findings (review):` entry under `## Notes`, so it works after a `/clear`; lines marked `(fixed)` or `(ticketed T-MMMM)` are skipped, and `all` means every unmarked line. A number that is missing or marked either way, no such entry, or nothing left for `all`: say so and stop. These get `source: code-review` and `parent: T-NNNN`;
- otherwise the small change agreed earlier in this conversation.

Without a spec, every ticket gets `spec: none`.

## 1. Break it down

Split into **vertical slices**: each ticket delivers something testable end to end and fits one fresh session. Order them and set `depends_on`. Work that needs a person (credentials, DNS, a design call, a manual test) becomes its own `ready-for-human` ticket.

Show the breakdown as a short list (title, type, depends on) and adjust it until the user agrees.

## 2. Draft each ticket

- **IDs:** next `T-` ID (see the ticket format), then onward in order.
- `source: to-tickets`, `parent: none`, `status: ready-for-agent` unless it needs a person.
- **From a finding:** `source: session-review` for a session review's finding, otherwise `source: code-review` (any review of code, skill text or docs; diagnose findings follow the next bullet); `parent:` the reviewed ticket if there is one, else `none`. `## Context` quotes the finding's evidence from this session, or its line in the ticket's `Findings (review):` entry.
- **From a diagnose finding:** `type: fix` (or `perf` for slowness), `source: diagnose`, `parent: none`. Copy its `### Reproduction`, `### Expected / Actual`, `### Root cause` and `### Failing test to write first` (as is, `none (no testable behaviour)` included) into the `##` sections of the same names right after `## Context`, and its `### Constraints` into `## Decisions that apply`.
- **An `odhyp skill` finding outside the odhyp repo** (no `plugins/odhyp/.claude-plugin/plugin.json` at the repo root): the installed plugin is read-only, so print the ticket with `id: T-XXXX` for the user to number and copy into the odhyp repo; write nothing.
- **Self-contained:** a fresh agent with only this ticket must be able to finish it. Copy into `## Decisions that apply` every spec decision the ticket depends on; never write "see spec". Copy the glossary entries (from the spec's `## Design` or the shape summary's `## Glossary`) whose terms the ticket introduces, changes or removes into its `## Decisions that apply` under a `Glossary:` line, so each entry lands in exactly one ticket. Name the files (a light ticket may leave `## Files` out), write checkable acceptance criteria that check behaviour or structure (what exists, what no longer exists, which tests pass), never a line, file or test count, and fence the scope in `## Out of scope`. Counts and `path:line` details belong in `## Context` as evidence, each marked with the date it was true (`as of <today>`).
- `diagrams` lists each existing diagram file whose code the ticket changes, or `[]`.
- A trivial-bug `fix` states its known cause in one line in `## Context` and skips the root-cause sections.
- **Light ticket:** when the work is a small agreed change or a trivial-bug `fix` touching one or two files, with no spec decisions, glossary entries or diagnose finding to copy, write the light body from the ticket format on your own (no need to ask): start from `ticket.md` and delete the optional sections it leaves out. Anything else gets the full body.

**Done when** every part of the spec (or the agreed change) is covered by exactly one ticket.

Write each ticket to `<tickets>/NNNN-short-slug.md`, uncommitted. In chat, show only a table (ID, title, type, depends on, path) and, under it, one line per ticket for anything it adds beyond the spec or the agreed change. The user reads the files themselves. For an `odhyp skill` finding outside the odhyp repo (see above) there are no files, so print those tickets in full; the rest are written as above.

## 3. Confirm

Ask the user to approve the tickets or ask for changes. For each revision request, edit the files and report one line per changed ticket saying what changed; reprint a printed ticket in full. When a revision drops or merges tickets, delete the files no longer used and renumber the rest of this run's files (file name, `id`, and every `depends_on` or mention that names them) so the IDs stay consecutive. Only an explicit approval ends the loop; a reply that approves and also asks for a change is a revision and needs another round. Never skip the loop. If the user rejects or drops the tickets, delete the files this run wrote, and nothing else.

## 4. Commit

On approval, commit the written tickets (an `odhyp skill` finding outside the odhyp repo has none, see step 2). No written tickets: skip this step.

1. If there is a spec: append the new IDs to its `tickets:` (keep the IDs already there) and set `status: accepted`.
2. For each written ticket made from a finding that has a line in a ticket's `Findings (review):` entry (always so for `T-NNNN N`), and only when that reviewed ticket is `resolved`, append `(ticketed T-MMMM)`, T-MMMM being the new ticket's ID, to the end of that line, so a later `to-tickets` or `implement` skips it. When the reviewed ticket is not `resolved`, leave its file untouched (it holds that ticket's uncommitted work) and say in step 5 that the line stays unmarked, so a later review of that ticket may offer the finding again.
3. Stage only those files: `git add` the ticket files, the spec file, any ticket file marked in item 2, and any diagram `shape` drew in this conversation that is still uncommitted (otherwise `/implement` refuses on the dirty tree). Never `git add -A`.
4. Commit only those files, so anything the user already had staged stays out: `git commit -m "docs(tickets): add T-NNNN to T-MMMM" -- <files>` (one ticket: `docs(tickets): add T-NNNN <slug>`), with no `Refs:` footer. Never push.

## 5. Report

List the tickets (ID, title, status, depends on) and give the commit hash, if any. When the input was findings from a numbered list in this conversation and that list has findings this run did not ticket and that were not already applied, list their numbers and say to run their next skill (e.g. `/implement N`) before any `/clear`, since they exist only in this session; those that also have a line in a ticket's `Findings (review):` entry can instead wait for `T-NNNN N` after the `/clear`. For each ticketed finding of a reviewed ticket that is not `resolved`, say its line stays unmarked (step 4). Next step: `/clear`, then `/implement @<tickets>/NNNN-slug.md` for the first written ticket.
