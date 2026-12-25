# Project board

The Project board is the visual execution view. `docs/issues/` remains the
unbounded backlog; the board only shows the active picture. Lanes run left to
right, and tasks move through the state machine below.

```mermaid
flowchart LR
    WAIT["waiting 🌸<br/>check condition"]
    FILTER["filter 🔵<br/>what should not be done"]
    TODO["to do 🟣<br/>valid sorted tasks"]
    UNFIN["unfinished 🟢<br/>draft PR · max 1"]
    REVIEW["reviewing 🔴<br/>open PR · shared max 3"]
    FIX["to fix 🟠<br/>triage · shared max 3"]
    DONE["Done<br/>PR merged"]
    ABORT["Aborted<br/>note + closed PR"]

    WAIT -->|condition defines constraint| FILTER
    FILTER -.->|revisit when condition changes| WAIT
    FILTER -->|filter candidates; delete invalid| TODO
    TODO -->|pick most relevant valid task| UNFIN
    UNFIN -->|draft PR ready| REVIEW
    REVIEW -->|changes requested / CI fails| FIX
    FIX -->|small patch| REVIEW
    FIX -->|abort: note + close PR| ABORT
    ABORT -.->|goal still matters: fresh task| TODO
    WAIT -.->|world changes: unlock new task| TODO
    REVIEW -->|PR merged| DONE

    classDef waiting fill:#f9a8d4,stroke:#be185d,color:#500724
    classDef filter fill:#93c5fd,stroke:#1d4ed8,color:#172554
    classDef todo fill:#c4b5fd,stroke:#6d28d9,color:#2e1065
    classDef unfinished fill:#86efac,stroke:#15803d,color:#052e16
    classDef reviewing fill:#fca5a5,stroke:#b91c1c,color:#450a0a
    classDef tofix fill:#fdba74,stroke:#c2410c,color:#431407
    classDef terminal fill:#e5e7eb,stroke:#4b5563,color:#111827

    class WAIT waiting
    class FILTER filter
    class TODO todo
    class UNFIN unfinished
    class REVIEW reviewing
    class FIX tofix
    class DONE,ABORT terminal
```

| Lane | Why we need it | Example issue | Limit / cadence |
| --- | --- | --- | --- |
| **waiting 🌸** | A reminder to check a condition or external world change that does not exist yet. Revisit periodically; if reality changes, promote a concrete task to `to do 🟣`. | Upstream contract change or a condition with no known fix yet | No cap; periodic review |
| **to fix 🟠** | Triage gate for open PRs returned from review or failing CI. Two exits only: patch and return to `reviewing 🔴`, or abort with a note and close the PR. | Open PR with requested changes or failing checks | **3**, shared total ≤ 3 with `reviewing 🔴` |
| **reviewing 🔴** | Done work waiting on review — open non-draft PRs. | Open PR | **3**, shared total ≤ 3 with `to fix 🟠` |
| **unfinished 🟢** | Active new work being drafted — the single current task for the repo. | Draft PR | **1** draft PR per repo |
| **filter 🔵** | Madara's wonderland filter: reminders of what should not be done and why. Check `to do 🟣` candidates against these limits; delete tasks that conflict. | Unsafe action while a condition is unresolved | No cap; revisit when the condition changes |
| **to do 🟣** | Ready, valid tasks that survive the waiting/filter rules. Pick the most relevant and decent task. | Define repository policy model | Uncapped |

## Rules

- `waiting 🌸` is a reminder/root condition. Its condition defines a `filter 🔵`
  constraint; revisit the filter when the condition changes.
- `filter 🔵` prunes `to do 🟣`: if a candidate conflicts with a known limit,
  delete it instead of carrying it forward.
- `unfinished 🟢` is strictly for drafting new work: at most **1 draft PR per
  repository**. It moves to `reviewing 🔴` when the draft PR is ready.
- `reviewing 🔴` is open work waiting on review. Together with `to fix 🟠`, it
  shares the hard cap of **3 open PRs per repository**.
- `to fix 🟠` is a short-lived triage lane, not a second backlog:
  - **Patch:** small mistake/salvageable failure → fix and return to
    `reviewing 🔴`.
  - **Abort:** wrong direction/total failure → write a short note about what
    failed, close the PR, and discard it. If the underlying goal still matters,
    create a fresh clean task in `to do 🟣`.
  - Never move a half-dead PR back to `to do 🟣`.
- A merged/closed PR leaves the board. There is no `done` lane and no
  `Backlog` lane; `docs/issues/` is the backlog.

## Madara / filter

Blue is Madara: mastery of limits. Most things are technically possible, but
not all at once or in any order. Blocked paths and filter reminders are risk
management, not surrender or pause: avoid actions whose risk or cost outweighs
the benefit while the waiting condition holds. Know which battles are worth
pursuing, and when an unwanted battle appears, play the best deck available
with current knowledge.

## Color legend

The lane colors come from the Uchiha Susanoo:

```text
waiting 🌸 — pink — Sarada: represents the waiting queue
to fix 🟠 — orange — Obito: bridges review and unfinished work; fixes feedback
reviewing 🔴 — red — Itachi: reviews things with carefulness
unfinished 🟢 — green — Shisui: gets things done quickly with AI
filter 🔵 — blue — Madara: defines what is possible and the rule system
to do 🟣 — purple — Sasuke: keeps wondering about the next tasks to do
```
