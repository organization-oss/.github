# Access and tokens

`organization-oss` is a public-only organization. Automation uses GitHub Apps.
Private personal work stays under the personal account and in Codespaces, never
on the organization workstation.

## Working model

- **Public organization:** move fluidly with AI. GitHub Apps handle branch
  management and PR preparation; the owner defines what needs to be done, which
  fixes are required, and when to merge.
- **Private personal account:** worked on in Codespaces only. Private
  repositories are not cloned on this machine.
- **Deliberate private speed:** private work is slower, like paper and pen, to
  keep a human thinking filter.
- **Human merge gate:** no auto-merge. Apps never push to `main`, approve, or
  merge; the owner reviews and merges.

## Credential modes

### Bootstrap / administration

Use `gh auth login` over HTTPS when repository settings, rulesets, descriptions,
or other admin operations are required:

```bash
gh auth login --hostname github.com --git-protocol https --web \
  --scopes "repo,workflow,admin:org,write:org,read:org,delete_repo,project,gist,admin:public_key"
```

This is a broad, temporary admin session. Use it for setup and wrap-up only;
do not treat it as the daily credential.

### Daily interactive use

Prefer an organization-scoped fine-grained PAT with lots of read access and only
the writes needed for normal work. If a PAT is used, authenticate `gh` with it
via the keyring (`gh auth login --with-token`) or a secret manager. Never place
it in a shell profile, remote URL, repository file, or image.

- Resource owner: `organization-oss`
- Repository access: only `organization-oss` repositories, never personal repos
- Expiration: 30–90 days; rotate deliberately

| Permission | Level | Use |
| --- | --- | --- |
| Metadata | Read | mandatory |
| Contents | Read and write | branches and commits |
| Pull requests | Read and write | create/update PRs |
| Issues | Read and write | issue work |
| Workflows | Read and write | only when editing `.github/workflows/` |
| Actions | Read | workflow visibility |
| Checks | Read | CI status visibility |
| Commit statuses | Read | status visibility |
| Deployments | Read | deployment visibility |
| Environments | Read | environment visibility |
| Pages | Read | Pages status |
| Releases | Read | release/tag visibility |
| Repository rulesets | Read | ruleset audits |
| Projects | Read | project board visibility |

Do not grant Administration, organization permissions, Secrets, Deploy keys,
Webhooks, or billing permissions for normal use.

### Automation

One GitHub App is the automation identity:

- `master-of-the-moon` — metadata read; contents write; issues write; pull_requests write; used for agent issue/PR work, branch/commit creation, and PR/comment ownership.

The app is installed org-wide, is not a ruleset bypass actor, and never approves
or merges PRs. PR CI and tag/release workflows use only the repository
`GITHUB_TOKEN`. No PATs in Actions or repository files.

## Branch rules

Every organization repository uses the same `main-protection` ruleset:

- pull requests only on `main`
- **1 required approval**
- squash-only merge, linear history
- force pushes and branch deletion blocked
- no auto-merge
- owner account (`gardusi-gustavo`) can bypass approval requirements for pull
  requests only; no app bypass actors

## Identity separation

- **Organization:** public repos only; the org profile describes public work
  only.
- **Personal account:** private work, handled in Codespaces only; no private
  clone, private token, or private backup mirror on this machine.
- **Operator credentials:** keep admin/bootstrap access separate from daily
  work; drop broad scopes when setup is finished.

## Separation test

With an org-scoped credential active:

```bash
gh repo view organization-oss/lists        # must succeed
gh repo view gardusi-gustavo/wiki          # must fail (404/not found)
gh repo view gardusi-gustavo/records       # must fail
git ls-remote https://github.com/organization-oss/lists.git HEAD   # succeeds
git ls-remote https://github.com/gardusi-gustavo/wiki.git HEAD     # must fail
```

If either private repository is readable, the credential is scoped too broadly.
Re-scope or replace it before using it for organization work.
