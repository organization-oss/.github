# organization-oss

> **Public workspace.** This organization is for public repositories, managed locally with a fine-grained PAT and automated through GitHub Apps. Keep private work in your personal account and use Codespaces — never the organization token or the organization workstation. Public work moves fluidly with AI: apps handle branch management and PR preparation, while we define what to do, which fixes are required, and when to merge. Private work is intentionally slower, like paper and pen, to keep a human thinking filter.

- [templates](#templates)
- [browser](#browser)
- [front-end](#front-end)
  - [tools](#tools)
  - [games](#games)
    - [arcade](#arcade)
    - [bot](#bot)
    - [puzzle](#puzzle)
- [back-end](#back-end)
- [languages](#languages)
  - [compiled](#compiled)
  - [contracts](#contracts)
  - [data](#data)
  - [infrastructure](#infrastructure)
  - [interpreted](#interpreted)
  - [ui](#ui)

## templates

```mermaid
flowchart TD
    BASE["base"]
    PAGES["pages"]
    BROWSER["browser"]
    LANG["languages"]

    BASE --> PAGES
    BASE --> BROWSER
    BASE --> LANG

    click BASE "https://github.com/organization-oss/.github/tree/main/templates/base"
    click PAGES "https://github.com/organization-oss/.github/tree/main/templates/pages"
    click BROWSER "https://github.com/organization-oss/.github/tree/main/templates/browser"
    click LANG "https://github.com/organization-oss/.github/tree/main/templates/languages"

    classDef base fill:#111111,stroke:#000000,color:#ffffff,stroke-width:2px
    classDef pages fill:#dc2626,stroke:#7f1d1d,color:#ffffff
    classDef browser fill:#16a34a,stroke:#14532d,color:#ffffff
    classDef languages fill:#2563eb,stroke:#1e3a8a,color:#ffffff

    class BASE base
    class PAGES pages
    class BROWSER browser
    class LANG languages
```

## browser

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`bookmarklets`](https://github.com/organization-oss/bookmarklets) | Single-click browser utilities, no install, CSP-limited. |
| 2 | [`extensions`](https://github.com/organization-oss/extensions) | Minimal MV3 browser extensions for background state and storage. |
| 3 | [`userscripts`](https://github.com/organization-oss/userscripts) | Tampermonkey/Violentmonkey page tweaks and chat export buttons. |


## front-end

### tools

Each tool owns its own data and schema under its repository.

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`lists`](https://github.com/organization-oss/lists) | Public curated lists: playlists, bookmarks, consumables, and routine tasks. |
| 2 | [`lottery`](https://github.com/organization-oss/lottery) | Historical lottery results and statistics. |
| 3 | [`news`](https://github.com/organization-oss/news) | Recent news ingestor and reader. |
| 4 | [`stocks`](https://github.com/organization-oss/stocks) | B3 market movements and visualizers. |

### games

Games use the shared [`api`](https://github.com/organization-oss/api) backend for state and events.

#### arcade

Timed score chases: keep going while moves remain and beat your highest score
before the clock runs out.

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`brick-breaker`](https://github.com/organization-oss/brick-breaker) | Paddle-and-ball brick clearing with escalating waves. |
| 2 | [`falling-blocks`](https://github.com/organization-oss/falling-blocks) | Grid-based falling polyominoes with line clears. |
| 3 | [`maze-chase`](https://github.com/organization-oss/maze-chase) | Original maze pellet chase with pursuer states. |
| 4 | [`paddle-duel`](https://github.com/organization-oss/paddle-duel) | Classic rally loop against a CPU paddle. |
| 5 | [`snake`](https://github.com/organization-oss/snake) | Grid tick loop growing until collision. |
| 6 | [`space-rocks`](https://github.com/organization-oss/space-rocks) | Vector drift shooter with wrapping screen. |
| 7 | [`tile-merge`](https://github.com/organization-oss/tile-merge) | Sliding-tile merge game; the run ends when the board fills. |

#### bot

Turn-based matches against an optional local bot that update your rating after
each game.

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`checkers`](https://github.com/organization-oss/checkers) | Captures and kings. |
| 2 | [`chess`](https://github.com/organization-oss/chess) | Legal moves, checkmate, and FEN/PGN. |
| 3 | [`four-in-a-row`](https://github.com/organization-oss/four-in-a-row) | 7×6 grid with alpha-beta/search baseline. |
| 4 | [`go`](https://github.com/organization-oss/go) | Captures, ko, scoring, and SGF. |
| 5 | [`reversi`](https://github.com/organization-oss/reversi) | Flanking captures and mobility/corner heuristic. |
| 6 | [`tic-tac-toe`](https://github.com/organization-oss/tic-tac-toe) | Minimax reference for the shared bot worker contract. |

#### puzzle

Practice puzzles at a difficulty near your rating like a daily gym session — solve
them in the shortest time.

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`box-pusher`](https://github.com/organization-oss/box-pusher) | Box-pushing grid puzzles with original levels. |
| 2 | [`crosswords`](https://github.com/organization-oss/crosswords) | Crossword generator, solver, and UI. |
| 3 | [`cryptogram`](https://github.com/organization-oss/cryptogram) | Substitution-cipher puzzle with frequency hints. |
| 4 | [`guess-person`](https://github.com/organization-oss/guess-person) | Text-clue deduction of a hidden person; public-domain data, no photos. |
| 5 | [`guess-sequence`](https://github.com/organization-oss/guess-sequence) | Code-sequence guessing with feedback. |
| 6 | [`hangman`](https://github.com/organization-oss/hangman) | Bundled word-list hangman. |
| 7 | [`logic-grid`](https://github.com/organization-oss/logic-grid) | Logic-grid puzzles with solver. |
| 8 | [`memory-match`](https://github.com/organization-oss/memory-match) | Card-pair memory matching against the clock. |
| 9 | [`minesweeper`](https://github.com/organization-oss/minesweeper) | First-click-safe Minesweeper with flags and difficulty. |
| 10 | [`nonograms`](https://github.com/organization-oss/nonograms) | Black/white 0/1 matrix nonograms with line clues. |
| 11 | [`sudoku`](https://github.com/organization-oss/sudoku) | Sudoku generator, solver, and UI. |
| 12 | [`toggle-grid`](https://github.com/organization-oss/toggle-grid) | 0/1 toggle-grid puzzle with solver. |
| 13 | [`word-search`](https://github.com/organization-oss/word-search) | Static word-list grid generator and search UI. |


## back-end

Shared state and event backend for public tools and games. One service,
app-owned table namespaces and payloads.

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`api`](https://github.com/organization-oss/api) | Shared state and event backend API for public tools and games. |
| 2 | [`database`](https://github.com/organization-oss/database) | Database schema and migrations for public tools and games state and events. |
| 3 | [`cache`](https://github.com/organization-oss/cache) | Cache layer for sessions, idempotency keys, rate-limit counters, and hot state. |
| 4 | [`user-auth`](https://github.com/organization-oss/user-auth) | User and owner identity, token issuance, and verification for public tools and games. |
| 5 | [`rate-limiter`](https://github.com/organization-oss/rate-limiter) | Rate-limit policy and counters for public API requests. |
| 6 | [`host-metrics`](https://github.com/organization-oss/host-metrics) | Host resource and service health metrics collection. |

## languages

### compiled

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`assembly`](https://github.com/organization-oss/assembly) | x86-64 GNU assembly reference and build harness from university coursework. |
| 2 | [`c`](https://github.com/organization-oss/c) | C17 reference library and tests, the start of my C history. |
| 3 | [`cpp`](https://github.com/organization-oss/cpp) | C++20 package with competitive-programming algorithms and references. |
| 4 | [`csharp`](https://github.com/organization-oss/csharp) | .NET reference library, ASP.NET example, and tests. |
| 5 | [`golang`](https://github.com/organization-oss/golang) | Reusable Go package with an HTTP example and tests. |
| 6 | [`haskell`](https://github.com/organization-oss/haskell) | GHC reference library and tests from university coursework. |
| 7 | [`java`](https://github.com/organization-oss/java) | JVM library, Spring Boot example, and Maven/Gradle builds. |
| 8 | [`kotlin`](https://github.com/organization-oss/kotlin) | Kotlin/JVM wrappers that interoperate with the Java package. |
| 9 | [`rust`](https://github.com/organization-oss/rust) | Rust `game-kit` contract crate with CLI example and tests. |
| 10 | [`swift`](https://github.com/organization-oss/swift) | Cross-platform SwiftPM library with XCTest coverage. |
| 11 | [`wat`](https://github.com/organization-oss/wat) | Hand-written WebAssembly Text calculator and runtime harness. |

### contracts

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`graphql`](https://github.com/organization-oss/graphql) | GraphQL SDL contracts for pagination, datasets, and ingestion. |
| 2 | [`json`](https://github.com/organization-oss/json) | JSON Schema contracts and governance manifests. |
| 3 | [`protobuf`](https://github.com/organization-oss/protobuf) | Protobuf/gRPC contracts for envelopes, events, and services. |
| 4 | [`wit`](https://github.com/organization-oss/wit) | WebAssembly Component Model calculator interfaces. |

### data

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`csv`](https://github.com/organization-oss/csv) | CSV dialects, quoting/encoding fixtures, and validation. |
| 2 | [`sql`](https://github.com/organization-oss/sql) | SQLite/PostgreSQL DDL, migrations, and query patterns. |


### infrastructure

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`docker`](https://github.com/organization-oss/docker) | Dockerfiles, CI images, runtime installers, and build helpers. |
| 2 | [`shell`](https://github.com/organization-oss/shell) | Cross-repository automation, git hooks, and the `sb` runner. |
| 3 | [`terraform`](https://github.com/organization-oss/terraform) | HCL modules and examples for AWS, GCP, and Cloudflare. |
| 4 | [`yaml`](https://github.com/organization-oss/yaml) | GitHub Actions workflows, callers, rulesets, and sync tooling. |

### interpreted

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`javascript`](https://github.com/organization-oss/javascript) | Plain-ESM mirror of the TypeScript helpers plus browser messaging and chat-reader utilities. |
| 2 | [`lua`](https://github.com/organization-oss/lua) | Dependency-free Lua helpers for embedded scripting and automation. |
| 3 | [`prolog`](https://github.com/organization-oss/prolog) | SWI-Prolog knowledge base and tests from university classes. |
| 4 | [`python`](https://github.com/organization-oss/python) | Reusable ETL helpers and retry utilities. |
| 5 | [`ruby`](https://github.com/organization-oss/ruby) | Ruby gem library, CLI example, and Minitest tests. |
| 6 | [`typescript`](https://github.com/organization-oss/typescript) | npm utilities, DOM/text helpers, and a React example. |

### ui

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`css`](https://github.com/organization-oss/css) | Design tokens, reset, layout, utilities, and components. |
| 2 | [`html`](https://github.com/organization-oss/html) | Structural partials for static dashboards and documents. |
