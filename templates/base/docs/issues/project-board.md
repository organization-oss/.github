# Project board

The Project board is the visual execution view; `docs/issues/` is the backlog.
Lanes run left to right:

| Lane | What it means | Example | Limit |
| --- | --- | --- | --- |
| **waiting 🌸** | A reminder to check a condition or external change | Upstream change or a condition with no known fix | No cap |
| **reviewing 🔴** | Open work waiting on review | Open PR | **3**, shared with `to fix 🟠` |
| **to fix 🟠** | Things got messed up and must go back; returned from review | PR with requested changes | **3**, shared with `reviewing 🔴` |
| **unfinished 🟢** | Active new work being drafted | Draft PR | **1** draft PR per repo |
| **filter 🔵** | What should not be done; Madara filter that removes invalid `to do` tasks | Unsafe action while a condition is unresolved | No cap |
| **to do 🟣** | Valid sorted tasks surviving the filter/waiting queue | Define repository policy model | No cap |

## State flow

- Draft to PR: `unfinished 🟢` → `reviewing 🔴`.
- Something appears wrong: `reviewing 🔴` → `to fix 🟠`.
- Fixed: `to fix 🟠` → `reviewing 🔴`.
- Wrong direction: write a note, close the PR, discard; create a fresh clean
  task in `to do 🟣` only if the goal still matters.
- Merged/closed PRs leave the board; there is no `done` or `Backlog` lane.
- `to fix 🟠` never moves a half-dead PR back to `to do 🟣`.

Detailed state-machine automation is tracked in
[`organization-oss/yaml#16`](https://github.com/organization-oss/yaml/issues/16).

## Uchiha color legend

```text
waiting 🌸 — pink — Sarada: the waiting queue
reviewing 🔴 — red — Itachi: never died; keeps monitoring Sarada
to fix 🟠 — orange — Obito: alive but hidden, handling Shisui's mistakes
unfinished 🟢 — green — Shisui: alive, gets things done quickly with AI
filter 🔵 — blue — Madara: defines limits; Sasuke still fears him
to do 🟣 — purple — Sasuke: wonders about the next tasks
```
