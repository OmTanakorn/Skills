---
name: commit-convention
description: "Apply this workspace's commit and pull-request conventions. Use when drafting a commit message, committing changes, or creating a PR. Do not trigger for staging or ordinary code changes alone."
---

# Commit Convention

Use Conventional Commits, with optional Jira ticket and Smart Commit suffixes.
Keep message drafting separate from repository mutations:

- **Message requested:** return a proposed message only.
- **Commit requested:** inspect the status and diff, stage only the intended changes,
  commit them, then verify the result. A commit request does not include pushing.
- **PR requested:** create the PR from the existing committed branch state. Report
  uncommitted work instead of silently committing it.

## Commit message

```
<type>(<scope>): <subject> [JIRA-ID] #time <spent> #comment <msg>
```

- `type`: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, or `perf`.
- `scope`: optional, short, and derived from the affected area.
- `subject`: imperative, lowercase, no trailing period, and at most 72 characters.
- `[JIRA-ID]`: include only when the task or branch identifies a ticket
  unambiguously. Never invent a key.
- `#time` and `#comment`: include only when the user supplies or explicitly asks
  for them; these suffixes can mutate Jira when the commit reaches an integrated
  remote.

Choose the type, scope, and subject from the actual diff. The subject states what
changed; use a commit body when the reason needs more context.

## Examples

```
chore(skills): remove superseded custom skills
fix(auth): handle expired session token
feat(billing): calculate monthly vat [PROJ-412]
feat(billing): calculate monthly vat [PROJ-412] #time 2h #comment Add VAT calculation
```

Keep one logical change per commit. Before committing, check the staged diff for
unrelated files and sensitive data. After committing, report the commit hash and
subject plus any worktree changes left uncommitted.

## Pull requests

Use a Conventional Commit-style PR title. Keep Jira Smart Commit commands out of
the title. The PR body should identify the change, verification performed, and
the linked issue when one exists (`Closes #<issue_number>`).

When the user asks to create the PR, use `gh pr create` directly and report the
resulting URL. Target `develop` when `origin/develop` exists in the repository
(`gh pr create --base develop ...`) and the repo default branch otherwise — pass
an explicit `--base <branch>` when a release branch is the intended target.
