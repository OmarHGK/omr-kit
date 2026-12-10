# Root-Cause Debugging Playbook

Load this playbook when a bug is non-obvious, spans multiple layers, or resists
the first hypothesis.

---

## 1. Common Bug Classes & Where to Look First

| Bug Class | High-Signal First Checks |
| :--- | :--- |
| **Null / Undefined / Type Mismatch** | Trace *upstream* to where the value was created or parsed (API response, optional config, serialization boundary)—not just where it crashed. |
| **Async / Race Condition / Flaky Test** | Check unawaited promises, shared mutable state across tests, stale closures, event ordering, and cleanup/teardown leaks. Never "fix" with arbitrary `sleep()`. |
| **State / Cache Staleness** | Inspect memoization keys, React/UI dependency arrays, browser/build caches, or stale DB/in-memory snapshots. |
| **Environment / Config Drift** | Compare `.env`, runtime version (`node`/`python`), OS path separators, working directory (`cwd`), and lockfile vs. installed packages. |
| **Regression ("It Worked Yesterday")** | Run `git log -n 10 --oneline`, `git diff`, or `git bisect` to isolate the exact commit that broke behavior. |
| **Silent Wrong Output (No Crash)** | Add targeted assertions at intermediate pipeline boundaries (input → transform → output) to binary-search where the value first diverges. |

---

## 2. Symptom-Masking Anti-Patterns (Never Ship These)

- **Swallowing errors:** Wrapping failing code in `try { ... } catch {}` or returning a silent fallback that hides real data corruption.
- **Timing band-aids:** Adding `setTimeout(500)` or `time.sleep(1)` to hide a race condition instead of synchronizing on the actual completion signal.
- **Defensive clutter without understanding:** Slapping `?.` or `|| ""` onto a symptom when the upstream invariant is supposed to guarantee a non-null value.
- **Weakening tests:** Deleting assertions, skipping flaky tests, or changing expected values to match buggy output.
- **Shotgun multi-file edits:** Changing 4 unrelated things at once so you have no idea which edit fixed the issue (or which new bug you introduced).

---

## 3. Binary-Search Isolation Technique

When a failure happens inside a large flow and the cause isn't obvious:

1. **Pick the midpoint** of the execution path (e.g., right after data load, right before serialization, or between API and UI).
2. **Verify the invariant at the midpoint** (log/inspect exact input and output).
3. If the midpoint is already wrong → the bug is in the **first half**.  
   If the midpoint is still valid → the bug is in the **second half**.
4. Repeat 2–3 times. Even a 16-step pipeline narrows to the exact offending
   function in ~4 checks.

---

## 4. Two-Strike Reset Protocol

If two hypotheses fail to explain or fix the bug:

1. **Revert** any unverified edits so the working tree stays clean.
2. **Write down 3 bullets:**
   - What we *know* for a fact (observed outputs only).
   - What we *ruled out* (failed hypotheses).
   - What *unverified assumptions* we haven't checked yet (e.g., *"Are we even running the file we think we're editing?"*, *"Is a build/transpile step stale?"*, *"Is another process or cache serving old state?"*).
3. Test the riskiest unverified assumption next.
