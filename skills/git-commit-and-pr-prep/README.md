# `git-commit-and-pr-prep`

> **Category:** Engineering & Shipping · [← Back to Skills Catalog](../../README.md)

Audit git diffs before shipping, catch leftover debug code or accidental secrets, split mixed changes into clean atomic conventional commits, and draft accurate, reviewer-friendly pull request descriptions.

---

## What It Does

- **Pre-Ship Hygiene Audit:** Scans `git diff` for blockers (leaked keys/tokens, `.env` files, merge markers) and cleanup warnings (stray `console.log`/`print`, dead commented-out code, unrelated formatting churn).
- **Atomic Conventional Commits:** Splits mixed working trees into coherent, revertible commits with crisp Conventional Commit messages—without blindly running `git add -A`.
- **Diff-Grounded PR Descriptions:** Generates clean PR summaries (Why, What Changed, honest Verification status, and Reviewer Focus) grounded strictly in the real branch diff.
- **Safe by Default:** Never pushes, force-pushes, amends published history, or discards working changes unless you explicitly ask.

---

## Install This Skill

### Option 1: Via `npx skills` *(Fastest)*

```bash
# Project-local
npx skills add OmarHGK/omr-kit --skill git-commit-and-pr-prep

# Global (all workspaces)
npx skills add OmarHGK/omr-kit --skill git-commit-and-pr-prep -g
```

### Option 2: Selective Load via Antigravity `skills.json`

Add to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/omr-kit/skills",
      "include_only": ["git-commit-and-pr-prep"]
    }
  ]
}
```

### Option 3: Manual Copy

Copy `skills/git-commit-and-pr-prep/` into `~/.gemini/config/skills/git-commit-and-pr-prep/` (global) or `<your-project>/.agents/skills/git-commit-and-pr-prep/` (project-local).

---

## How to Use (Prompts for Antigravity / `agy`)

- **Audit & split messy changes:**
  > *"Use `git-commit-and-pr-prep` to audit my current diff, flag any debug leftovers, and propose clean atomic commits."*
- **Draft a PR description:**
  > *"Use `git-commit-and-pr-prep` to write a concise PR description for this branch against `main`."*
- **Full pre-ship check:**
  > *"Run `git-commit-and-pr-prep` on my working tree — check for hygiene issues, organize the commits, and prep my PR summary."*

---

## Example Interaction

**User**
> Use `git-commit-and-pr-prep` to audit my working tree, flag anything messy, and propose clean atomic commits.

**Agent**
> ### Pre-Ship Hygiene Audit
> - **Blocker:** None (no secrets, `.env` files, or merge markers found).
> - **Cleanup Warning:** Leftover `console.log("DEBUG payload", body)` at `src/api/orders.ts:62` — recommend removing before committing.
>
> ### Proposed Atomic Commit Plan (2 Commits)
> 1. **`fix(orders): validate positive quantity before charging card`**  
>    Files: `src/api/orders.ts`, `tests/api/orders.test.ts`
> 2. **`docs(readme): document local Stripe webhook setup`**  
>    Files: `README.md`
>
> Should I remove the leftover `console.log` and create these 2 commits (without pushing)?

---

## Files Included

| File | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core diff-audit, atomic commit, and PR prep workflow with safety guardrails |
| [`references/commit-and-pr-rules.md`](./references/commit-and-pr-rules.md) | Hygiene red flags, Conventional Commits table, and atomic splitting heuristics |
| [`resources/pr-description-template.md`](./resources/pr-description-template.md) | Reviewer-friendly pull request description template |
