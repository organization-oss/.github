A public notebook of what I've learned and actually use: small tools, patterns,
pages, and shared references translated into modern tooling. **66 repositories** —
32 pages, 33 tools, and 1 shared games API. This count is updated when the
portfolio changes.

1. [pages](#pages)
   1. [dashboards](#dashboards)
   2. [games](#games)
      1. [games-api](#games-api)
      2. [arcade](#arcade)
      3. [bot](#bot)
      4. [puzzle](#puzzle)
2. [tools](#tools)
   1. [compiled](#compiled)
   2. [contracts](#contracts)
   3. [data](#data)
   4. [documentation](#documentation)
   5. [infrastructure](#infrastructure)
   6. [interpreted](#interpreted)
   7. [scripts](#scripts)
   8. [ui](#ui)

## pages

**32 pages** — user-facing static GitHub Pages: 6 dashboards and 26 games.

### dashboards

**6 dashboards** — static dashboards for operations, personal lists, lottery
history, recent news, daily routines, and market data.

| Repository | Description |
| :--- | :--- |
| [`devops`](https://github.com/organization-oss/devops) | Operations dashboard for health, workflows, PR quotas, and backups. |
| [`lists`](https://github.com/organization-oss/lists) | Personal lists and achievements across media, games, and life. |
| [`lottery`](https://github.com/organization-oss/lottery) | Historical lottery results and statistics. |
| [`news`](https://github.com/organization-oss/news) | Recent news ingestor and reader. |
| [`routine`](https://github.com/organization-oss/routine) | Routines, plans, and habit tracking. |
| [`stocks`](https://github.com/organization-oss/stocks) | B3 market movements and visualizers. |

### games

**26 games** — play-and-forget static browser games across arcade (7), bot (6),
and puzzle (13). Original grid/text/vector visuals only — no copied art, logos,
sounds, or branded names.

#### games-api

| Repository | Description |
| :--- | :--- |
| [`games-api`](https://github.com/organization-oss/games-api) | Shared saves, ratings, and leaderboard API for the games. |

#### arcade

**7 timed score runs** — keep going while moves remain and beat the clock.

**Goal:** highest score within the time limit.

| Repository | Description |
| :--- | :--- |
| [`brick-breaker`](https://github.com/organization-oss/brick-breaker) | Paddle-and-ball brick clearing with escalating waves. |
| [`falling-blocks`](https://github.com/organization-oss/falling-blocks) | Grid-based falling polyominoes with line clears. |
| [`maze-chase`](https://github.com/organization-oss/maze-chase) | Original maze pellet chase with pursuer states. |
| [`paddle-duel`](https://github.com/organization-oss/paddle-duel) | Classic rally loop against a CPU paddle. |
| [`snake`](https://github.com/organization-oss/snake) | Grid tick loop growing until collision. |
| [`space-rocks`](https://github.com/organization-oss/space-rocks) | Vector drift shooter with wrapping screen. |
| [`tile-merge`](https://github.com/organization-oss/tile-merge) | Sliding-tile merge game; the run ends when the board fills. |

#### bot

**6 turn-based games** — play against an optional local bot.

**Goal:** rating updates after each match.

| Repository | Description |
| :--- | :--- |
| [`checkers`](https://github.com/organization-oss/checkers) | Captures and kings. |
| [`chess`](https://github.com/organization-oss/chess) | Legal moves, checkmate, and FEN/PGN. |
| [`four-in-a-row`](https://github.com/organization-oss/four-in-a-row) | 7×6 grid with alpha-beta/search baseline. |
| [`go`](https://github.com/organization-oss/go) | Captures, ko, scoring, and SGF. |
| [`reversi`](https://github.com/organization-oss/reversi) | Flanking captures and mobility/corner heuristic. |
| [`tic-tac-toe`](https://github.com/organization-oss/tic-tac-toe) | Minimax reference for the shared bot worker contract. |

#### puzzle

**13 puzzles** — practice at a predefined difficulty near your rating, like a
daily gym session.

**Goal:** shortest time to solve.

| Repository | Description |
| :--- | :--- |
| [`box-pusher`](https://github.com/organization-oss/box-pusher) | Box-pushing grid puzzles with original levels. |
| [`crosswords`](https://github.com/organization-oss/crosswords) | Crossword generator, solver, and UI. |
| [`cryptogram`](https://github.com/organization-oss/cryptogram) | Substitution-cipher puzzle with frequency hints. |
| [`guess-person`](https://github.com/organization-oss/guess-person) | Text-clue deduction of a hidden person; public-domain data, no photos. |
| [`guess-sequence`](https://github.com/organization-oss/guess-sequence) | Code-sequence guessing with feedback. |
| [`hangman`](https://github.com/organization-oss/hangman) | Bundled word-list hangman. |
| [`logic-grid`](https://github.com/organization-oss/logic-grid) | Logic-grid puzzles with solver. |
| [`memory-match`](https://github.com/organization-oss/memory-match) | Card-pair memory matching against the clock. |
| [`minesweeper`](https://github.com/organization-oss/minesweeper) | First-click-safe Minesweeper with flags and difficulty. |
| [`nonograms`](https://github.com/organization-oss/nonograms) | Black/white 0/1 matrix nonograms with line clues. |
| [`sudoku`](https://github.com/organization-oss/sudoku) | Sudoku generator, solver, and UI. |
| [`toggle-grid`](https://github.com/organization-oss/toggle-grid) | 0/1 toggle-grid puzzle with solver. |
| [`word-search`](https://github.com/organization-oss/word-search) | Static word-list grid generator and search UI. |

## tools

**33 shared tools** — compiled (11), contracts (4), data (2), documentation (1),
infrastructure (4), interpreted (6), scripts (3), ui (2).

### compiled

| Repository | Description |
| :--- | :--- |
| [`assembly`](https://github.com/organization-oss/assembly) | x86-64 GNU assembly reference and build harness from university coursework. |
| [`c`](https://github.com/organization-oss/c) | C17 reference library and tests, the start of my C history. |
| [`cpp`](https://github.com/organization-oss/cpp) | C++20 package with competitive-programming algorithms and references. |
| [`csharp`](https://github.com/organization-oss/csharp) | .NET reference library, ASP.NET example, and tests. |
| [`golang`](https://github.com/organization-oss/golang) | Reusable Go package with an HTTP example and tests. |
| [`haskell`](https://github.com/organization-oss/haskell) | GHC reference library and tests from university coursework. |
| [`java`](https://github.com/organization-oss/java) | JVM library, Spring Boot example, and Maven/Gradle builds. |
| [`kotlin`](https://github.com/organization-oss/kotlin) | Kotlin/JVM wrappers that interoperate with the Java package. |
| [`rust`](https://github.com/organization-oss/rust) | Rust `game-kit` contract crate with CLI example and tests. |
| [`swift`](https://github.com/organization-oss/swift) | Cross-platform SwiftPM library with XCTest coverage. |
| [`wat`](https://github.com/organization-oss/wat) | Hand-written WebAssembly Text calculator and runtime harness. |

### contracts

| Repository | Description |
| :--- | :--- |
| [`graphql`](https://github.com/organization-oss/graphql) | GraphQL SDL contracts for pagination, datasets, and ingestion. |
| [`json`](https://github.com/organization-oss/json) | JSON Schema contracts and governance manifests. |
| [`protobuf`](https://github.com/organization-oss/protobuf) | Protobuf/gRPC contracts for envelopes, events, and services. |
| [`wit`](https://github.com/organization-oss/wit) | WebAssembly Component Model calculator interfaces. |

### data

| Repository | Description |
| :--- | :--- |
| [`csv`](https://github.com/organization-oss/csv) | CSV dialects, quoting/encoding fixtures, and validation. |
| [`sql`](https://github.com/organization-oss/sql) | SQLite/PostgreSQL DDL, migrations, and query patterns. |

### documentation

| Repository | Description |
| :--- | :--- |
| [`markdown`](https://github.com/organization-oss/markdown) | Markdown templates, standards, and Mermaid diagrams. |

### infrastructure

| Repository | Description |
| :--- | :--- |
| [`docker`](https://github.com/organization-oss/docker) | Dockerfiles, CI images, runtime installers, and build helpers. |
| [`shell`](https://github.com/organization-oss/shell) | Cross-repository automation, git hooks, and the `sb` runner. |
| [`terraform`](https://github.com/organization-oss/terraform) | HCL modules and examples for AWS, GCP, and Cloudflare. |
| [`yaml`](https://github.com/organization-oss/yaml) | GitHub Actions workflows, callers, rulesets, and sync tooling. |

### interpreted

| Repository | Description |
| :--- | :--- |
| [`javascript`](https://github.com/organization-oss/javascript) | Plain-ESM mirror of the TypeScript helpers plus browser messaging and chat-reader utilities. |
| [`lua`](https://github.com/organization-oss/lua) | Dependency-free Lua helpers for embedded scripting and automation. |
| [`prolog`](https://github.com/organization-oss/prolog) | SWI-Prolog knowledge base and tests from university classes. |
| [`python`](https://github.com/organization-oss/python) | Reusable ETL helpers and retry utilities. |
| [`ruby`](https://github.com/organization-oss/ruby) | Ruby gem library, CLI example, and Minitest tests. |
| [`typescript`](https://github.com/organization-oss/typescript) | npm utilities, DOM/text helpers, and a React example. |

### scripts

| Repository | Description |
| :--- | :--- |
| [`bookmarklets`](https://github.com/organization-oss/bookmarklets) | Single-click browser utilities, no install, CSP-limited. |
| [`extensions`](https://github.com/organization-oss/extensions) | Minimal MV3 browser extensions for background state and storage. |
| [`userscripts`](https://github.com/organization-oss/userscripts) | Tampermonkey/Violentmonkey page tweaks and chat export buttons. |

### ui

| Repository | Description |
| :--- | :--- |
| [`css`](https://github.com/organization-oss/css) | Design tokens, reset, layout, utilities, and components. |
| [`html`](https://github.com/organization-oss/html) | Structural partials for static dashboards and documents. |
