---
name: code-review-and-security-audit
description: >-
  Perform a senior-engineer code review and security audit on pull requests,
  git diffs, modules, or pre-launch apps—identifying auth and injection flaws,
  logic and concurrency bugs, N+1 performance hazards, and breaking API changes
  ranked strictly by severity with concrete fixes. Use this skill when the user
  wants a thorough code review, security check, PR critique, or pre-launch
  audit before merging or shipping.
---

# Code Review & Security Audit

Deliver high-signal, senior-engineer code reviews and security audits—catching
real vulnerabilities, logic bugs, and regressions **without** padding the
report with linter-level bikeshedding.

## Hard Rules

1. **Read-Only by Default:** Inspect and report findings first. Do **not** edit
   source files unless the user explicitly asks you to apply the fixes.
2. **Evidence & Impact Required:** Every finding must cite an exact
   `file:line` (or symbol), explain the **concrete failure or exploit
   scenario**, and provide a **specific fix**. Never flag hypothetical or
   vague worries without code evidence.
3. **Zero Bikeshedding:** Skip formatting, import ordering, and trivial naming
   nits unless they cause real ambiguity or bugs.
4. **Honest Verdict:** If the code is solid and has no Critical/High issues, say
   so clearly—never invent flaws to look thorough.

## Step 1: Identify Scope & Mode

Determine what to review from the user's prompt:
- **Mode A — PR / Diff Review:** Inspect `git diff` or `git diff <base>...HEAD`
  plus surrounding file context (never review a diff hunk blind without
  checking callers/types).
- **Mode B — Module / Security Deep-Dive:** Audit specific files, auth flows,
  API routes, or database queries requested by the user.
- **Mode C — Pre-Launch Readiness Audit:** Scan the app's auth boundaries,
  env/secret handling, input validation, error handling, and deployment config
  before shipping to real users.

## Step 2: Run the Multi-Lens Audit

Read [review-and-security-checklist.md](./references/review-and-security-checklist.md)
and evaluate the target code across four focused lenses:

1. **Security & Trust Boundaries:** Auth/authorization checks (IDOR, missing
   role/owner checks), injection (SQL, command, template, XSS), SSRF/path
   traversal, secret exposure, unsafe deserialization, and CORS/CSRF/cookie
   flags.
2. **Correctness & Edge Cases:** Off-by-one errors, null/undefined paths,
   unhandled promise rejections, partial failures, race conditions, stale
   state, and timezone/currency precision bugs.
3. **Performance & Reliability:** N+1 queries, unbounded loops/payloads,
   missing timeouts/retries on external calls, memory/listener leaks, and
   blocking I/O on hot paths.
4. **Contracts & Maintainability:** Breaking API/schema changes, missing
   migrations/rollback safety, swallowed errors, and hidden coupling.

## Step 3: Rank Findings & Deliver Report

Read [review-report-template.md](./resources/review-report-template.md) and
structure the review strictly by severity:

- **Critical** *(Must fix before merge/launch — exploitable vulnerability, data
  loss, or crash)*
- **High** *(Likely bug, auth gap, race condition, or broken contract)*
- **Medium** *(Performance hazard, missing error boundary, or fragile pattern)*
- **Low / Optional** *(Cap at 3 concise items max)*

Close with a clear verdict (**Approve**, **Approve with Minor Notes**, or
**Request Changes**) and ask whether the user wants you to apply the
Critical/High fixes directly.

## Step 4: Validate Before Delivering

- [ ] Every finding cites verified `file:line` evidence from the actual code.
- [ ] Every Critical/High finding includes both *why it breaks/is exploitable*
      and a *concrete fix*.
- [ ] No source files were modified unless explicitly requested.
- [ ] Review stays concise and free of formatting/style bikeshedding.
