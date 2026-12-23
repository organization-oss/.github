# organization-oss

Public workspace for Gustavo Gardusi's open-source projects.

## dashboards

Async data ingestors and static dashboards for many topics: running applications, lottery history, recent news, market movements, and personal routines. Data lives in the repository under `data/` and renders as static GitHub Pages; there is no runtime backend.

- [`devops`](https://github.com/organization-oss/devops) — Async operations ingestor and dashboard for health, workflows, PR quotas, and backups.
- [`lottery`](https://github.com/organization-oss/lottery) — Async lottery ingestor and statistical visualizer.
- [`news`](https://github.com/organization-oss/news) — Async news ingestor and reader.
- [`routine`](https://github.com/organization-oss/routine) — Diet, routine, and habit graph dashboard.
- [`stocks`](https://github.com/organization-oss/stocks) — Async B3 market ingestor and visualizer.

## games

Play-and-forget static games: no accounts, no database, no progress storage. Game state lives only in the current browser session on GitHub Pages.

- [`2048`](https://github.com/organization-oss/2048) — Play-and-forget 2048 sliding-tile game: full static UI, no accounts, no progress storage.
- [`checkers`](https://github.com/organization-oss/checkers) — Play-and-forget checkers game: full static UI, no accounts, no progress storage.
- [`chess`](https://github.com/organization-oss/chess) — Play-and-forget chess game: full static UI, no accounts, no progress storage.
- [`crosswords`](https://github.com/organization-oss/crosswords) — Play-and-forget crossword app: full static UI, no accounts, no progress storage.
- [`go`](https://github.com/organization-oss/go) — Play-and-forget Go board game: full static UI, no accounts, no progress storage.
- [`logic-grid`](https://github.com/organization-oss/logic-grid) — Play-and-forget logic-grid app: full static UI, no accounts, no progress storage.
- [`minesweeper`](https://github.com/organization-oss/minesweeper) — Play-and-forget Minesweeper game: full static UI, no accounts, no progress storage.
- [`sudoku`](https://github.com/organization-oss/sudoku) — Play-and-forget Sudoku app: generator, solver, no accounts, no progress storage.

## languages

Reference packages and SDK notes for languages, formats, and infrastructure tools. Mostly references with little or no direct runtime usage: conventions, small examples, and reusable patterns to copy from.

- [`assembly`](https://github.com/organization-oss/assembly) — Reference x86-64 GNU assembly package with a small build-and-run harness.
- [`c`](https://github.com/organization-oss/c) — Reference C17 package with a Makefile, strict warnings, and tests.
- [`cpp`](https://github.com/organization-oss/cpp) — Reference C++20 package for algorithms, headers, CMake, and low-latency utilities.
- [`csharp`](https://github.com/organization-oss/csharp) — Reference C#/.NET package with a library, ASP.NET example, tests, and NuGet notes.
- [`css`](https://github.com/organization-oss/css) — Reference CSS package with tokens, reset, layout, utilities, and components.
- [`csv`](https://github.com/organization-oss/csv) — Reference CSV package with RFC 4180 parsing, dialects, encoding, and fixtures.
- [`docker`](https://github.com/organization-oss/docker) — Reference Docker package with multi-stage build and runtime patterns.
- [`golang`](https://github.com/organization-oss/golang) — Reference Go package with concurrent patterns, tests, and an HTTP example.
- [`graphql`](https://github.com/organization-oss/graphql) — Contract registry for GraphQL SDL queries, mutations, and shared types.
- [`haskell`](https://github.com/organization-oss/haskell) — Reference GHC package with a small library, executable, and assertion tests.
- [`html`](https://github.com/organization-oss/html) — Reference HTML package with structural partials for dashboards and documents.
- [`java`](https://github.com/organization-oss/java) — Reference Java/JVM package with Maven XML and Gradle build options.
- [`json`](https://github.com/organization-oss/json) — Contract registry for JSON Schema, OpenAPI 3.1, and account governance.
- [`kotlin`](https://github.com/organization-oss/kotlin) — Reference Kotlin/JVM package that reuses Java code and adds JVM interop.
- [`lua`](https://github.com/organization-oss/lua) — Reference Lua package with dependency-free helpers for embedded automation.
- [`markdown`](https://github.com/organization-oss/markdown) — Reference Markdown package with templates, standards, and community files.
- [`prolog`](https://github.com/organization-oss/prolog) — Reference SWI-Prolog package with facts, rules, and PLUnit tests.
- [`protobuf`](https://github.com/organization-oss/protobuf) — Contract registry for Protobuf envelopes, events, and gRPC services.
- [`python`](https://github.com/organization-oss/python) — Reference Python package with ETL pipelines, utilities, and tests.
- [`ruby`](https://github.com/organization-oss/ruby) — Reference Ruby package with a gem, CLI example, and Minitest.
- [`rust`](https://github.com/organization-oss/rust) — Reference Rust package with a crate, CLI example, and tests.
- [`shell`](https://github.com/organization-oss/shell) — Reference shell package with portable automation, hooks, and agent tooling.
- [`sql`](https://github.com/organization-oss/sql) — Contract registry for relational DDL, migrations, and query patterns.
- [`swift`](https://github.com/organization-oss/swift) — Reference Swift package with library and Apple runtime examples.
- [`terraform`](https://github.com/organization-oss/terraform) — Reference Terraform package with modules, HCL, and Kubernetes examples.
- [`typescript`](https://github.com/organization-oss/typescript) — Reference TypeScript package with npm utilities and DOM helpers.
- [`wat`](https://github.com/organization-oss/wat) — Reference WebAssembly Text package with source and a runtime harness.
- [`wit`](https://github.com/organization-oss/wit) — Contract registry for WebAssembly Component Model interfaces and worlds.
- [`yaml`](https://github.com/organization-oss/yaml) — Reference YAML package with reusable Actions workflows, callers, and sync tooling.

## How to use it

Local workspace mirrors public repositories under `~/github/<domain>/<repo>`.

Access uses `gh auth login` over HTTPS through the `gh` git credential helper. No SSH keys are required for local work, and no token files live in the repositories.

New games start from [`game-template`](https://github.com/organization-oss/game-template); copy it or use it as a GitHub template repository.

Clone a public repository with HTTPS, for example:

```bash
git clone https://github.com/organization-oss/routine.git ~/github/dashboards/routine
```

Contributions land through pull requests opened by the `agent-scheduled` or `agent-reactive` GitHub App. The main account (`@gardusi-gustavo`) gives the single required approval; the apps never approve or merge. Repositories use squash merges and linear history.

The `private` repository stays on `@gardusi-gustavo`, is never cloned locally unless explicitly needed, and is outside the organization's app and secret boundaries.

## Budgets

Budgets are bands, not targets:

| Resource per day | Floor | Roof | Target |
| :--- | ---: | ---: | ---: |
| AI spend | $0.50 | $1.50 | $1.00 |
| Review | 60 min | 180 min | 120 min |
| Chat and thinking | 30 min | 90 min | 45 min |
| Inbox triage | 15 min | 45 min | 30 min |
| Merged PRs | 5 | 15 | 10 |
| New issues | 5 | 15 | 10 |
