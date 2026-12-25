# Project board

The Project board is the visual execution view. `docs/issues/` remains the
unbounded backlog; the board only shows the active picture. Lanes run left to
right in the current board order.

| Lane | Why we need it | Example issue | Limit / cadence |
| --- | --- | --- | --- |
| **waiting 🌸** | Wonderland reminder to check a condition or external change that does not exist yet — like a medication that has not been created. Revisit periodically; if reality changes, promote a concrete task to `to do 🟣`. | Upstream contract change or a condition with no known fix yet | Uncapped; review monthly/quarterly |
| **review 🔴** | Open, non-draft PRs ready for careful inspection. Review is fluid and is capped by the number of opened PRs per repository. | Review issue-backup PR | **3 opened PRs per repository** |
| **doing 🟢** | The current task for the current repository — Itachi's crow with Shisui's eye: quickly produce a valid PR. Keep one draft PR per repository; a single PR may solve more than one issue. Pick only a valid, relevant, decent task. | Define organization structure | **1 draft PR per repository** |
| **blocked 🔵** | Madara's wonderland filter: a reminder of what cannot be done and why. Check `to do 🟣` candidates against these limits; if a task conflicts (for example, updating a routine with blood donation under a condition that makes it unviable), delete the task instead of carrying it forward. | Unsafe high-impact activity while a condition is unresolved | Uncapped; revisit when the linked waiting condition changes |
| **to do 🟣** | Ready, valid tasks that survive the blocked/waiting filter. Pick the most relevant and decent task; avoid Sasuke-style paranoia that tries to do anything. | Define repository policy model | **Uncapped** |

## Rules

- `waiting 🌸` is a reminder and root condition; it is not actionable yet. A
  waiting item may unlock a future task, or later explain a `blocked 🔵`
  constraint.
- `review 🔴` represents open, non-draft PRs: up to **3 opened PRs per
  repository**.
- `doing 🟢` holds the current task and at most **1 draft PR per repository**.
  One draft PR may solve more than one issue; keep only the most relevant,
  valid task.
- `blocked 🔵` is Madara's filter and constraint reminder, not a completed
  task. `to do 🟣` tasks must pass this filter; invalid tasks are deleted.
- When a draft PR becomes ready, it moves from `doing 🟢` to `review 🔴`.
- A merged/closed PR leaves the board. There is no `done` lane and no
  `Backlog` lane; `docs/issues/` is the backlog.
- `to do 🟣` is uncapped on organization and private boards.
- `waiting 🌸` is uncapped; review it on a recurring cadence.
- `blocked 🔵` is uncapped; revisit when its linked waiting condition changes.

## Madara / blocked

Blue is Madara: mastery of limits. Most things are technically possible, but
not all at once or in any order. Blocked paths and reminders are risk
management, not surrender or pause: avoid actions whose risk or cost outweighs
the benefit while the waiting condition holds. Know which battles are worth
pursuing, and when an unwanted battle appears, play the best deck available
with current knowledge.

## Color legend

The lane colors come from the Uchiha Susanoo:

```text
waiting 🌸 — pink — Sarada: represents the waiting queue
review 🔴 — red — Itachi: reviews things with carefulness
doing 🟢 — green — Shisui: gets things done quickly with AI
blocked 🔵 — blue — Madara: defines what is possible and the rule system
to do 🟣 — purple — Sasuke: keeps wondering about the next tasks to do
```
