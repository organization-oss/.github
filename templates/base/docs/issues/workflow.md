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
[`project-board.md`](project-board.md) for lane meanings, colors, and limits.

```mermaid
flowchart LR
    BL["Ranked docs/issues backlog"]
    PUMP["Automated mise-en-place pump"]
    TODO["Project: to do 🟣"]
    DOING["Project: doing 🟢<br/>draft PR, max 1/repo"]
    REVIEW["Project: review 🔴<br/>open PRs, max 3/repo"]
    CLOSED["PR merged / issue closed"]
    WAIT["Project: waiting 🌸<br/>reminder to check"]
    BLOCK["Project: blocked 🔵<br/>Madara filter"]

    BL --> PUMP
    PUMP -->|"next highest-ranked unpublished .md"| TODO
    TODO -->|"pick most relevant valid task"| DOING
    DOING -->|"draft becomes ready"| REVIEW
    REVIEW -->|"PR merged"| CLOSED
    CLOSED -->|"closing PR deletes .md"| BL
    WAIT -->|"world changes unlock action"| TODO
    WAIT -.->|"explains constraint"| BLOCK
    BLOCK -.->|"filter todo; delete invalid tasks"| TODO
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
- `review 🔴` represents open, non-draft PRs: up to **3 opened PRs per
  repository**.
- `doing 🟢` represents the current task and at most **1 draft PR per
  repository**. One PR may solve more than one issue; pick only a valid,
  relevant task.
- `waiting 🌸` is a reminder/root condition. `blocked 🔵` is Madara's filter of
  constraints and reminders of what cannot be done and why; check `to do 🟣`
  candidates against it and delete invalid tasks.
- Refill triggers: issue closed or merged, or a scheduled run.
- Project lanes run left to right:
  `waiting 🌸` → `review 🔴` → `doing 🟢` → `blocked 🔵` → `to do 🟣`.
  There is no `Backlog` and no `done` lane.
- Create Projects lazily per repository when work starts.
