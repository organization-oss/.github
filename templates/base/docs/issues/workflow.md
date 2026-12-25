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
    TODO["Project: 🟣 to do"]
    DOING["Project: 🟢 doing"]
    REVIEW["Project: 🔴 review"]
    CLOSED["Issue closed / PR merged"]
    WAIT["Project: 🌸 waiting"]
    BLOCK["Project: 🔵 blocked"]

    BL --> PUMP
    PUMP -->|"next highest-ranked unpublished .md"| TODO
    TODO -->|"work starts"| DOING
    DOING -->|"open PR or ready"| REVIEW
    REVIEW -->|"PR merged"| CLOSED
    CLOSED -->|"closing PR deletes .md"| BL
    WAIT -.->|"blocks"| BLOCK
    WAIT -->|"external change unlocks action"| TODO
    BLOCK -.->|"revisit when blocker clears"| TODO
```

Rules:

- Raw `.md` issue creation is manual.
- GitHub issue creation and Project card management are automated.
- `docs/issues/` is the unbounded backlog; the Project shows only the active
  set.
- `to do` is uncapped on organization and private boards. The pump promotes the
  next highest-ranked `.md` files that do not have a GitHub issue yet.
- Match existing issues by their title prefix `[<rank>] <Title>`.
- `parent` issues are tracking only: skip them in the pump.
- Refill triggers: issue closed or merged, or a scheduled run.
- Project lanes run left to right:
  `🔵 blocked` → `🔴 review` → `🟢 doing` → `🟣 to do` → `🌸 waiting`.
  There is no `Backlog` lane.
- Create Projects lazily per repository when work starts.
