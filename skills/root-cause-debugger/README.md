# `root-cause-debugger`

> **Category:** Engineering & Debugging · [← Back to Skills Catalog](../../README.md)

Diagnose and fix software bugs, failing tests, crashes, and regressions through **evidence-first root-cause analysis** instead of shotgun guessing.

---

## What It Does

- **Evidence Before Editing:** Blocks premature patching—forces reproduction and direct evidence (traces, runtime state, failing tests, or binary-search isolation) before touching source code.
- **One Hypothesis at a Time:** Stops stacked speculative edits so every change is intentional and cleanly verifiable.
- **Two-Strike Reset Protocol:** If two hypotheses fail, stops the guess-and-check loop, reverts unverified edits, lists what's been ruled out, and challenges hidden environment/config assumptions.
- **Zero Symptom Masking:** Refuses band-aid fixes like swallowed exceptions, arbitrary `sleep()` delays, or weakened tests.
- **Minimal Fix + Regression Guard:** Fixes the true origin of the bug, verifies the original reproduction passes, adds/runs a regression check, and cleans up temporary debug probes.

---

## Install This Skill

### Option 1: Via `npx skills` *(Fastest)*

```bash
# Project-local
npx skills add OmarHGK/omr-kit --skill root-cause-debugger

# Global (all workspaces)
npx skills add OmarHGK/omr-kit --skill root-cause-debugger -g
```

### Option 2: Selective Load via Antigravity `skills.json`

Add to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/omr-kit/skills",
      "include_only": ["root-cause-debugger"]
    }
  ]
}
```

### Option 3: Manual Copy

Copy `skills/root-cause-debugger/` into `~/.gemini/config/skills/root-cause-debugger/` (global) or `<your-project>/.agents/skills/root-cause-debugger/` (project-local).

---

## How to Use (Prompts for Antigravity / `agy`)

- **Failing test or stack trace:**
  > *"Use `root-cause-debugger` to investigate why `npm test` is failing on the auth refresh test — find the real root cause before editing anything."*
- **Mysterious runtime bug:**
  > *"Use `root-cause-debugger` to track down why saved items disappear after reloading the page."*
- **Regression after a merge:**
  > *"Use `root-cause-debugger` to isolate what broke the build since yesterday and add a regression test."*

---

## Files Included

| File | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core evidence-first debugging workflow and anti-shotgun guardrails |
| [`references/debugging-playbook.md`](./references/debugging-playbook.md) | Bug-class lookup table, symptom-masking anti-patterns, binary-search isolation, and two-strike reset |
| [`resources/debug-report-template.md`](./resources/debug-report-template.md) | Structured root-cause write-up template for complex bugs or PR notes |
