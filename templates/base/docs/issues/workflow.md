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
the unbounded backlog; the Project shows the active picture. Lane meanings,
simple state flow, and limits are in
[`project-board.md`](project-board.md).

Detailed state-machine transition automation is tracked in
[`organization-oss/yaml#16`](https://github.com/organization-oss/yaml/issues/16).

Rules:

- Raw `.md` issue creation is manual.
- GitHub issue creation and Project card management are automated.
- `docs/issues/` is the unbounded backlog; the Project shows only the active
  set.
- `to do 🟣` is uncapped; new tasks must survive the `filter 🔵`/`waiting 🌸`
  checks.
- Match existing issues by their title prefix `[<rank>] <Title>`.
- `parent` issues are tracking only: skip them in the pump.
- `unfinished 🟢` is at most **1 draft PR per repository**.
- `reviewing 🔴` and `to fix 🟠` share the hard cap of **3 open PRs per
  repository**.
- `to fix 🟠` is triage: patch back to `reviewing 🔴`, or abort with a note and
  close the PR; never move a half-dead PR back to `to do 🟣`.
- Merged/closed work leaves the board; there is no `Backlog` or `done` lane.
- Create Projects lazily per repository when work starts.
