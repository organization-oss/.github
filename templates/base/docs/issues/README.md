# Local issues

Store ideas and issue backups here as Markdown files. One file is one issue.
See [`workflow.md`](workflow.md) for the manual capture flow, the automated
GitHub issue pump, and Project lanes.

```text
<rank>-<slug>.md
```

- Rank is `3.x` for bugs, `2.x` for documentation or chores, and `1.x` for
  features or code refactors. Higher fraction = more important.
- Compare ranks numerically as decimal fractions, not as raw ASCII strings.
- Use one to six fractional digits in canonical form without trailing zeros:
  `3.1`, not `3.10`. Never file equivalent numeric ranks together.
- Slug is lowercase letters, digits, and hyphens.
- Add a `Tags:` line under the title and mirror the tags as GitHub labels.

## Lifecycle

1. Capture the idea as `docs/issues/<rank>-<slug>.md` using `template.md`.
   If a GitHub issue already exists, keep this file as its local backup.
2. When work starts, create a GitHub issue from the file:

   ```bash
   gh issue create --title "[<rank>] <title>" --body-file docs/issues/<file>.md
   ```

3. Open the work PR from that issue. The PR references the issue (`Closes #N`)
   and deletes the local `.md` file in the same diff.
4. Merge closes the issue and removes the file from the queue. Git history keeps
   the backup. If the PR fails or is abandoned, keep the file.

For parent/tracking issues, a child PR does not delete the parent `.md` file.
Keep it until every child `.md` file is gone, then delete it in the final
cleanup PR.

Local issue files are plain Markdown backups. There is no JSON schema or sync
metadata.
