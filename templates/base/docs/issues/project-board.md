# Project board

The Project board is the visual execution view. `docs/issues/` remains the
unbounded backlog; the board only shows the active picture. Lanes run left to
right from "cannot do now" to the long-horizon waiting queue.

| Lane | Why we need it | Example issue | Limit / cadence |
| --- | --- | --- | --- |
| **🔵 blocked** | Leftmost reminder of something we cannot do right now — don't waste time here. These are consequences blocked by a waiting item or hard dependency. Must link the blocker. | Running and surfing, blocked by the cervical spine condition | Uncapped; revisit when the linked waiting item changes |
| **🔴 review** | Work is ready to inspect — PRs, feedback, pending decisions. | Review issue-backup PR | **3** WIP |
| **🟢 doing** | Temporary marker for the current task — the relay baton for work started today and finished later. | Define organization structure | **1** WIP |
| **🟣 to do** | Ready and actionable work; next tasks to pick up. | Get a tattoo — decide the "when" trigger, budget, artist | **Uncapped** |
| **🌸 waiting** | Rightmost "wonderland": root conditions or world changes outside our control. Low relevance now; revisit periodically. When reality changes, it unlocks a concrete action item and moves to **to do**. | HIV vaccine / cure; cervical spine condition | Uncapped; review monthly/quarterly |

## Rules

- **waiting is the root condition / external unlock.** There is no concrete
  action yet; record the limitation and mitigation while waiting (for example,
  condoms until an HIV vaccine exists), plus a review date.
- **blocked is the consequence.** It cannot proceed until its waiting/blocker
  resolves. Keep it on the left as a "do not waste time here" marker and link
  it to the waiting item.
- When a waiting item unlocks, review linked blocked items and move the
  now-actionable one to `to do`.
- `blocked` means **not completed** — never label it "done".
- `to do` is uncapped on both organization and private boards.
- `doing` is a relay marker: keep the card there while paused/resumed, but
  enforce WIP **1**.
- `review` is capped at **3**.
- Completed or merged work leaves the board; there is no `done` lane.
- There is no `Backlog` lane; `docs/issues/` is the backlog.

## Color legend

The lane colors come from the Uchiha Susanoo:

```text
🔵 blue   — Madara: defines what is possible and the rule system → blocked
🔴 red    — Itachi: reviews things with carefulness → review
🟢 green  — Shisui: gets things done quickly with AI → doing
🟣 purple — Sasuke: keeps wondering about the next tasks to do → to do
🌸 pink   — Sarada: represents the waiting queue → waiting
```
