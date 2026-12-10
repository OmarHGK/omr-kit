# Commit & PR Craft Rules

Use these rules during diff audits, atomic commit splitting, and PR prep.

---

## 1. Pre-Ship Hygiene Checklist

### Blockers (Stop & Flag Immediately)
- **Secrets & Credentials:** API keys, bearer tokens, private keys, database
  URLs with passwords, `.env`, `.pem`, or `serviceAccount*.json`.
- **Accidental Data / Artifacts:** Local DB dumps, `node_modules/`, `dist/`,
  `__pycache__/`, `.DS_Store`, or large binary scratch files not meant for git.
- **Broken / Unfinished Code:** Unresolved merge markers (`<<<<<<<`), syntax
  errors, or skipped/disabled assertions (`it.skip`, `@pytest.mark.skip`) added
  by accident.

### Cleanup Warnings
- **Debug Leftovers:** Stray `console.log`, `print(`, `dbg!`, `debugger`, or
  hardcoded test flags (`const FORCE_ADMIN = true`).
- **Dead Code:** Large blocks of commented-out code left behind "just in case."
- **Unrelated Churn:** Massive whitespace/formatter diffs mixed into a small
  bug fix (recommend splitting formatting into its own `style:` commit).

---

## 2. Conventional Commits Reference

Format: `<type>(<optional-scope>): <imperative lowercase summary>` (<= 72 chars,
no trailing period).

| Type | When to Use |
| :--- | :--- |
| `feat` | New user-facing feature or capability |
| `fix` | Bug fix (behavior correction) |
| `refactor` | Internal code restructure with no behavior change |
| `docs` | Documentation, READMEs, comments only |
| `test` | Adding or updating tests only |
| `chore` | Tooling, deps, config, build scripts, repo maintenance |
| `perf` | Measurable performance improvement |
| `style` | Formatting/linting only (zero logic change) |

**Good:** `fix(auth): refresh expired token before retrying failed request`  
**Avoid:** `fixed stuff`, `updates`, `WIP`, `misc changes`

---

## 3. Atomic Splitting Heuristics

Split changes into separate commits when:
1. **A bug fix is mixed with a refactor or new feature** → commit the fix (or
   prep refactor) separately so either can be reverted cleanly.
2. **Dependency/config updates are mixed with feature logic** → separate
   `chore(deps): ...` from `feat(...): ...`.
3. **Docs/README updates are unrelated to a code fix** → keep `docs:` distinct
   unless the doc directly documents the new feature in the same commit.

Do **not** over-split: a feature + its unit tests + its tiny type update belong
together in one cohesive commit.

---

## 4. Safe Git Inspection Commands

- Working tree summary: `git status --short --branch`
- Unstaged vs. staged stats: `git diff --stat` and `git diff --cached --stat`
- Branch commits vs. base: `git log <base>..HEAD --oneline`
- Branch diff vs. base: `git diff --stat <base>...HEAD`
- Stage specific files: `git add <file1> <file2>`
- Never run `git add -A` blindly when hygiene warnings or unrelated files exist.
