# .github issues

Store all ideas and issue backups for this repository here as Markdown files:
`<rank>-<slug>.md`. One file is one issue.

Shared rules:
- [Local issue rules](../../templates/base/docs/issues/README.md)
- [Issue workflow](../../templates/base/docs/issues/workflow.md)
- [Issue template](../../templates/base/docs/issues/template.md)

## Ordering and titles

- Ranks are decimal plates; compare them numerically, not as raw ASCII strings.
- Higher fraction = higher priority. `3.x` is a bug, `2.x` documentation or
  chore, `1.x` feature or refactor.
- Use one canonical decimal form without trailing zeros; never file equivalent
  variants such as `1.9` and `1.90`.
- `1.90` is intentionally reserved in the current policy/model set.
- The current queue runs from `1.99` through `1.84`, with `1.90` reserved.
- The Markdown H1 is the short imperative title. The GitHub issue title is
  `[<rank>] <Title>`.
- Backlog order is numeric rank descending. The Project `Todo` lane keeps the
  highest-ranked actionable items first.
- `parent` issues are tracking-only and do not consume Todo slots.

## Tags and labels

Put a `Tags:` line under the title using the active controlled set:

```text
policy, schema, templates, workflow, lint, pilot, rollout,
cleanup, migration, config, ci, parent, bug, blocked
```

Mirror the tags as GitHub labels on the published issue. Create any missing
labels in this repository before publishing.

- `parent` marks tracking issues.
- `bug` is for regressions in the policy or workflow.
- `blocked` is only for an issue that is waiting on something else.
- Do not add labels for board state (`in-progress`, `todo`) or priority; the
  rank in the filename is the ordering.

Legacy GitHub defaults still present in this repository but not used by this
workflow:

```text
accessibility, documentation, duplicate, enhancement, good first issue,
help wanted, invalid, question, wontfix
```

## Lifecycle

1. Capture the issue as `docs/issues/<rank>-<slug>.md`.
2. Create a GitHub issue from the file with title `[<rank>] <Title>`.
3. The work PR references the issue (`Closes #N`) and deletes the local `.md`
   file in the same diff. A failed or abandoned PR keeps the file.
4. A parent `.md` is not deleted by a child PR. It stays until every child
   `.md` file is gone, then is deleted in the final cleanup PR.

Manual capture starts on paper or in a note, is refined with an AI model, and
is then written into `docs/issues/` by hand. GitHub issue creation and Project
management are automated as described in the
[issue workflow](../../templates/base/docs/issues/workflow.md).

## Project board convention

No GitHub Project exists for this repository yet. It can be created once the
token has `project` scope.

- `docs/issues/*.md` is the unbounded backlog; only active-sprint items go on
  the Project.
- Lanes run left to right:
  `Done/Merged` → `In Review` → `In Progress` → `Todo`.
- `Todo` is WIP-limited to `N` items; the default is `N = 5`.
- The automated pump fills free Todo slots with the highest-ranked unpublished
  `.md` files; `parent` issues are skipped and do not count toward `N`.
- `blocked` is a label, not a lane.
- There is no `Backlog` lane.
- Create Projects lazily per repository when work starts, not for all empty
  repositories.

## Labels to bootstrap

```text
policy  schema  templates  workflow  lint  pilot  rollout
cleanup  migration  config  ci  parent  bug  blocked
```
