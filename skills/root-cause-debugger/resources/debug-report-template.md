# Root-Cause Debug Report: <Short Bug Title>

## Symptom & Reproduction
- **Observed Behavior:** <Exact error message, stack trace summary, or wrong output>
- **Expected Behavior:** <What should happen instead>
- **Reproduction:** `<Exact command, test, or minimal steps>`

## Root Cause & Evidence
- **Root Cause:** <1–2 sentences explaining *why* the bug occurred at its true origin>
- **Direct Evidence:** <Specific file/line, runtime value, trace, or bisect commit that proved it>
- **Ruled Out** *(if applicable)*: <Brief list of false leads eliminated during investigation>

## Fix Applied
- **Changed Files:** `<file-path-1>`, `<file-path-2>`
- **Summary:** <Minimal change made at the root cause>

## Verification & Regression Guard
- **Original Repro:** Passed (`<command or check>`)
- **Regression Test:** <Added/updated test name and path, or manual verification check>
- **Adjacent Checks:** <Test suite / build / lint result>
