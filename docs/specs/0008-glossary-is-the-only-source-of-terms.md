---
id: S-0008
title: Glossary is the only source of terms
status: draft
tickets: []
---

## Problem

A new term's full entry is copied three times before it reaches the **Glossary**: from the **Shape** summary's `## Glossary` into the **Spec**'s `## Design`, from there into one **Ticket**, and finally into `GLOSSARY.md` by `implement` (ADR-0010). Those copies are noise and can drift, and other sessions cannot see the term until its **Ticket** is implemented.

## Goals / Non-goals

- Goal: `GLOSSARY.md` is the only place a term's definition lives; **Specs** and **Tickets** carry no glossary entries.
- Goal: an agreed term is written once, from the wording agreed in **Shape**, and every session after that commit sees it.
- Goal: a removed term still disappears in the same commit as the code that stops using it.
- Non-goal: rewriting the `Glossary:` blocks in T-0043 or in the released v0.9.0 and v0.10.0 **Specs** and **Tickets**.
- Non-goal: `code-review` checking that a **Ticket**'s pointed-to terms exist in the **Glossary**.
- Non-goal: any change to how **Survey** writes the **Glossary**.

## Design

1. `GLOSSARY.md` is the only source of term definitions. **Specs** carry no glossary entries; `to-spec` no longer copies the `## Glossary` list into `## Design`.
2. **Shape** keeps its `## Glossary` section: it is where a term is agreed, and it is chat output, not a stored source.
3. `to-spec` writes the added and changed entries from the **Shape** summary's `## Glossary` to the glossary file and commits it with the **Spec**s, in the same `docs(spec)` commit. It creates the file with a `# Glossary` H1 when the first term arrives, as `implement` does today. A missing `Glossary:` line: write nothing, say nothing.
4. For `spec: none` work, `to-tickets` does the same from the **Shape** summary and commits the glossary file with the **Tickets**. When a **Spec** exists, `to-tickets` writes no entries: `to-spec` already did.
5. Before writing, `to-spec` and `to-tickets` run `git status --porcelain -- <glossary file>`, as **Survey** does. Any output means uncommitted changes the commit would sweep in: they write no terms, name the file, and say to commit or stash it and run the skill again. The **Spec** or **Tickets** are still written and committed.
6. Each **Ticket** that introduces, changes or removes a term carries only a pointer line under `## Decisions that apply`, e.g. `Glossary: adds **Finding**, changes **Brief**, removes **Issue**`. Each term is named in exactly one **Ticket**. The pointer is for traceability; the definition stays in the **Glossary**. `to-tickets` takes the terms from the **Shape** summary's `## Glossary`, since the **Spec** no longer carries them.
7. `implement` deletes each removed term in its **Ticket**'s pointer from the glossary file, with every mention of it, in the code's commit. Removal waits for `implement` because the code still uses the term until the **Ticket** is done. `implement` no longer writes added or changed entries from a **Ticket**.
8. The direct path (**Shape** → `/implement this`) is unchanged: with no **Spec** or **Ticket**, `implement` applies every entry of the **Shape** summary's `## Glossary` (add, change, remove), as today.
9. A new ADR supersedes ADR-0010 and amends ADR-0009: `to-spec` and `to-tickets` now write the **Glossary** as well as read it, and terms other than removals land with the **Spec** or **Tickets**, not with the code. Accepted cost: a term can sit in the **Glossary** before its code exists, and dropping a **Spec** means dropping its terms by hand.
10. `docs/diagrams/data-flow.mmd` gains `toSpec → glossary` and `toTickets → glossary` edges ("agreed terms"), and the `implement → glossary` edge is relabelled "removed terms; direct-mode entries".

Check while breaking this down: whether `code-review`, `GLOSSARY-FORMAT.md`, `TICKET-FORMAT.md` or the contract check describe glossary entries inside **Tickets** or **Specs**; each such mention changes with this work.

## Decisions
