# organization-oss

An open-source collection of projects by a solo developer working through
previous experiences and studies. Whenever I hit an engineering problem, the
goal is to eventually add the solution here. Think generic medication, not
branded high-quality products: practical building blocks, references, and
experiments shared as-is.

## Rules

Every repository must have the standard `main-protection` ruleset enabled:
pull requests only, squash merge, linear history, no force push or deletion,
and no bypass actors. Changes ship through PRs opened by `agent-scheduled` or
`agent-reactive`; the apps never approve or merge. Do not push, merge, or bypass
rules from the terminal.

This flow exists for code quality, not speed. Speed will not make things better;
lots of low-value commits do not help. Spend most of the time thinking about what
needs to be done and understanding what is added. A hundred pages in a day is
possible, but most websites never had that many pages before a profit breaking
point. AI is a shortcut for producing code lines; human review is the key part.
Once AI can produce 100% correct code, engineering is not useful anymore — until
then this is a snapshot of my interpretation of the software.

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
    subgraph FAST["Fast · many ideas · manual"]
        A["1. Talk with an AI chat from phone"]
        B["2. Turn the outcome into a formal issue from computer"]
        A --> B
    end

    subgraph AUTO["Automated loop"]
        C["3. agent-scheduled ⇄ agent-reactive<br/>issue ⇄ commits ⇄ comments ⇄ PR ready for review"]
    end

    subgraph SLOW["Slow · careful · manual"]
        D["4. Review the PR"]
        E["5. Merge (squash)<br/>event-based GitHub Actions deploy"]
        F["6. Publish and back up the release"]
        D --> E --> F
    end

    B --> C --> D

    classDef manual fill:#fff4e5,stroke:#b26a00,color:#1f1f1f
    classDef auto fill:#e7f5ff,stroke:#1c7ed6,color:#1f1f1f
    class A,B,D,E,F manual
    class C auto
```

Better one understood release than many unreviewed changes.

### Agents

- `agent-scheduled` — deterministic time-based runs, roughly once a day.
- `agent-reactive` — event-driven runs triggered by comments or PR activity.
- Together they cover only the automated middle: from issue to PR ready for review.

### Budgets

#### Daily workflow

| Task | Mode | Floor | Roof | Target |
| :--- | :--- | ---: | ---: | ---: |
| Chat & thinking (step 1) | manual, phone | 30 min | 90 min | 45 min |
| Issue triage & writing (step 2) | manual, computer | 15 min | 45 min | 30 min |
| Agent loop (step 3) | automated, scheduled + reactive | background | background | background |
| Review the PR (step 4) | manual, computer | 60 min | 180 min | 120 min |
| Merge & deploy (step 5) | manual gate + event-based Actions | 5 min | 15 min | 10 min |
| Release & backup (step 6) | manual, computer | 5 min | 20 min | 10 min |
| **Human time total** | | **115 min** | **350 min** | **215 min** |
| Merged PRs | daily | 5 | 15 | 10 |
| New issues | daily | 5 | 15 | 10 |

#### DeepSeek API spend

| Window | Floor | Roof | Target |
| :--- | ---: | ---: | ---: |
| Per day | $0.50 | $1.50 | $1.00 |
| Per week | $3.50 | $10.50 | $7.00 |
| Per month (30 days) | $15.00 | $45.00 | $30.00 |
| Per year (365 days) | $182.50 | $547.50 | $365.00 |

Assumes `deepseek-flash` token pricing with a mix of off-peak/peak and
prompt-cache hits; roughly $0.10 per merged PR at target (10/day), before
retries. GitHub-hosted Actions are free on public repos.

Off-peak window: run `agent-scheduled` and manual agent triggers between
**09:00–21:00 BRT** (12 h). Outside this window, avoid agent runs — keep to chat
and wait for the next day. DeepSeek peak pricing is Mon–Fri 03:00–07:00 BRT and
Sun–Thu 22:00–01:00 BRT. Keep prompt prefixes and repository context stable so
most input tokens hit the prompt cache (cache-hit input is roughly 50× cheaper
than cache-miss input).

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
