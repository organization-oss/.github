# Back-end contract

Read the shared base contract first:
https://github.com/organization-oss/.github/blob/main/templates/base/AGENTS.md

Back-end rules:

- Shared state and event backend for public front-end tools and games.
- One API surface (`/tools/...`, `/games/...`) with app-owned table namespaces and payloads; the backend core stays app-agnostic.
- Service repositories: api, database, cache, user-auth, rate-limiter, host-metrics.
- Keep public data only; never add secrets, tokens, or personal data.
- No PATs in repository files or Actions secrets; automation uses GitHub App installation tokens.
