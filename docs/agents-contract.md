# Agent contract

Shared rules for every `organization-oss` repository. A repository's local
`AGENTS.md` points to this base, a subtree overlay, and any local rules.

- Read `README.md`, `docs/README.md`, and the local issue queue in `docs/issues/`.
- Store ideas and issue backups as Markdown files in `docs/issues/`. If a
  GitHub issue exists or is opened, keep the matching local `.md` file as well.
- Name local issue files `<rank>-<slug>.md`: `3.x` bug, `2.x` documentation or
  chore, `1.x` feature or refactor; higher fraction = more important.
- Pick the highest-ranked local issue for new work. Create a GitHub issue from
  its `.md` file when one does not exist yet.
- The work PR references the GitHub issue (`Closes #N`) and deletes the local
  `.md` file in the same diff; merge completes the task.
- Keep public data only; never add secrets or personal data.
- Keep changes small: at most 5 commits and 4 changed files unless the
  repository documents a different limit.
- Run the repository's local CI before opening a PR.
- Do not add editor or devcontainer configuration.
