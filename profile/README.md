# organization-oss

Public repositories by a solo developer: practical language packages, contracts,
front-end tools and games, browser utilities, and shared backend services. Built
as reusable building blocks and shared as-is.

The organization favors simplicity: one repository contract, one branch ruleset,
and one all-in-one package that is easy to set up and hard to misconfigure.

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
| 1 | [`bookmarklets`](https://github.com/organization-oss/bookmarklets) | Single-click browser bookmarklets and shortcuts built around organization-oss JavaScript helpers. |
| 2 | [`extensions`](https://github.com/organization-oss/extensions) | Minimal MV3 browser extension scaffold for background state, storage, and cross-tab helpers. |
| 3 | [`userscripts`](https://github.com/organization-oss/userscripts) | Tampermonkey/Violentmonkey userscripts for persistent page tweaks and chat export buttons. |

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
| 1 | [`arcade`](https://github.com/organization-oss/arcade) | Quick-score arcade games: highest score within a time limit. |
| 2 | [`bot`](https://github.com/organization-oss/bot) | Turn-based ranked matches against a local bot. |
| 3 | [`puzzle`](https://github.com/organization-oss/puzzle) | Practice and logic puzzles: shortest time to find a valid solution. |

### tools

Each tool owns its own data and schema under its repository.

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`lists`](https://github.com/organization-oss/lists) | Public curated lists: playlists, bookmarks, consumables, and routine tasks. |
| 2 | [`lottery`](https://github.com/organization-oss/lottery) | Async lottery ingestor and statistical visualizer. |
| 3 | [`news`](https://github.com/organization-oss/news) | Async news ingestor and reader. |
| 4 | [`stocks`](https://github.com/organization-oss/stocks) | Async B3 market ingestor and visualizer. |

## languages

### compiled

| # | Repository | Description |
| ---: | :--- | :--- |
| 1 | [`cpp`](https://github.com/organization-oss/cpp) | Reference C++20 package for algorithms, headers, CMake, and low-latency utilities. |
| 2 | [`csharp`](https://github.com/organization-oss/csharp) | Reference C#/.NET package with a library, ASP.NET example, tests, and NuGet notes. |
| 3 | [`golang`](https://github.com/organization-oss/golang) | Reference Go package with concurrent patterns, tests, and an HTTP example. |
| 4 | [`java`](https://github.com/organization-oss/java) | Reference Java/JVM package with Maven XML and Gradle build options. |
| 5 | [`kotlin`](https://github.com/organization-oss/kotlin) | Reference Kotlin/JVM package that reuses Java code and adds JVM interop. |
| 6 | [`rust`](https://github.com/organization-oss/rust) | Rust game-kit contract crate with tests. |
| 7 | [`swift`](https://github.com/organization-oss/swift) | Reference Swift package with library and Apple runtime examples. |
| 8 | [`wat`](https://github.com/organization-oss/wat) | Reference WebAssembly Text package with source and a runtime harness. |

### contracts

| # | Repository | Description |
| ---: | :--- | :--- |
| 9 | [`graphql`](https://github.com/organization-oss/graphql) | Contract registry for GraphQL SDL queries, mutations, and shared types. |
| 10 | [`json`](https://github.com/organization-oss/json) | Contract registry for JSON Schema, OpenAPI 3.1, and account governance. |
| 11 | [`protobuf`](https://github.com/organization-oss/protobuf) | Contract registry for Protobuf envelopes, events, and gRPC services. |
| 12 | [`wit`](https://github.com/organization-oss/wit) | Contract registry for WebAssembly Component Model interfaces and worlds. |

### data

| # | Repository | Description |
| ---: | :--- | :--- |
| 13 | [`csv`](https://github.com/organization-oss/csv) | Reference CSV package with RFC 4180 parsing, dialects, encoding, and fixtures. |
| 14 | [`sql`](https://github.com/organization-oss/sql) | Contract registry for relational DDL, migrations, and query patterns. |


### infrastructure

| # | Repository | Description |
| ---: | :--- | :--- |
| 15 | [`docker`](https://github.com/organization-oss/docker) | Reference Docker package with multi-stage build and runtime patterns. |
| 16 | [`shell`](https://github.com/organization-oss/shell) | Reference shell package with portable automation, hooks, and agent tooling. |
| 17 | [`terraform`](https://github.com/organization-oss/terraform) | Reference Terraform package with modules, HCL, and Kubernetes examples. |
| 18 | [`yaml`](https://github.com/organization-oss/yaml) | Reference YAML package with reusable Actions workflows, callers, and sync tooling. |

### interpreted

| # | Repository | Description |
| ---: | :--- | :--- |
| 19 | [`javascript`](https://github.com/organization-oss/javascript) | Plain ESM mirror of the TypeScript helpers plus browser messaging and chat reader utilities. |
| 20 | [`lua`](https://github.com/organization-oss/lua) | Reference Lua package with dependency-free helpers for embedded automation. |
| 21 | [`python`](https://github.com/organization-oss/python) | Reference Python package with ETL pipelines, utilities, and tests. |
| 22 | [`ruby`](https://github.com/organization-oss/ruby) | Ruby gem library with Minitest tests. |
| 23 | [`typescript`](https://github.com/organization-oss/typescript) | Reference TypeScript package with npm utilities and DOM helpers. |

### ui

| # | Repository | Description |
| ---: | :--- | :--- |
| 24 | [`css`](https://github.com/organization-oss/css) | Reference CSS package with tokens, reset, layout, utilities, and components. |
| 25 | [`html`](https://github.com/organization-oss/html) | Reference HTML package with structural partials for dashboards and documents. |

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
