---
name: automated-test-writer
description: >-
  Write high-signal, behavior-first unit and integration tests covering happy
  paths, edge cases, and failure modes without brittle over-mocking, matching
  the repository's real test runner and verifying every test passes cleanly.
  Use this skill when the user wants to add tests for a new feature or module,
  close test coverage gaps, stabilize brittle tests, or design a test plan.
---

# Automated Test Writer

Write fast, deterministic, **behavior-first** tests that catch real
regressions—eliminating brittle mock-heavy tests, happy-path-only coverage,
and unverified test files.

## Hard Rules

1. **Test Behavior, Not Internals:** Assert on public outputs, state changes,
   and boundary side effects—not private implementation details or brittle call
   order unless ordering is part of the contract.
2. **Never Mock the Thing Under Test:** Only fake true external boundaries
   (HTTP/network, clock/time, randomness, third-party SDKs, or external DBs
   when unit testing). Never write tautology tests that just verify a mock
   returned what you told it to return.
3. **Run & Verify Every Test:** Always execute the test suite after writing
   tests (unless no test runner exists in the environment—in which case state
   that explicitly). Never claim tests pass without running them.
4. **Match Existing Conventions:** Follow the repo's real test framework, file
   naming (`*.test.ts`, `test_*.py`, `*_test.go`), fixtures, and assertion
   style—do not install a second test runner unasked.

## Step 1: Detect Stack, Runner & Mode

Inspect the workspace before writing a single test:
- Identify the test framework, command, and config (`package.json`,
  `vitest.config.*`, `jest.config.*`, `pyproject.toml`, `pytest.ini`, `go.mod`,
  `Cargo.toml`) plus 1–2 existing test files to match local conventions.
- Determine the mode:
  - **Mode A — Write Tests for Target Module / Feature** (default)
  - **Mode B — Close Coverage & Edge-Case Gaps** (strengthen an existing suite)
  - **Mode C — Test Plan Only** (design the test matrix before writing code;
    use [test-plan-template.md](./resources/test-plan-template.md))

## Step 2: Design High-Signal Test Cases

Read [testing-heuristics.md](./references/testing-heuristics.md) for boundary
catalogs, mocking rules, and anti-patterns.

Read the target source code thoroughly and map out concrete cases across four
categories before writing code:
1. **Core Happy Paths:** Representative realistic inputs proving the primary
   contract works end-to-end.
2. **Boundary & Edge Cases:** Empty inputs, `0`, negative numbers, `null` /
   `undefined`, single-item vs. many-item collections, duplicate entries,
   whitespace/unicode, and limit boundaries.
3. **Error & Failure Paths:** Invalid inputs, malformed payloads, unauthorized
   access, missing records, and external dependency failures/timeouts.
4. **State & Invariants:** Idempotency (calling twice doesn't corrupt state),
   rollback on partial failure, and deterministic handling of time/timezone.

Skip redundant tests that exercise the exact same code path with slightly
different strings.

## Step 3: Write Clean, Self-Contained Tests

- Structure each test clearly (**Arrange → Act → Assert**) with descriptive
  names that read like specifications (*"rejects expired token with 401"*
  instead of *"test auth 2"*).
- Keep every test **isolated and order-independent** (clean up state, temp
  files, timers, and mocks in `afterEach`/teardown; avoid shared mutable
  globals).
- Prefer real lightweight collaborators (in-memory stores, temp dirs, real
  parsers) over heavy mocks whenever fast and deterministic.
- Never use real network calls or arbitrary `sleep()` waits—control clocks and
  async completion signals cleanly.

## Step 4: Execute, Verify & Report

1. Run the new test file(s) and the surrounding suite via the repo's test
   command.
2. If a test exposes a **real bug in production code**, do **not** weaken the
   test to make it pass—flag the bug clearly and ask whether to fix it (or
   hand off to `root-cause-debugger`).
3. Verify before finishing:
   - [ ] Tests match the repo's framework, naming, and folder conventions.
   - [ ] Happy paths, edge cases, and failure paths are all covered.
   - [ ] No over-mocking, flaky timers, or shared mutable test state.
   - [ ] Test suite was executed and passed cleanly (with exact command &
         pass count reported).

Summarize the test file(s) added/updated, the key behaviors and edge cases
covered, and the exact verification command + result.
