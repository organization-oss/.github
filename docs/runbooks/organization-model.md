# Organization model

`organization-oss` is deliberately simple. Instead of managing granular policy
inside each repository profile, it provides one all-in-one package: a consistent
repository contract, one standard branch ruleset, org-wide automation apps, and
central templates. The goal is a setup that is easy to reproduce and hard to
misconfigure.

## Repository structure

The organization contains 42 public repositories. `.github` holds the org
profile, templates, runbooks, and community health defaults. Product
repositories are grouped by domain:

- `back-end`: shared state/event backend and supporting services
- `browser`: bookmarklets, extensions, userscripts
- `front-end/tools`: public static data tools
- `front-end/games`: play-and-forget games grouped by goal
- `languages`: compiled, contracts, data, infrastructure, interpreted, UI

Private work stays under the personal account and in Codespaces. It is never
mixed into organization repositories or profiles.

## GitHub Apps

Both apps are installed on the organization for all repositories.

| App | Permissions | Why |
| --- | --- | --- |
| `agent-reactive` | metadata read; contents write; issues write; pull_requests write | event-driven issue improvement, branch/commit creation, PR creation and updates |
| `agent-scheduled` | metadata read; contents write; issues write; pull_requests write | scheduled issue improvement, branch/commit creation, PR creation and updates |

Permission rationale:

- **Metadata: read** — mandatory baseline.
- **Contents: write** — create branches and commits for PRs.
- **Issues: write** — read, comment on, and improve issues.
- **Pull requests: write** — open/update PRs and PR comments.
- **No Workflows** — agents do not edit `.github/workflows/`.
- **No Actions, Checks, Secrets, Administration, or organization permissions** —
  not needed for issue/PR work.
- **No bypass actors** — apps can never bypass rules or merge.
- Apps never approve or merge pull requests. The owner reviews and merges.

If an agent later needs to inspect CI results through the app token, add only
`checks: read`; do not add write permissions.

## Expected branch rules

Every organization repository has the same `main-protection` ruleset on the
default branch:

- pull requests required
- **1 required approval**
- dismiss stale reviews on push
- squash-only merge
- linear history required
- force pushes and non-fast-forward updates blocked
- branch deletion blocked
- auto-merge disabled
- owner account (`gardusi-gustavo`) is the only bypass actor, and only for pull
  requests (merge/approval bypass); direct pushes, deletion, and force-push stay
  blocked
- no GitHub App bypass actors

All repositories also use squash-only merge settings, so the UI and API match the
ruleset. Organization-level rulesets require GitHub Team; on the Free plan the
same ruleset is applied per repository and verified with
`scripts/apply_rulesets.py --check` in `organization-oss/yaml`.

## Credentials

- **Bootstrap/admin:** temporary `gh auth login` HTTPS session with admin scopes
  for repository settings, rulesets, and app/org administration.
- **Daily organization work:** read-heavy, org-scoped fine-grained PAT or
  equivalent credential with limited writes; never personal-repo access.
- **Automation:** `agent-reactive` and `agent-scheduled` GitHub Apps only.
- **Private personal work:** separate account/Codespaces; never on the
  organization workstation.

## Operating rules

- One repository contract, one ruleset, one set of apps: keep the package
  uniform instead of adding per-repository exceptions.
- Every change goes through a pull request and squash merge.
- Owner bypass is for emergency recovery, not routine work.
- Do not put PATs, private keys, or private-account data in organization
  repositories.
