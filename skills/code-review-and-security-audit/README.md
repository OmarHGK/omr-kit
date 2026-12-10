# `code-review-and-security-audit`

> **Category:** Engineering & Security · [← Back to Skills Catalog](../../README.md)

Perform a senior-engineer code review and security audit on pull requests, git diffs, modules, or pre-launch apps—surfacing real vulnerabilities, logic bugs, concurrency hazards, and performance regressions ranked strictly by severity, with zero bikeshedding.

---

## What It Does

- **Four Focused Audit Lenses:**
  1. **Security & Trust Boundaries** — IDOR/broken access control, SQL/command/XSS injection, SSRF/path traversal, secret exposure, and auth/session hygiene.
  2. **Correctness & Concurrency** — Edge cases, null paths, race conditions, partial failures, and unhandled rejections.
  3. **Performance & Reliability** — N+1 queries, unbounded payloads, missing external timeouts, and resource leaks.
  4. **Contracts & Migrations** — Breaking API/schema changes and unsafe database migrations.
- **Evidence-First, Zero Bikeshedding:** Every finding cites an exact `file:line`, concrete impact/exploit scenario, and specific fix—skipping linter-level style nits.
- **Severity-Ranked Verdicts:** Groups issues into **Critical**, **High**, **Medium**, and **Low (max 3)** with a clear **Approve / Request Changes** verdict.
- **Read-Only by Default:** Reports findings first and applies fixes only if you ask.

---

## Install This Skill

### Option 1: Via `npx skills` *(Fastest)*

```bash
# Project-local
npx skills add OmarHGK/omr-kit --skill code-review-and-security-audit

# Global (all workspaces)
npx skills add OmarHGK/omr-kit --skill code-review-and-security-audit -g
```

### Option 2: Selective Load via Antigravity `skills.json`

Add to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/omr-kit/skills",
      "include_only": ["code-review-and-security-audit"]
    }
  ]
}
```

### Option 3: Manual Copy

Copy `skills/code-review-and-security-audit/` into `~/.gemini/config/skills/code-review-and-security-audit/` (global) or `<your-project>/.agents/skills/code-review-and-security-audit/` (project-local).

---

## How to Use (Prompts for Antigravity / `agy`)

- **Review your current branch/PR:**
  > *"Use `code-review-and-security-audit` to review my diff against `main` — rank any security or logic bugs by severity."*
- **Audit a sensitive module:**
  > *"Run `code-review-and-security-audit` on `src/api/auth/` and `src/api/billing/` — check for IDOR, injection, and race conditions."*
- **Pre-launch check:**
  > *"Use `code-review-and-security-audit` in pre-launch mode before I deploy this app to real users."*

---

## Example Interaction

**User**
> Use `code-review-and-security-audit` to review `src/routes/documents.ts` before we merge.

**Agent**
> ### Code Review & Security Audit — `src/routes/documents.ts`
> **Verdict:** Request Changes *(1 Critical, 1 High, 1 Medium)*
>
> - **[C1] Broken Access Control (IDOR)** — `src/routes/documents.ts:38`  
>   - **Impact:** `GET /documents/:id` queries by `id` alone without checking `doc.ownerId === req.user.id`, allowing any authenticated user to read another user's private document.  
>   - **Fix:** Scope the query with `where(and(eq(docs.id, id), eq(docs.ownerId, req.user.id)))` and return `404` when absent.
> - **[H1] Path Traversal on Export** — `src/routes/documents.ts:74`  
>   - **Impact:** `path.join(EXPORT_DIR, req.query.name)` allows `../` escape outside `EXPORT_DIR`.  
>   - **Fix:** Validate with `path.basename()` and verify `resolved.startsWith(path.resolve(EXPORT_DIR))`.
> - **[M1] N+1 Query in List Endpoint** — `src/routes/documents.ts:19`  
>   - **Impact:** Fetches tags inside `Promise.all(docs.map(...))` (1 query per document).  
>   - **Fix:** Batch-fetch tags using `inArray(tags.docId, docIds)`.
>
> Want me to apply **C1** and **H1** now and add regression tests?

---

## Files Included

| File | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core read-only review workflow, severity rules, and anti-bikeshedding guardrails |
| [`references/review-and-security-checklist.md`](./references/review-and-security-checklist.md) | High-signal OWASP security, concurrency, performance, and API contract checklist |
| [`resources/review-report-template.md`](./resources/review-report-template.md) | Severity-ranked review report template with clear verdict and fixes |
