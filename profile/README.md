# organization-oss

> **Public workspace.** This organization is for public repositories, managed locally with a fine-grained PAT and automated through GitHub Apps. Keep private work in your personal account and use Codespaces — never the organization token or the organization workstation. Public work moves fluidly with AI: apps handle branch management and PR preparation, while we define what to do, which fixes are required, and when to merge. Private work is intentionally slower, like paper and pen, to keep a human thinking filter.

1. [back-end](#back-end)
2. [browser](#browser)
3. [front-end](#front-end)
   1. [games](#games)
   2. [tools](#tools)
4. [languages](#languages)
   1. [compiled](#compiled)
   2. [contracts](#contracts)
   3. [data](#data)
   4. [infrastructure](#infrastructure)
   5. [interpreted](#interpreted)
   6. [ui](#ui)
5. [templates](#templates)

## back-end

Shared state and event backend for public front-end tools and games. One API
surface (`/tools/...` and `/games/...`) with app-owned table namespaces and
payloads, plus supporting cache, user-auth, rate-limiter, and host-metrics
services.

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`api`](https://github.com/organization-oss/api) | Shared state and event backend API for public tools and games. |
| 2 | [`database`](https://github.com/organization-oss/database) | Database schema and migrations for public tools and games state and events. |
| 3 | [`cache`](https://github.com/organization-oss/cache) | Cache layer for sessions, idempotency keys, rate-limit counters, and hot state. |
| 4 | [`user-auth`](https://github.com/organization-oss/user-auth) | User and owner identity, token issuance, and verification for public tools and games. |
| 5 | [`rate-limiter`](https://github.com/organization-oss/rate-limiter) | Rate-limit policy and counters for public API requests. |
| 6 | [`host-metrics`](https://github.com/organization-oss/host-metrics) | Host resource and service health metrics collection. |

## browser

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`bookmarklets`](https://github.com/organization-oss/bookmarklets) | Single-click browser utilities, no install, CSP-limited. |
| 2 | [`extensions`](https://github.com/organization-oss/extensions) | Minimal MV3 browser extensions for background state and storage. |
| 3 | [`userscripts`](https://github.com/organization-oss/userscripts) | Tampermonkey/Violentmonkey page tweaks and chat export buttons. |

## front-end

Public websites, not installable apps: ordinary static sites served from GitHub
Pages, with no custom domain, server, or TLS certificate to manage.

Tools are lightweight pages for browsing, filtering, and visualizing curated
data — practical utilities, not deep data-science dashboards. Games are small
play-and-forget interactive pages.

### games

Small play-and-forget games, grouped by goal.

| # | Repository | Goal |
| ---: | :--- | :--- |
| 1 | [`arcade`](https://github.com/organization-oss/arcade) | Highest score within a time limit. |
| 2 | [`bot`](https://github.com/organization-oss/bot) | Turn-based ranked matches against a local bot. |
| 3 | [`puzzle`](https://github.com/organization-oss/puzzle) | Shortest time to find a valid solution. |

### tools

Each tool owns its own data and schema under its repository.

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`lists`](https://github.com/organization-oss/lists) | Public curated lists: playlists, bookmarks, consumables, and routine tasks. |
| 2 | [`lottery`](https://github.com/organization-oss/lottery) | Historical lottery results and statistics. |
| 3 | [`news`](https://github.com/organization-oss/news) | Recent news ingestor and reader. |
| 4 | [`stocks`](https://github.com/organization-oss/stocks) | B3 market movements and visualizers. |

## languages

### compiled

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`cpp`](https://github.com/organization-oss/cpp) | C++20 package with competitive-programming algorithms and references. |
| 2 | [`csharp`](https://github.com/organization-oss/csharp) | .NET reference library, ASP.NET example, and tests. |
| 3 | [`golang`](https://github.com/organization-oss/golang) | Reusable Go package with an HTTP example and tests. |
| 4 | [`java`](https://github.com/organization-oss/java) | JVM library, Spring Boot example, and Maven/Gradle builds. |
| 5 | [`kotlin`](https://github.com/organization-oss/kotlin) | Kotlin/JVM wrappers that interoperate with the Java package. |
| 6 | [`rust`](https://github.com/organization-oss/rust) | Rust `game-kit` contract crate with CLI example and tests. |
| 7 | [`swift`](https://github.com/organization-oss/swift) | Cross-platform SwiftPM library with XCTest coverage. |
| 8 | [`wat`](https://github.com/organization-oss/wat) | Hand-written WebAssembly Text calculator and runtime harness. |

### contracts

| # | Repository | Description |
| ---: | :--- | :--- |
| 9 | [`graphql`](https://github.com/organization-oss/graphql) | GraphQL SDL contracts for pagination, datasets, and ingestion. |
| 10 | [`json`](https://github.com/organization-oss/json) | JSON Schema contracts and governance manifests. |
| 11 | [`protobuf`](https://github.com/organization-oss/protobuf) | Protobuf/gRPC contracts for envelopes, events, and services. |
| 12 | [`wit`](https://github.com/organization-oss/wit) | WebAssembly Component Model calculator interfaces. |

### data

| # | Repository | Description |
| ---: | :--- | :--- |
| 13 | [`csv`](https://github.com/organization-oss/csv) | CSV dialects, quoting/encoding fixtures, and validation. |
| 14 | [`sql`](https://github.com/organization-oss/sql) | SQLite/PostgreSQL DDL, migrations, and query patterns. |


### infrastructure

| # | Repository | Description |
| ---: | :--- | :--- |
| 15 | [`docker`](https://github.com/organization-oss/docker) | Dockerfiles, CI images, runtime installers, and build helpers. |
| 16 | [`shell`](https://github.com/organization-oss/shell) | Cross-repository automation, git hooks, and the `sb` runner. |
| 17 | [`terraform`](https://github.com/organization-oss/terraform) | HCL modules and examples for AWS, GCP, and Cloudflare. |
| 18 | [`yaml`](https://github.com/organization-oss/yaml) | GitHub Actions workflows, callers, rulesets, and sync tooling. |

### interpreted

| # | Repository | Description |
| ---: | :--- | :--- |
| 19 | [`javascript`](https://github.com/organization-oss/javascript) | Plain-ESM mirror of the TypeScript helpers plus browser messaging and chat-reader utilities. |
| 20 | [`lua`](https://github.com/organization-oss/lua) | Dependency-free Lua helpers for embedded scripting and automation. |
| 21 | [`python`](https://github.com/organization-oss/python) | Reusable ETL helpers and retry utilities. |
| 22 | [`ruby`](https://github.com/organization-oss/ruby) | Ruby gem library, CLI example, and Minitest tests. |
| 23 | [`typescript`](https://github.com/organization-oss/typescript) | npm utilities, DOM/text helpers, and a React example. |

### ui

| # | Repository | Description |
| ---: | :--- | :--- |
| 24 | [`css`](https://github.com/organization-oss/css) | Design tokens, reset, layout, utilities, and components. |
| 25 | [`html`](https://github.com/organization-oss/html) | Structural partials for static dashboards and documents. |

## templates

Shared repository contracts and workflow templates.

```mermaid
flowchart TD
    BASE["base"]
    FRONT["front-end"]
    BACK["back-end"]
    BROWSER["browser"]
    LANG["languages"]

    BASE --> FRONT
    BASE --> BACK
    BASE --> BROWSER
    BASE --> LANG

    click BASE "https://github.com/organization-oss/.github/tree/main/templates/base"
    click FRONT "https://github.com/organization-oss/.github/tree/main/templates/front-end"
    click BACK "https://github.com/organization-oss/.github/tree/main/templates/back-end"
    click BROWSER "https://github.com/organization-oss/.github/tree/main/templates/browser"
    click LANG "https://github.com/organization-oss/.github/tree/main/templates/languages"

    classDef base fill:#111111,stroke:#000000,color:#ffffff,stroke-width:2px
    classDef front fill:#dc2626,stroke:#7f1d1d,color:#ffffff
    classDef back fill:#16a34a,stroke:#14532d,color:#ffffff
    classDef browser fill:#2563eb,stroke:#1e3a8a,color:#ffffff
    classDef languages fill:#ca8a04,stroke:#713f12,color:#ffffff

    class BASE base
    class FRONT front
    class BACK back
    class BROWSER browser
    class LANG languages
```
