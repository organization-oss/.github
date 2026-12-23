# organization-oss

An open-source collection of projects by a solo developer, built from previous
experience and study. When I hit an engineering problem, I add the result here —
generic building blocks, not branded products.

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
        A["1. Phone AI chat"] --> B["2. Formal issue on computer"]
    end

    subgraph AUTO["3–4 · Automated"]
        C["3. Agents work the issue"] --> D["4. PR ready for review"]
    end

    subgraph MANUAL_END["5–6 · Manual"]
        E["5. Review and merge (squash)"] --> F["6. Publish and back up release"]
    end

    B --> C
    D --> E
```

One understood release beats many unreviewed changes.

### Agents

- `agent-scheduled` — runs on a schedule, roughly once a day.
- `agent-reactive` — runs on events like comments or PR activity.
- They only cover the automated loop from issue to PR ready for review.

### Budgets

`L` = floor, `?` = target, `R` = roof. Aim to stay inside `L–R` around `?`;
some days land a little above or below the target.

#### Daily workflow

| Task | Mode | L | ? | R |
| :--- | :--- | ---: | ---: | ---: |
| Chat & thinking (step 1) | manual, phone | 30 min | 45 min | 90 min |
| Issue triage & writing (step 2) | manual, computer | 15 min | 30 min | 45 min |
| Agent loop (steps 3–4) | automated | background | background | background |
| Review & merge (step 5) | manual, computer | 70 min | 140 min | 210 min |
| Release & backup (step 6) | manual, computer | 10 min | 20 min | 30 min |
| **Human time total** | | **125 min** | **235 min** | **375 min** |
| Merged PRs | daily | 5 | 10 | 15 |
| New issues | daily | 5 | 10 | 15 |

#### DeepSeek API spend

| Window | L | ? | R |
| :--- | ---: | ---: | ---: |
| Per day | $0.50 | $1.00 | $1.50 |
| Per week | $3.50 | $7.00 | $10.50 |
| Per month (30 days) | $15.00 | $30.00 | $45.00 |
| Per year (365 days) | $182.50 | $365.00 | $547.50 |

Assumes `deepseek-flash` token pricing with a mix of off-peak/peak and
prompt-cache hits; roughly $0.10 per merged PR at target (10/day), before
retries. GitHub-hosted Actions are free on public repos.

Scheduled window: run scheduled workflows between **09:00–21:00 BRT**. Avoid
scheduling work outside this window. Prefer scheduled runs over manual triggers —
most tasks should not need a manual trigger, though manual runs are fine when
useful. Keep prompt prefixes and repository context stable so most input tokens
hit the prompt cache. Peak API pricing applies Mon–Fri 03:00–07:00 BRT and
Sun–Thu 22:00–01:00 BRT.

## dashboards

Async data ingestors and static dashboards. Data lives in the repository under
`data/` and renders as static GitHub Pages; there is no runtime backend.

- [`devops`](https://github.com/organization-oss/devops)
- [`lottery`](https://github.com/organization-oss/lottery)
- [`news`](https://github.com/organization-oss/news)
- [`routine`](https://github.com/organization-oss/routine)
- [`stocks`](https://github.com/organization-oss/stocks)

## games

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

## languages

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
