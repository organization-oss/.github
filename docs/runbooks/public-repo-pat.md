# Public organization PAT and working model

`organization-oss` is a public-only organization. Local interactive access uses
one fine-grained personal access token scoped to organization repositories;
automation uses GitHub Apps. Private work stays under the personal account and
is handled through Codespaces, never on the organization workstation.

## Working model

- **Public organization:** move fluidly with AI. GitHub Apps handle branch
  management and PR preparation; the owner defines what needs to be done, which
  fixes are required, and when to merge.
- **Private personal account:** worked on in Codespaces only. Private
  repositories are not cloned on this machine and the organization token must
  never reach them.
- **Deliberate private speed:** private work is slower, like paper and pen, to
  keep a human thinking filter. The slowdown is intentional.
- **Human merge gate:** no auto-merge. Apps never push to `main`, approve, or
  merge; the owner reviews and merges.

## Token scope

Create a fine-grained PAT in GitHub web settings (GitHub does not expose a
token-creation API for `gh`):

- Resource owner: `organization-oss` (or repository access explicitly limited
  to `organization-oss` repositories — never all personal repositories).
- Repository access: only `organization-oss` public repositories.
- Expiration: 30–90 days; rotate deliberately.

Repository permissions:

| Permission | Level | Use |
| --- | --- | --- |
| Contents | Read and write | branches and commits |
| Pull requests | Read and write | create/update PRs |
| Issues | Read and write | issue work |
| Metadata | Read-only | mandatory |
| Workflows | Read and write | only when editing `.github/workflows/` |
| Actions | Read | workflow visibility |

Do not grant Administration or organization permissions for normal use.

## Identity separation

- **Interactive local use:** org fine-grained PAT in `~/.config/gh/org-token`,
  loaded into `GH_TOKEN` by the shell profile.
- **Automation:** GitHub App installation tokens only; no PATs in Actions or
  repository files.
- **Private repositories:** Codespaces only; no private clone, private token,
  or private backup mirror on this machine.

## Local setup without `gh auth login`

- Store the token outside Git with mode `600` at
  `~/.config/gh/org-token`.
- Load it into `GH_TOKEN` from the shell profile; `gh` and the GitHub git
  credential helper use the environment token.
- Run `gh auth logout` so no broader keyring login silently provides private
  repository access.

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
