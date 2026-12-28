# Project board

The Project board is the visual execution view; `docs/issues/` is the backlog.
It is the organization AI-workflow board; the private board is for old-school
manual work.

Columns are ordered **closest to done on the left**:

`to merge 🟠` → `to fix 🔴` → `in progress 🟢` → `active 🔵` → `milestone 🟡` → `to do 🟣` → `draft 🌸`

| Lane | Limit |
| --- | --- |
| **to merge 🟠** | **Tight** — ~1 ready PR |
| **to fix 🔴** | **Tight** — ~1 trigger; human or bot |
| **in progress 🟢** | **Tight** — ~1 draft PR |
| **active 🔵** | **Loose** — one active milestone with a few issues |
| **milestone 🟡** | **Loose** — a few candidate milestones |
| **to do 🟣** | **Infinite** |
| **draft 🌸** | **Infinite** |

Limits are guidance, not rigid counts: **Infinite** = unbounded, **Loose** = a
few are fine, **Tight** = about one at a time. Exact counts are consequences
described in each lane.

## Flow

Flow runs right-to-left from draft to done, while scanning left-to-right shows
what is closest to shipping.

- `draft 🌸` — raw desires, thoughts, and draft issues; ideas come and go, so
  the lane is unbounded.
- `draft 🌸` → `to do 🟣`: refine drafts into real, feasible, detailed issues;
  also unbounded.
- `to do 🟣` → `milestone 🟡`: group related child issues into a parent issue /
  milestone page and rank candidate next milestones. A few candidate milestones
  are fine. Example: keep the application running with one more page and select
  only the related tasks.
- `milestone 🟡` → `active 🔵`: pick the most important milestone/parent and
  push it to completion. Hold one active milestone with a few issues; finish
  all its issues before selecting the next group.
- `active 🔵` → `in progress 🟢`: active draft PR. About one draft PR at a
  time; OpenCode can pick these up.
- `in progress 🟢` → `to merge 🟠` when good, or `to fix 🔴` when broken.
- `to merge 🟠` → `to fix 🔴` if review/CI finds a problem; otherwise merge at
  the best moment. About one ready PR; the reviewer/merge step is deliberately
  slow to avoid a large queue and rework.
- `to fix 🔴` → `to merge 🟠` after a fix, or abort with a note and close the
  PR. Human or bot may trigger a fix; about one at a time.
- Merged/closed work leaves the board; there is no `done` or `Backlog` lane.
- Completing all issues in the active milestone usually produces a release
  attached to it.

## Color lore

```text
to merge 🟠 — orange — Obito: picks the best merge moment or sends back to Itachi
to fix 🔴 — red — Itachi: handles broken PRs; human or bot trigger
in progress 🟢 — green — Shisui: quick draft PRs with OpenCode
active 🔵 — blue — Madara: focuses on the selected milestone until done
milestone 🟡 — yellow — Naruto: groups and ranks candidate next milestones
to do 🟣 — purple — Sasuke: makes drafts real and feasible
draft 🌸 — pink — Sarada: captures raw desires and draft issues
```
