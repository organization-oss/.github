# Issue workflow

This document describes how ideas move from paper to the repository backlog and
into the GitHub issue tracker and Project board.

## Manual capture

Raw issue files are created by hand. Use paper or a notebook for early
thinking, refine with an AI model if useful, then commit the Markdown file
created from `template.md`.

```mermaid
flowchart LR
    PAPER["Paper and pen"] --> AI["AI model refinement"]
    AI --> MD["Manual commit:<br/>docs/issues/rank-slug.md"]
    MD --> BACKLOG["Ranked backlog<br/>numeric rank descending"]
```

## Automated issue management

GitHub issue creation and Project placement are automated. `docs/issues/` is
the unbounded backlog; the Project shows the active picture. See
[`project-board.md`](project-board.md) for the full state machine, lane
meanings, colors, and limits.

```mermaid
flowchart LR
    BL["Ranked docs/issues backlog"]
    PUMP["Automated mise-en-place pump"]
    TODO["Project: to do 🟣"]
    UNFIN["Project: unfinished 🟢<br/>draft PR, max 1/repo"]
    REVIEW["Project: reviewing 🔴<br/>open PR, shared max 3/repo"]
    FIX["Project: to fix 🟠<br/>triage, shared max 3/repo"]
    CLOSED["PR merged / issue closed"]
    ABORT["Aborted: note + closed PR"]
    WAIT["Project: waiting 🌸<br/>reminder to check"]
    FILTER["Project: filter 🔵<br/>what should not be done"]

    BL --> PUMP
    PUMP -->|"next highest-ranked unpublished .md"| TODO
    FILTER -->|"filter; delete invalid tasks"| TODO
    WAIT -->|"condition defines constraint"| FILTER
    TODO -->|"pick most relevant valid task"| UNFIN
    UNFIN -->|"draft PR ready"| REVIEW
    REVIEW -->|"changes requested / CI fails"| FIX
    FIX -->|"small patch"| REVIEW
    FIX -->|"abort"| ABORT
    ABORT -.->|"goal still matters: fresh task"| TODO
    REVIEW -->|"PR merged"| CLOSED
    CLOSED -->|"closing PR deletes .md"| BL
```

Rules:

- Raw `.md` issue creation is manual.
- GitHub issue creation and Project card management are automated.
- `docs/issues/` is the unbounded backlog; the Project shows only the active
  set.
- `to do 🟣` is uncapped on organization and private boards. The pump promotes
  the next highest-ranked `.md` files that do not have a GitHub issue yet.
- Match existing issues by their title prefix `[<rank>] <Title>`.
- `parent` issues are tracking only: skip them in the pump.
- `unfinished 🟢` is strictly for drafting new work: at most **1 draft PR per
  repository**.
- `reviewing 🔴` and `to fix 🟠` share the hard cap of **3 open PRs per
  repository**.
- `to fix 🟠` is a triage gate: patch back to `reviewing 🔴`, or abort with a
  note and close the PR. Never move a half-dead PR back to `to do 🟣`; create a
  fresh clean task only if the goal still matters.
- `waiting 🌸` is a reminder/root condition; `filter 🔵` holds the resulting
  constraints and deletes invalid `to do 🟣` tasks.
- Refill triggers: issue closed or merged, or a scheduled run.
- Project lanes run left to right:
  `waiting 🌸` → `to fix 🟠` → `reviewing 🔴` → `unfinished 🟢` → `filter 🔵` → `to do 🟣`.
  There is no `Backlog` and no `done` lane.
- Create Projects lazily per repository when work starts.
