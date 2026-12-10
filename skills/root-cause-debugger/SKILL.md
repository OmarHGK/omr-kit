---
name: root-cause-debugger
description: >-
  Diagnose and fix software bugs, failing tests, crashes, and unexpected
  runtime behavior through evidence-first root-cause analysis instead of
  shotgun guessing. Use this skill when the user reports a bug, stack trace,
  broken build, flaky test, regression, or mysterious behavior and wants a
  verified fix with a regression check.
---

# Root-Cause Debugger

Fix bugs by proving **why** they happen before editing code—eliminating
shotgun patching, symptom masking, and endless guess-and-check loops.

## Hard Rules

1. **Evidence Before Editing:** Do **not** edit application source files until
   you have reproduced the failure or confirmed the exact root cause via direct
   evidence (failing test, stack trace, log/state output, or verified code
   path).
2. **One Hypothesis at a Time:** Never stack multiple speculative changes in a
   single edit. Test one clear hypothesis, observe the result, and keep or
   revert cleanly.
3. **Two-Strike Reset:** If two consecutive hypotheses fail, **stop patching**.
   List what has been ruled out, question your baseline assumptions
   (environment, config, cached artifacts, versions, upstream inputs), and
   widen the search.
4. **Fix Causes, Not Symptoms:** Do not hide bugs with empty `try/catch`
   blocks, arbitrary `sleep`/timeouts, null-coalescing band-aids, or disabled
   tests.

## Step 1: Capture Exact Failure & Reproduce

Gather the minimum facts needed (inspect files, terminal output, or `git diff`
first before asking the user for missing details):

- **Exact symptom:** Full error message, stack trace, exit code, or observed
  vs. expected behavior.
- **Smallest reproduction:** A single failing unit test, CLI command, API call,
  or minimal click path.
- **Recent changes:** Check recent commits or uncommitted diffs if this is a
  regression.

If the bug cannot be reproduced yet, instrument or narrow inputs until you have
a reliable signal—do not guess blindly.

## Step 2: Isolate & Gather Direct Evidence

Read [debugging-playbook.md](./references/debugging-playbook.md) when dealing
with non-trivial, intermittent, async, environment, or multi-layer failures.

1. **Trace backwards from the symptom** to where the bad state, wrong type, or
   invalid assumption first enters the system.
2. **Inspect real runtime state** (targeted logs, test assertions, debugger
   checks, config values, or network payloads) to confirm what is actually
   happening—never assume a variable holds what its name implies.
3. **Shrink the blast radius:** Use binary search across inputs, modules, or
   commits (`git bisect` / commenting out isolated branches) to pinpoint the
   exact boundary where behavior diverges.

## Step 3: State & Verify the Root-Cause Hypothesis

Before modifying production code, explicitly state in 1–2 sentences:
- **Root Cause:** *What* is actually broken and *why* it produces the observed
  symptom.
- **Evidence:** The specific trace, value, or test output that proves it.

If a quick read-only check or temporary assertion can falsify the hypothesis,
run it first.

## Step 4: Apply Minimal Fix & Regression Check

1. **Make the smallest clean fix** at the true source of the bug (avoid
   unrelated refactors in the same change).
2. **Verify the original reproduction passes** after the fix.
3. **Add or run a regression check:** Write a focused test covering the exact
   failure mode when a test suite exists, and run adjacent tests to confirm no
   new regressions were introduced.
4. **Clean up:** Remove any temporary debug logs, probes, or scratch files.

## Step 5: Deliver Concise Root-Cause Summary

For straightforward bugs, close with a tight 4-line summary (**Root Cause**,
**Evidence**, **Fix**, **Verification**). For complex or multi-session
investigations—or when the user asks for a write-up or PR note—use
[debug-report-template.md](./resources/debug-report-template.md).

Before finishing, verify:

- [ ] Root cause was proven with direct evidence before patching.
- [ ] Fix addresses the underlying cause (no symptom-masking hacks).
- [ ] Original reproduction now passes and adjacent tests/checks are green.
- [ ] Temporary debug instrumentation has been removed.
