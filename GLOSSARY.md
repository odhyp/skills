# odhyp/skills

Personal agent skills that carry Odhy's ticket-based engineering workflow into every project.

### Skills

**Skill**:
A folder with a `SKILL.md` that an agent loads to follow a workflow.
_Avoid_: command, prompt

**Manual skill**:
A **Skill** only a person can start, used for anything with side effects or whose timing the person decides.
_Avoid_: user skill, slash command

**Auto skill**:
A **Skill** the agent starts by itself when the trigger condition in its description is met; other skills may chain to it.
_Avoid_: model skill, background skill

**Setup skill**:
The **Skill** run once per project to write its **Project config** and **Rules**.
_Avoid_: init, bootstrap

**Survey**:
The **Manual skill** that reads an existing codebase and drafts its missing **Glossary** entries, **Diagrams** and decisions, so a brownfield project starts the workflow with shared terms.
_Avoid_: adopt, onboard, backfill

**Shape**:
The conversation that turns an idea, even a vague one, a small change or a known-cause bug into agreed work before any **Spec** or **Ticket** exists.
_Avoid_: plan, refine, groom

**Diagnose**:
The **Skill** that reproduces a bug of unknown cause and finds its root cause from the code, then hands its numbered findings to `implement` or `to-tickets` the way **Shape** hands off agreed work.
_Avoid_: debug, triage

**Contract check**:
The dev-only **Manual skill** that reads every odhyp **Skill**, template, **Glossary** entry and decision and reports where they disagree; it writes nothing.
_Avoid_: lint, consistency audit

### Work items

**Ticket**:
One self-contained unit of work, sized for one fresh session; the handoff between contexts.
_Avoid_: issue, task, story

**Light ticket**:
A **Ticket** for a small change whose body keeps only Context, Acceptance criteria and Out of scope.
_Avoid_: mini ticket, short ticket

**Spec**:
The agreed design of a feature, background for its **Tickets** and the log of decisions changed during implementation.
_Avoid_: PRD, design doc, RFC

**Brief**:
What a review judges the work against: a **Ticket**, a **Spec**, or the original request when there is neither.
_Avoid_: requirements, context

**Follow-up**:
A **Ticket** written from a review finding, at the user's request.
_Avoid_: todo, tech debt item

**Release**:
A versioned cut of the project, with its resolved **Tickets** and done **Specs** archived under that version.
_Avoid_: deploy, ship

**Finding**:
One numbered problem that a review, **Diagnose** or a **Contract check** reports with its evidence; the user picks findings by number for `implement` or `to-tickets`.
_Avoid_: issue, remark

**Candidate**:
A decision **Survey** finds in the code with no stated reason, given as one line in its report for `/odhyp:to-adr` and never written as a file.
_Avoid_: draft ADR, proposal

**Prototype**:
A throw-away HTML page of variants with a pill to switch between them, built by **Shape** to settle a visual choice and deleted once it is settled.
_Avoid_: mockup, sample, demo

**Direct mode**:
The way `implement` builds small, well-understood work from a **Brief** with no **Ticket**: work found in this session, or a ticket's recorded review findings named as `T-NNNN N`, which survive a `/clear`; it never creates a ticket.
_Avoid_: quick mode, ad-hoc mode

### Project

**Project config**:
The odhyp block in a project's `CLAUDE.md` that names where **Specs**, **Tickets**, **Diagrams**, **Releases**, decisions and the **Glossary** live, plus its version files and changelog; its presence marks a project as using the workflow.
_Avoid_: settings, manifest

**Glossary**:
The project's file of its own terms, each with a one-line definition and rejected synonyms, that skills read so every session uses the same words; its path is in the **Project config**.
_Avoid_: dictionary, vocabulary, context file

**Diagram**:
A Mermaid `.mmd` file showing the project's infrastructure, architecture or data flow. Drawn only on request, when **Shape** settles structural work, or when **Survey** drafts the missing views of an existing codebase.
_Avoid_: chart, graph

**Rule**:
A written convention (e.g. SemVer, Conventional Commits) that the **Setup skill** places in a project for agents to read and follow.
_Avoid_: policy, standard, guideline

**Guardrail**:
Tooling that mechanically enforces a **Rule**, such as the commit-message hook.
_Avoid_: enforcement, lint (as a noun for this)

## Relationships

- A **Spec** has one or more **Tickets**; a **Ticket** has at most one **Spec**
- A **Ticket** may have a parent **Ticket** it was split from or follows up
- Tickets and Specs are numbered separately (`T-NNNN`, `S-NNNN`)
- A **Guardrail** enforces exactly one **Rule**; a **Rule** may have none
- The **Setup skill** writes the **Project config** and **Rules**; other **Skills** read them
