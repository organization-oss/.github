# Public organization fine-grained PAT

Interactive local access to `organization-oss` public repositories can use a
fine-grained personal access token instead of `gh auth login`.

## Scope

- **Use:** local interactive `gh` and git access to public organization repos.
- **Not for automation:** GitHub App installation tokens remain the automation
  identity; do not put PATs in Actions secrets or repository files.
- Private repositories (`gardusi-gustavo/wiki`, `gardusi-gustavo/records`) must
  use separate credentials and must never be reachable with this token.

## Token configuration

Create a fine-grained PAT in GitHub web settings (GitHub does not expose a
token-creation API for `gh`):

- Resource owner: `organization-oss` (or repository access restricted
  explicitly to `organization-oss` repositories).
- Repository access: only `organization-oss` public repositories.
- Expiration: 30–90 days; rotate deliberately.

Minimum repository permissions:

| Permission | Level | Use |
| --- | --- | --- |
| Contents | Read and write | branches and commits |
| Pull requests | Read and write | create/update PRs |
| Issues | Read and write | issue work |
| Metadata | Read-only | mandatory |
| Workflows | Read and write | only when editing `.github/workflows/` |
| Actions | Read | workflow visibility |

Do not grant Administration or organization permissions for normal use.

## Local setup without `gh auth login`

- Store the token outside Git with mode `600`, e.g.
  `~/.config/gh/org-token`.
- Load it into `GH_TOKEN` from the shell profile; `gh` and the GitHub git
  credential helper use the environment token without `gh auth login`.
- Run `gh auth logout` so no broader keyring login silently provides private
  repository access.
- Never commit the token, paste it into issue text, or store it in a public
  repository secret.

## Separation test

With only `GH_TOKEN` set:

```bash
gh repo view organization-oss/lists        # must succeed
gh repo view gardusi-gustavo/wiki          # must fail (404/not found)
gh repo view gardusi-gustavo/records       # must fail
git ls-remote https://github.com/organization-oss/lists.git HEAD   # succeeds
git ls-remote https://github.com/gardusi-gustavo/wiki.git HEAD     # must fail
```

If either private repository is readable, the token is scoped to all personal
repositories rather than `organization-oss` only. Re-scope or replace it before
using it for organization work.
