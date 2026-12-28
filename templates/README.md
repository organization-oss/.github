# Repository templates

This repository is the canonical template store for `organization-oss`.
GitHub does not inherit arbitrary files from `.github`, so repositories use
short local pointers plus their own rules instead of copying these files.

## Inheritance

1. [`base/`](https://github.com/organization-oss/.github/tree/main/templates/base)
   - [`docs/issues/`](https://github.com/organization-oss/.github/tree/main/templates/base/docs/issues)
2. [`back-end/`](https://github.com/organization-oss/.github/tree/main/templates/back-end)
3. [`browser/`](https://github.com/organization-oss/.github/tree/main/templates/browser)
4. [`front-end/`](https://github.com/organization-oss/.github/tree/main/templates/front-end)
   - [`games/`](https://github.com/organization-oss/.github/tree/main/templates/front-end/games)
   - [`tools/`](https://github.com/organization-oss/.github/tree/main/templates/front-end/tools)
5. [`languages/`](https://github.com/organization-oss/.github/tree/main/templates/languages)
   - [`compiled/`](https://github.com/organization-oss/.github/tree/main/templates/languages/compiled)
   - [`contracts/`](https://github.com/organization-oss/.github/tree/main/templates/languages/contracts)
   - [`data/`](https://github.com/organization-oss/.github/tree/main/templates/languages/data)
   - [`infrastructure/`](https://github.com/organization-oss/.github/tree/main/templates/languages/infrastructure)
   - [`interpreted/`](https://github.com/organization-oss/.github/tree/main/templates/languages/interpreted)
   - [`ui/`](https://github.com/organization-oss/.github/tree/main/templates/languages/ui)

A repository combines:

1. `templates/base/AGENTS.md`
2. one template overlay, such as `templates/front-end/games/AGENTS.md` or `templates/back-end/AGENTS.md`
3. local rules in the repository's own `AGENTS.md`

Language-category folders hold category-specific overlays; the shared language
contract is `templates/languages/AGENTS.md`. Add another overlay only when a
subtree has rules that genuinely differ from its parent.

## Issue workflow

The manual paper → AI → `docs/issues/*.md` capture flow and the automated
GitHub issue/Project pump are in
[`base/docs/issues/workflow.md`](base/docs/issues/workflow.md). Board lanes,
limits, colors, and the Susanoo color legend are in
[`base/docs/issues/project-board.md`](base/docs/issues/project-board.md).

## Repository pointer

`AGENTS.md`:

```md
# Agent contract

Shared base:
https://github.com/organization-oss/.github/blob/main/templates/base/AGENTS.md

Game rules:
https://github.com/organization-oss/.github/blob/main/templates/front-end/games/AGENTS.md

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
