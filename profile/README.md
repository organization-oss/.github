- [templates](#templates)
- [pages](#pages)
  - [dashboards](#dashboards)
  - [games](#games)
    - [arcade](#arcade)
    - [bot](#bot)
    - [puzzle](#puzzle)
- [browser](#browser)
- [languages](#languages)
  - [compiled](#compiled)
  - [contracts](#contracts)
  - [data](#data)
  - [documentation](#documentation)
  - [infrastructure](#infrastructure)
  - [interpreted](#interpreted)
  - [ui](#ui)

## templates

Shared repository templates live in this `.github` repository under
[`templates/`](https://github.com/organization-oss/.github/tree/main/templates).
Each repository keeps a local pointer plus its own rules; `docs/issues/` holds
that repository's Markdown issue backups.

```mermaid
flowchart TD
    BASE["base"]
    PAGES["pages"]
    DASH["dashboards"]
    GAMES["games"]
    BROWSER["browser"]
    LANG["languages"]
    COMPILED["compiled"]
    CONTRACTS["contracts"]
    DATA["data"]
    DOCS["documentation"]
    INFRA["infrastructure"]
    INTERP["interpreted"]
    UI["ui"]

    BASE --> PAGES
    PAGES --> DASH
    PAGES --> GAMES
    BASE --> BROWSER
    BASE --> LANG

    LANG --> COMPILED
    LANG --> CONTRACTS
    LANG --> DATA
    LANG --> DOCS
    LANG --> INFRA
    LANG --> INTERP
    LANG --> UI

    click BASE "https://github.com/organization-oss/.github/tree/main/templates/base"
    click PAGES "https://github.com/organization-oss/.github/tree/main/templates/pages"
    click DASH "https://github.com/organization-oss/.github/tree/main/templates/pages/dashboards"
    click GAMES "https://github.com/organization-oss/.github/tree/main/templates/pages/games"
    click BROWSER "https://github.com/organization-oss/.github/tree/main/templates/browser"
    click LANG "https://github.com/organization-oss/.github/tree/main/templates/languages"
    click COMPILED "https://github.com/organization-oss/.github/tree/main/templates/languages/compiled"
    click CONTRACTS "https://github.com/organization-oss/.github/tree/main/templates/languages/contracts"
    click DATA "https://github.com/organization-oss/.github/tree/main/templates/languages/data"
    click DOCS "https://github.com/organization-oss/.github/tree/main/templates/languages/documentation"
    click INFRA "https://github.com/organization-oss/.github/tree/main/templates/languages/infrastructure"
    click INTERP "https://github.com/organization-oss/.github/tree/main/templates/languages/interpreted"
    click UI "https://github.com/organization-oss/.github/tree/main/templates/languages/ui"

    classDef base fill:#111111,stroke:#000000,color:#ffffff,stroke-width:2px
    classDef parent fill:#334155,stroke:#0f172a,color:#ffffff
    classDef dash fill:#fecaca,stroke:#7f1d1d,color:#450a0a
    classDef game fill:#bbf7d0,stroke:#14532d,color:#052e16
    classDef browser fill:#bfdbfe,stroke:#1e3a8a,color:#172554
    classDef lang fill:#854d0e,stroke:#422006,color:#ffffff
    classDef langLeaf fill:#fef08a,stroke:#854d0e,color:#422006

    class BASE base
    class PAGES parent
    class DASH dash
    class GAMES game
    class BROWSER browser
    class LANG lang
    class COMPILED,CONTRACTS,DATA,DOCS,INFRA,INTERP,UI langLeaf
```

## pages

User-facing static GitHub Pages.

### dashboards

Static dashboards for operations, personal lists, lottery history, recent news,
daily routines, and market data.

Shared data store and validation CLI:
[`dashboards-database`](https://github.com/organization-oss/dashboards-database).

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`devops`](https://github.com/organization-oss/devops) | Operations dashboard for health, workflows, PR quotas, and backups. |
| 2 | [`lists`](https://github.com/organization-oss/lists) | Personal lists and achievements across media, games, and life. |
| 3 | [`lottery`](https://github.com/organization-oss/lottery) | Historical lottery results and statistics. |
| 4 | [`news`](https://github.com/organization-oss/news) | Recent news ingestor and reader. |
| 5 | [`routine`](https://github.com/organization-oss/routine) | Routines, plans, and habit tracking. |
| 6 | [`stocks`](https://github.com/organization-oss/stocks) | B3 market movements and visualizers. |

### games

Play-and-forget static browser games across arcade, bot, and puzzle. Original
grid/text/vector visuals only — no copied art, logos, sounds, or branded names.

Shared backend for saves, ratings, and leaderboards:
[`games-api`](https://github.com/organization-oss/games-api).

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

## browser

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`bookmarklets`](https://github.com/organization-oss/bookmarklets) | Single-click browser utilities, no install, CSP-limited. |
| 2 | [`extensions`](https://github.com/organization-oss/extensions) | Minimal MV3 browser extensions for background state and storage. |
| 3 | [`userscripts`](https://github.com/organization-oss/userscripts) | Tampermonkey/Violentmonkey page tweaks and chat export buttons. |

## languages

Language packages, shared references, and runtime helpers.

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

### documentation

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`markdown`](https://github.com/organization-oss/markdown) | Markdown templates, standards, and Mermaid diagrams. |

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
