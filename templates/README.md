# Repository templates

This repository is the canonical template store for `organization-oss`.
GitHub does not inherit arbitrary files from `.github`, so repositories use
short local pointers plus their own rules instead of copying these files.

## Inheritance

```text
templates/base/                    every repository
├── AGENTS.md
└── docs/issues/
    ├── README.md                  issue lifecycle
    └── template.md                Markdown issue template

templates/pages/dashboards/        base + dashboard rules
templates/pages/games/             base + game rules
templates/browser/                 base + browser rules
templates/tools/                   base + package rules
```

A repository combines:

1. `templates/base/AGENTS.md`
2. one subtree overlay, such as `templates/pages/games/AGENTS.md`
3. local rules in the repository's own `AGENTS.md`

Add another overlay only when a subtree has rules that genuinely differ from
its parent.

## Repository pointer

`AGENTS.md`:

```md
# Agent contract

Shared base:
https://github.com/organization-oss/.github/blob/main/templates/base/AGENTS.md

Game rules:
https://github.com/organization-oss/.github/blob/main/templates/pages/games/AGENTS.md

## Local rules

- Repository-specific rule.
```

`docs/issues/README.md`:

```md
# Issues

Store ideas and issue backups here as `<rank>-<slug>.md`.
Create a GitHub issue from the `.md` when work starts; the work PR closes the
issue and deletes the `.md`.

Rules and template:
https://github.com/organization-oss/.github/tree/main/templates/base/docs/issues
```

## What stays local

- `docs/issues/*.md` files are local to each repository. They are the raw issue
  backups and are deleted by the PR that closes the corresponding GitHub issue.
- Repository-specific `README.md`, code, data, and `AGENTS.md` rules stay in the
  repository.
- `profile/README.md` is the organization profile and renders on the
  organization page.

## GitHub-native inheritance

GitHub itself only inherits supported community health defaults and reusable
workflows from `.github`. The files under `templates/` are shared by convention
through the local pointers above.
