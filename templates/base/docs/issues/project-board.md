# Project board

The Project board is the visual execution view. `docs/issues/` remains the
unbounded backlog; the board only shows the active picture. Lanes run left to
right from "cannot do now" to the long-horizon waiting queue.

| Lane | Why we need it | Example issue | Limit / cadence |
| --- | --- | --- | --- |
| **blocked 🔵** | Leftmost reminder of a path that is technically possible but not worth the risk or cost while a waiting condition holds. Consequence of a waiting item; link it. Don't waste time here. | Unsafe high-impact activity while a condition is unresolved | Uncapped; revisit when the linked waiting item changes |
| **review 🔴** | Work is ready to inspect — PRs, feedback, pending decisions. | Review issue-backup PR | **3** WIP |
| **doing 🟢** | Temporary marker for the current task — the relay baton for work started today and finished later. | Define organization structure | **1** WIP |
| **to do 🟣** | Ready and actionable work; next tasks to pick up. | Define repository policy model | **Uncapped** |
| **waiting 🌸** | Rightmost "wonderland": root conditions or world changes outside our control. Low relevance now; revisit periodically. When reality changes, it unlocks a concrete action item and moves to **to do**. | Upstream contract change or a condition with no known fix yet | Uncapped; review monthly/quarterly |

## Rules

- **waiting 🌸 is the root condition / external unlock.** There is no concrete
  action yet; record the limitation and mitigation while waiting, plus a review
  date.
- **blocked 🔵 is the consequence.** It cannot proceed until its waiting/blocker
  resolves. Keep it on the left as a "do not waste time here" marker and link
  it to the waiting item.
- The flow is `doing 🟢 → review 🔴` when active work becomes a PR, and
  `waiting 🌸 → blocked 🔵` when a root condition closes a life path.
- When a waiting item unlocks, review linked blocked items and move the
  now-actionable one to `to do 🟣`.
- `blocked 🔵` means **not completed** — never label it "done".
- `to do 🟣` is uncapped on organization and private boards.
- `doing 🟢` is a relay marker: keep the card there while paused/resumed, but
  enforce WIP **1**.
- `review 🔴` is capped at **3**.
- Completed or merged work leaves the board; there is no `done` lane.
- There is no `Backlog` lane; `docs/issues/` is the backlog.

## Madara / blocked

Blue is Madara: mastery of limits. Most things are technically possible, but
not all at once or in any order. Blocked paths are risk management, not
surrender or pause: avoid actions whose risk or cost outweighs the benefit
while the waiting condition holds. Know which battles are worth pursuing, and
when an unwanted battle appears, play the best deck available with current
knowledge.

## Color legend

The lane colors come from the Uchiha Susanoo:

```text
blocked 🔵 — blue — Madara: defines what is possible and the rule system
review 🔴 — red — Itachi: reviews things with carefulness
doing 🟢 — green — Shisui: gets things done quickly with AI
to do 🟣 — purple — Sasuke: keeps wondering about the next tasks to do
waiting 🌸 — pink — Sarada: represents the waiting queue
```
