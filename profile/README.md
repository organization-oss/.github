A public notebook of what I've learned and actually use: small tools, patterns,
apps, and shared references translated into modern tooling. **65 repositories** —
32 apps and 33 tools. This count is updated when the portfolio changes.

## apps (32)

User-facing static apps.

### dashboards (6)

| Repository | Description |
| :--- | :--- |
| [`devops`](https://github.com/organization-oss/devops) | Operations dashboard for health, workflows, PR quotas, and backups. |
| [`lists`](https://github.com/organization-oss/lists) | Personal lists and achievements across media, games, and life. |
| [`lottery`](https://github.com/organization-oss/lottery) | Historical lottery results and statistics. |
| [`news`](https://github.com/organization-oss/news) | Recent news ingestor and reader. |
| [`routine`](https://github.com/organization-oss/routine) | Routines, plans, and habit tracking. |
| [`stocks`](https://github.com/organization-oss/stocks) | B3 market movements and visualizers. |

### games (26)

Play-and-forget static browser games with no accounts, database, or progress
storage. Original grid/text/vector visuals only — no copied art, logos, sounds,
or branded names.

#### bot (6)

Ranked matches: turn-based games against an optional local bot, with rating
updates after each match.

| Repository | Description |
| :--- | :--- |
| [`checkers`](https://github.com/organization-oss/checkers) | Captures and kings. |
| [`chess`](https://github.com/organization-oss/chess) | Legal moves, checkmate, and FEN/PGN. |
| [`four-in-a-row`](https://github.com/organization-oss/four-in-a-row) | 7×6 grid with alpha-beta/search baseline. |
| [`go`](https://github.com/organization-oss/go) | Captures, ko, scoring, and SGF. |
| [`reversi`](https://github.com/organization-oss/reversi) | Flanking captures and mobility/corner heuristic. |
| [`tic-tac-toe`](https://github.com/organization-oss/tic-tac-toe) | Minimax reference for the shared bot worker contract. |

#### arcade (7)

Endless runs with no fixed finish line: keep going until there are no moves
left and chase the highest score.

| Repository | Description |
| :--- | :--- |
| [`brick-breaker`](https://github.com/organization-oss/brick-breaker) | Paddle-and-ball brick clearing with escalating waves. |
| [`falling-blocks`](https://github.com/organization-oss/falling-blocks) | Grid-based falling polyominoes with line clears. |
| [`maze-chase`](https://github.com/organization-oss/maze-chase) | Original maze pellet chase with pursuer states. |
| [`paddle-duel`](https://github.com/organization-oss/paddle-duel) | Classic rally loop against a CPU paddle. |
| [`snake`](https://github.com/organization-oss/snake) | Grid tick loop growing until collision. |
| [`space-rocks`](https://github.com/organization-oss/space-rocks) | Vector drift shooter with wrapping screen. |
| [`tile-merge`](https://github.com/organization-oss/tile-merge) | Sliding-tile merge game; the run ends when the board fills. |

#### puzzle (13)

Practice mode: puzzles at a predefined difficulty near your rating — a daily
gym session where the aim is the shortest solve time.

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

## tools (33)

Shared building blocks, references, and runtime helpers.

### scripts (3)

Small browser tools: one-click bookmarklets, persistent userscripts, and browser
extensions for background state or storage. Shared browser and chat helpers live
in [`interpreted/javascript`](https://github.com/organization-oss/javascript).

| Repository | Description |
| :--- | :--- |
| [`bookmarklets`](https://github.com/organization-oss/bookmarklets) | Single-click browser utilities, no install, CSP-limited. |
| [`extensions`](https://github.com/organization-oss/extensions) | Minimal MV3 browser extensions for background state and storage. |
| [`userscripts`](https://github.com/organization-oss/userscripts) | Tampermonkey/Violentmonkey page tweaks and chat export buttons. |

### infrastructure (4)

Shared workflow, container, shell, and infrastructure references.

| Repository | Description |
| :--- | :--- |
| [`docker`](https://github.com/organization-oss/docker) | Dockerfiles, CI images, runtime installers, and build helpers. |
| [`shell`](https://github.com/organization-oss/shell) | Cross-repository automation, git hooks, and the `sb` runner. |
| [`terraform`](https://github.com/organization-oss/terraform) | HCL modules and examples for AWS, GCP, and Cloudflare. |
| [`yaml`](https://github.com/organization-oss/yaml) | GitHub Actions workflows, callers, rulesets, and sync tooling. |

### ui (2)

Structured front-end markup and styling references.

| Repository | Description |
| :--- | :--- |
| [`css`](https://github.com/organization-oss/css) | Design tokens, reset, layout, utilities, and components. |
| [`html`](https://github.com/organization-oss/html) | Structural partials for static dashboards and documents. |

### data (2)

Tabular and relational data references.

| Repository | Description |
| :--- | :--- |
| [`csv`](https://github.com/organization-oss/csv) | CSV dialects, quoting/encoding fixtures, and validation. |
| [`sql`](https://github.com/organization-oss/sql) | SQLite/PostgreSQL DDL, migrations, and query patterns. |

### contracts (4)

Schema and interface contract registries.

| Repository | Description |
| :--- | :--- |
| [`graphql`](https://github.com/organization-oss/graphql) | GraphQL SDL contracts for pagination, datasets, and ingestion. |
| [`json`](https://github.com/organization-oss/json) | JSON Schema contracts and governance manifests. |
| [`protobuf`](https://github.com/organization-oss/protobuf) | Protobuf/gRPC contracts for envelopes, events, and services. |
| [`wit`](https://github.com/organization-oss/wit) | WebAssembly Component Model calculator interfaces. |

### documentation (1)

Documentation formats and templates.

| Repository | Description |
| :--- | :--- |
| [`markdown`](https://github.com/organization-oss/markdown) | Markdown templates, standards, and Mermaid diagrams. |

### compiled (11)

Compiled and bytecode language references.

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

### interpreted (6)

Interpreted and scripting language references.

| Repository | Description |
| :--- | :--- |
| [`javascript`](https://github.com/organization-oss/javascript) | Plain-ESM mirror of the TypeScript helpers plus browser messaging and chat-reader utilities. |
| [`lua`](https://github.com/organization-oss/lua) | Dependency-free Lua helpers for embedded scripting and automation. |
| [`prolog`](https://github.com/organization-oss/prolog) | SWI-Prolog knowledge base and tests from university classes. |
| [`python`](https://github.com/organization-oss/python) | Reusable ETL helpers and retry utilities. |
| [`ruby`](https://github.com/organization-oss/ruby) | Ruby gem library, CLI example, and Minitest tests. |
| [`typescript`](https://github.com/organization-oss/typescript) | npm utilities, DOM/text helpers, and a React example. |
