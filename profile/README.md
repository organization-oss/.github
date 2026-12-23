1. [Projects](#projects)
   - [dashboards](#dashboards)
   - [games](#games)
   - [languages](#languages)
2. [Rules](#rules)
   - [How it works](#how-it-works)
   - [Working rhythm](#working-rhythm)
   - [Agents](#agents)
   - [Budgets](#budgets)

## Projects

### dashboards

Async data ingestors and static dashboards. Data lives in the repository under
`data/` and renders as static GitHub Pages; there is no runtime backend.

- [`devops`](https://github.com/organization-oss/devops)
- [`lottery`](https://github.com/organization-oss/lottery)
- [`news`](https://github.com/organization-oss/news)
- [`routine`](https://github.com/organization-oss/routine)
- [`stocks`](https://github.com/organization-oss/stocks)

### games

Play-and-forget static games: no accounts, no database, no progress storage.
Game state lives only in the current browser session on GitHub Pages.

- [`2048`](https://github.com/organization-oss/2048)
- [`checkers`](https://github.com/organization-oss/checkers)
- [`chess`](https://github.com/organization-oss/chess)
- [`crosswords`](https://github.com/organization-oss/crosswords)
- [`go`](https://github.com/organization-oss/go)
- [`logic-grid`](https://github.com/organization-oss/logic-grid)
- [`minesweeper`](https://github.com/organization-oss/minesweeper)
- [`sudoku`](https://github.com/organization-oss/sudoku)

### languages

Reference packages and SDK notes for languages, formats, and infrastructure
tools. Mostly with little or no direct runtime usage: conventions, small
examples, and reusable patterns to copy from.

- [`assembly`](https://github.com/organization-oss/assembly)
- [`c`](https://github.com/organization-oss/c)
- [`cpp`](https://github.com/organization-oss/cpp)
- [`csharp`](https://github.com/organization-oss/csharp)
- [`css`](https://github.com/organization-oss/css)
- [`csv`](https://github.com/organization-oss/csv)
- [`docker`](https://github.com/organization-oss/docker)
- [`golang`](https://github.com/organization-oss/golang)
- [`graphql`](https://github.com/organization-oss/graphql)
- [`haskell`](https://github.com/organization-oss/haskell)
- [`html`](https://github.com/organization-oss/html)
- [`java`](https://github.com/organization-oss/java)
- [`json`](https://github.com/organization-oss/json)
- [`kotlin`](https://github.com/organization-oss/kotlin)
- [`lua`](https://github.com/organization-oss/lua)
- [`markdown`](https://github.com/organization-oss/markdown)
- [`prolog`](https://github.com/organization-oss/prolog)
- [`protobuf`](https://github.com/organization-oss/protobuf)
- [`python`](https://github.com/organization-oss/python)
- [`ruby`](https://github.com/organization-oss/ruby)
- [`rust`](https://github.com/organization-oss/rust)
- [`shell`](https://github.com/organization-oss/shell)
- [`sql`](https://github.com/organization-oss/sql)
- [`swift`](https://github.com/organization-oss/swift)
- [`terraform`](https://github.com/organization-oss/terraform)
- [`typescript`](https://github.com/organization-oss/typescript)
- [`wat`](https://github.com/organization-oss/wat)
- [`wit`](https://github.com/organization-oss/wit)
- [`yaml`](https://github.com/organization-oss/yaml)

## Rules

Every repo uses the same `main-protection` ruleset: PRs only, squash merge,
linear history, no force-push or deletion, no bypass. Agents do the bulk of the
work and open PRs; the main account does the final review and merge. Small tweaks
can be committed directly on a PR branch when that's faster than asking an agent.
Never push to `main`, merge, or bypass rules from the terminal.

AI handles the heavy lifting — querying, exploring, and producing code. Human
review is the final gate before merge: accept a great PR, reset a bad one, and
step in manually on almost-right PRs where regenerating everything would be
wasteful. Perfect PRs need little input; bad ones need a restart; almost-right
ones are where manual care matters most. Less manual work means the process is
working well. Using only AI is the end goal; until then, keep improving the
workflow.

Working solo with AI means owning the problem and the judgment; the agent does
the typing. Keep PRs small (≤4 files, ≤250 lines, ≤5 commits), one issue at a
time. Review the latest push against the issue and CI, not just the first draft.
If a PR is almost right, edit the branch manually; if it is badly wrong, rewrite
the issue and restart. If an agent fails twice, stop and improve the issue,
`AGENTS.md`, or workflow instead of looping. `AGENTS.md` is the repository
contract; secrets stay in org Actions secrets, apps only see public org repos,
and `private` stays personal. Prefer improving the workflow over adding more
manual steps.

Every issue must have:

1. **Problem and outcome** — what is wrong or missing, and why it matters.
2. **Scope and acceptance criteria** — what is in/out, and how done is checked.
3. **Context and evidence** — constraints, links, repro, risks.

Every PR must have:

1. **Linked issue and summary** — what changed and why; small, reviewable diff.
2. **Verification** — tests/CI evidence and how to reproduce it.
3. **Risk and rollback** — security/data impact, rollback path, no rule bypass.

### How it works

```mermaid
flowchart TD
    subgraph MANUAL_START["1–2 · Manual"]
        A["1. Phone AI chat (60 min)"] --> B["2. Formal issue on computer (30 min)"]
    end

    subgraph AUTO["3–4 · Automated"]
        C["3. Agents work the issue<br/>background"] --> D["4. PR ready for review"]
    end

    subgraph MANUAL_END["5–6 · Manual"]
        E["5. Review and merge (squash) (3 h)"] --> F["6. Publish and back up release (5 min)"]
    end

    B --> C
    D --> E
```

One understood release beats many unreviewed changes.

### Working rhythm

This workspace is managed from a separate Ubuntu boot dedicated to focused work.
The goal is to allocate time to a daily habit rather than rush a specific task.
Off days happen for health, life, or occasions; when working, output may come in
bulk. The longer-term averages leave room for those gaps.

### Agents

- `agent-scheduled` — runs on a schedule, roughly once a day.
- `agent-reactive` — runs on events like comments or PR activity.
- They only cover the automated loop from issue to PR ready for review.

### Budgets

#### Time budget

| Step | Mode | L | Target | R |
| :--- | :--- | ---: | ---: | ---: |
| 1. Phone AI chat | manual | 30 min | 60 min | 90 min |
| 2. Formal issue on computer | manual | 15 min | 30 min | 45 min |
| 3–4. Agents work issue → PR ready | automated | background | background | background |
| 5. Review and merge (squash) | manual | 2 h | 3 h | 3.5 h |
| 6. Publish and back up release | manual | 5 min | 5 min | 15 min |
| **Human time total** | | **~2 h 50 min** | **~4 h 35 min** | **6 h** |

#### Expected output

| Output | ~Day | ~Week | ~Month | ~Year |
| :--- | ---: | ---: | ---: | ---: |
| Merged PRs | 5 | 30 | 100 | 1,000 |
| New issues | 5 | 30 | 100 | 1,000 |

#### API spend (illustrative, same daily workload)

| Model | ~Day | ~Week | ~Month | ~Year |
| :--- | ---: | ---: | ---: | ---: |
| DeepSeek Flash | ~$1 | ~$7 | ~$30 | ~$365 |
| DeepSeek Pro | ~$2 | ~$14 | ~$60 | ~$730 |
| Gemini Flash | ~$3 | ~$21 | ~$90 | ~$1,095 |
| Claude Haiku | ~$4 | ~$28 | ~$120 | ~$1,460 |
| OpenAI mid-tier | ~$5 | ~$35 | ~$150 | ~$1,825 |

Scheduled window: run scheduled workflows between **09:00–21:00 BRT**. Avoid
scheduling work outside this window. Prefer scheduled runs over manual triggers —
most tasks should not need a manual trigger, though manual runs are fine when
useful. Keep prompt prefixes and repository context stable so most input tokens
hit the prompt cache. Peak API pricing applies Mon–Fri 03:00–07:00 BRT and
Sun–Thu 22:00–01:00 BRT.
