---
name: git-commit-and-pr-prep
description: >-
  Audit git diffs before shipping, flag leftover debug code or accidental
  secrets, split mixed changes into clean atomic conventional commits, and draft
  concise, diff-grounded pull request descriptions. Use this skill when the user
  wants to review their changes before committing, craft clean commit messages,
  organize messy diffs into atomic commits, or write a PR description.
---

# Git Commit & PR Prep

Turn messy working trees and branch diffs into clean, review-ready commits and
accurate pull request descriptions—catching debug leftovers, secrets, and
unrelated churn before anything ships.

## Hard Rules

1. **Diff-Grounded Only:** Base every finding, commit message, and PR bullet on
   actual `git status`, `git diff`, and `git log` output. Never invent test
   results or claim checks ran if they did not.
2. **Never Push or Rewrite History Unasked:** Do **not** run `git push`,
   `git commit --amend`, `git rebase`, `git reset --hard`, or discard working
   changes unless the user explicitly asks.
3. **Confirm Before Committing (Unless Asked):** Present the hygiene audit and
   proposed commit plan first, unless the user explicitly instructed you to go
   ahead and commit immediately.

## Step 1: Identify Mode & Inspect Git State

Determine what the user needs (default to **Pre-Commit Audit & Commit Plan**
when there are uncommitted changes, or **PR Description** when the working tree
is clean and a feature branch is ahead of its base branch):

- **Mode A — Pre-Commit Audit & Atomic Commits**
- **Mode B — PR Description & Reviewer Prep**
- **Mode C — Full Ship Check (Audit + Commits + PR)**

Inspect the repository state first (read-only commands):
- `git status --short --branch`
- `git diff --stat` and `git diff --cached --stat` (plus full diff hunks as
  needed)
- For PR mode: determine the base branch (e.g., `main` or `master`, or ask if
  ambiguous) and inspect `git log <base>..HEAD --oneline` and
  `git diff --stat <base>...HEAD`.

## Step 2: Run the Pre-Ship Hygiene Audit

Read [commit-and-pr-rules.md](./references/commit-and-pr-rules.md) for the full
hygiene checklist and atomic-splitting heuristics.

Scan the diff and report any concrete findings by severity:
- **Blockers (Must Fix Before Shipping):** Hardcoded secrets/tokens/keys,
  accidental `.env` or credential files, broken syntax, or unintended deletion
  of production code.
- **Cleanup Warnings:** Leftover `console.log` / `print` / `debugger`
  statements, commented-out dead code, temporary `TODO`/`HACK` notes, or
  accidental build/cache artifacts.
- **Scope & Noise Check:** Flag unrelated refactors, formatting-only churn, or
  lockfile changes mixed into a feature/fix diff.

If the diff is clean, say so in one line—never manufacture nitpicks.

## Step 3: Execute the Selected Mode

### Mode A: Atomic Commit Plan
1. Group changed files (and hunks, if a single file mixes unrelated edits) into
   the smallest sensible set of **atomic commits**—each representing one
   coherent change (e.g., `feat`, `fix`, `refactor`, `docs`, `test`, `chore`).
2. Write each commit message using **Conventional Commits** (`type(scope):
   imperative summary`, <= 72 chars), adding a brief body only when *why* is
   non-obvious.
3. Present the proposed commit sequence (files per commit + exact message). If
   the user asked to commit now (and there are no Blockers), stage and commit
   each group cleanly; otherwise wait for approval.

### Mode B: PR Description & Reviewer Prep
1. Read [pr-description-template.md](./resources/pr-description-template.md) and
   populate it directly from the branch diff and commit history.
2. Keep the summary focused on **why** and **what changed** (not a file-by-file
   changelog dump).
3. Under **Verification**, list only commands/tests actually run (or mark
   `Not yet run — recommended: <command>` honestly).
4. Highlight 1–3 **Reviewer Focus** points (tricky logic, migrations, edge
   cases, or trade-offs).

## Step 4: Validate & Deliver

Before finishing, verify:

- [ ] No secrets, credentials, or debug leftovers were missed in the diff scan.
- [ ] Every commit message follows Conventional Commits and matches its staged
      files.
- [ ] PR verification claims accurately reflect what was actually executed.
- [ ] No destructive git commands or unrequested pushes were run.

Deliver the audit, commit plan, and/or PR description cleanly in chat, and ask
whether to apply the commits, refine any message, or run a missing check.
