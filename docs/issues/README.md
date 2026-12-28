# .github issues

Store all ideas and issue backups for this repository here as Markdown files:
`<rank>-<slug>.md`. One file is one issue.

Shared rules:
- [Local issue rules](../../templates/base/docs/issues/README.md)
- [Issue workflow](../../templates/base/docs/issues/workflow.md)
- [Project board](../../templates/base/docs/issues/project-board.md)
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
- Backlog order is numeric rank descending. The Project `to do` lane keeps the
  highest-ranked actionable items first and is uncapped.
- `parent` issues are tracking-only and are skipped by the automated pump.

## Tags and labels

Put a `Tags:` line under the title using the active controlled set:

```text
policy, schema, templates, workflow, lint, pilot, rollout,
cleanup, migration, config, ci, parent, bug
```

Mirror the tags as GitHub labels on the published issue. Create any missing
labels in this repository before publishing.

- `parent` marks tracking issues.
- `bug` is for regressions in the policy or workflow.
- Do not add labels for board state (`in-progress`, `todo`, `blocked`); board
  state lives in Project lanes. The rank in the filename is the ordering.

Unused or legacy labels still present in this repository:

```text
accessibility, blocked, documentation, duplicate, enhancement,
good first issue, help wanted, invalid, question, wontfix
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

The repository uses the private organization Project
[`.github`](https://github.com/orgs/organization-oss/projects/1).
Enable the built-in Auto-add to project workflow for the linked repository so
new issues are picked up automatically.

- `docs/issues/*.md` is the unbounded backlog; only active items go on the
  Project.
- Lanes run left to right (closest to done on the left):
  `to merge 🟠` → `to fix 🔴` → `in progress 🟢` → `active 🔵` → `milestone 🟡` → `to do 🟣` → `draft 🌸`
- `draft 🌸` and `to do 🟣` are infinite; ideas come and go.
- `milestone 🟡` groups related child issues into a parent/milestone page; a
  few candidate milestones are fine. `active 🔵` holds one selected milestone
  with a few issues and must be finished before picking the next group.
- `in progress 🟢` holds about one draft PR per repo; `to fix 🔴` holds about
  one trigger at a time (human or bot); `to merge 🟠` holds about one ready PR.
- `to fix 🔴` means things got messed up and must go back: patch to
  `to merge 🟠`, or abort with a note and close the PR. Never move a half-dead
  PR back to `to do 🟣`.
- `to do 🟣` is uncapped; the pump promotes the highest-ranked unpublished
  `.md` files. `parent` issues are skipped.
- There is no `Backlog` lane and no `done` lane.
- Lane meanings, limits, colors, and flow are in
  [`project-board.md`](../../templates/base/docs/issues/project-board.md).
- Create Projects lazily per repository when work starts, not for all empty
  repositories.

## Labels to bootstrap

```text
policy  schema  templates  workflow  lint  pilot  rollout
cleanup  migration  config  ci  parent  bug
```
