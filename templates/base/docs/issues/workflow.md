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
the unbounded backlog; the Project `Todo` lane is WIP-limited to `N` items.

```mermaid
flowchart LR
    BL["Ranked docs/issues backlog"]
    PUMP["Automated mise-en-place pump"]
    TODO["Project: Todo lane"]
    IP["Project: In Progress"]
    IR["Project: In Review"]
    DONE["Project: Done/Merged"]

    BL --> PUMP
    PUMP -->|"slots = N - current Todo count"| TODO
    TODO -->|"work starts"| IP
    IP --> IR
    IR --> DONE
    DONE -->|"issue closed; closing PR deletes .md"| BL
```

Rules:

- Raw `.md` issue creation is manual.
- GitHub issue creation and Project card management are automated.
- `docs/issues/` is the unbounded backlog; the Project shows only the active
  set.
- `Todo` is capped at `N` items; the default is `N = 5`.
- Each pump run computes `slots = max(0, N - current Todo count)` and promotes
  the highest-ranked `.md` files that do not have a GitHub issue yet.
- Match existing issues by their title prefix `[<rank>] <Title>`.
- `parent` issues are tracking only: skip them when filling Todo slots and do
  not count them toward `N`.
- `blocked` is a GitHub label, not a Project lane.
- Refill triggers: issue closed or merged, a card leaves Todo, or a scheduled
  run.
- Project lanes run left to right:
  `Done/Merged` → `In Review` → `In Progress` → `Todo`. There is no `Backlog`
  lane.
- Create Projects lazily per repository when work starts.
