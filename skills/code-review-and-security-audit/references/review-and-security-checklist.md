# Code Review & Security Audit Checklist

Load this reference during Step 2 to systematically catch high-impact bugs and
security flaws across stacks.

---

## 1. Security & Trust Boundaries (OWASP High-Signal)

- **Broken Access Control / IDOR:** Does every mutating or private-read route
  verify **both** authentication (*who are you?*) AND authorization (*do you
  own this resource or hold the required role?*)—never trusting client-supplied
  `userId`, `role`, or `isAdmin` fields?
- **Injection:** Are SQL queries parameterized (no string interpolation into
  SQL)? Are shell commands avoiding `exec`/`shell=True` with user input? Are
  HTML/DOM renders safe from XSS (`dangerouslySetInnerHTML`, `innerHTML`,
  unsanitized markdown)?
- **Path Traversal & SSRF:** Are user-supplied filenames/paths normalized and
  confined to an allowed root directory? Are server-side `fetch`/`requests`
  URLs validated against internal/metadata IPs (`127.0.0.1`, `169.254.169.254`)?
- **Secrets & Sensitive Data:** Are tokens/passwords kept out of source code,
  client bundles (`NEXT_PUBLIC_*` / `VITE_*`), URL query params, and error logs?
- **Auth & Session Hygiene:** Are cookies `HttpOnly`, `Secure`, `SameSite`?
  Are passwords hashed with `bcrypt`/`argon2` (never SHA-256/MD5)? Are webhook
  signatures verified with constant-time comparison?

---

## 2. Correctness & Concurrency

- **Boundary & Null Paths:** Empty arrays, `0`, `""`, `null`/`undefined`,
  duplicate items, unicode/long strings, and negative numbers.
- **Async & Race Conditions:** Unawaited promises, stale closures, concurrent
  read-modify-write without transactions/locks (e.g., double-spend or duplicate
  record creation), missing idempotency on retries.
- **Error Handling:** Swallowed errors (`catch {}`), leaking stack traces or
  raw DB errors to end users, or leaving state half-mutated when step 2 of 3
  fails.

---

## 3. Performance & Resource Safety

- **N+1 Queries:** Database or API calls inside a `for`/`map` loop instead of
  batched queries or joins.
- **Unbounded Work:** Missing pagination/limits on list endpoints, unbounded
  in-memory caches, or reading huge uploads completely into RAM.
- **External Calls:** Missing timeouts on HTTP/DB requests, or retrying
  non-idempotent `POST` requests blindly.
- **Leaks:** Event listeners, intervals, subscriptions, DB connections, or file
  handles opened without cleanup/teardown.

---

## 4. API & Schema Contracts

- Are field renames, removed properties, or changed status codes backward
  compatible with existing callers?
- Are DB migrations safe (non-blocking, reversible, handling existing `NULL`
  rows before adding `NOT NULL`)?
