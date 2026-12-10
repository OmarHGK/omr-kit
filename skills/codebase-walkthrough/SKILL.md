---
name: codebase-walkthrough
description: >-
  Map an unfamiliar repository quickly with a verified architecture overview,
  entry points, end-to-end data flow, key conventions, and exact pointers on
  where to make edits. Use this skill when the user wants to understand a new
  codebase, trace how a feature works across files, onboard onto a repo, or
  find where to add or change functionality before coding.
---

# Codebase Walkthrough

Turn an unfamiliar repository into a clear, verified mental model in minutes—
showing **how it fits together**, **how data flows**, and **where to make
edits**, without dumping raw file lists or guessing from folder names.

## Hard Rules

1. **Read-Only Investigation:** Do **not** modify repository files while
   running this skill (unless the user explicitly asks you to save the
   walkthrough to a Markdown file).
2. **Verified Evidence Only:** Never infer behavior from file names alone.
   Inspect manifests, entry points, routes, and core modules before making
   claims, and cite exact file paths (and symbols/line ranges when helpful).
3. **Signal Over File Dumps:** Never output an unfiltered directory tree of
   dozens of files. Highlight the 5–12 high-leverage files that carry 80% of
   the architecture.

## Step 1: Identify Mode & Focus

Detect what the user needs from their prompt (default to **Quick Repo
Orientation** if they simply ask to explain or onboard onto the repo):

- **Mode A — Quick Repo Orientation:** Stack, architecture diagram, entry
  points, core modules, and how to run/test locally.
- **Mode B — End-to-End Flow Trace:** Follow one specific user action, API
  endpoint, CLI command, or data pipeline from entry to output.
- **Mode C — Edit-Ready Map ("Where Do I Change X?"):** Pinpoint the exact
  files, local conventions, and tests to touch for an upcoming change.

## Step 2: Recon in Order (High-Signal First)

Read [walkthrough-playbook.md](./references/walkthrough-playbook.md) for
exploration order by stack and diagramming rules.

Scan the codebase systematically—outside-in, top-down:
1. **Top-level layout & manifests:** Inspect root directory, `README.md`,
   `package.json` / `pyproject.toml` / `Cargo.toml` / `go.mod` / `Makefile` /
   Dockerfiles to identify runtime, frameworks, scripts, and test commands.
2. **Entry points & routing:** Find where execution begins (`main.*`,
   `index.*`, `app.*`, CLI parser, route definitions, or exported public API).
3. **Core domain & data layer:** Trace state management, database schemas or
   models, external service clients, and configuration/env boundaries.
4. **Conventions & hazards:** Note naming patterns, shared utilities, auth
   middleware, or non-obvious coupling/gotchas that trip up newcomers.

## Step 3: Deliver a Structured Architecture Brief

Read [architecture-brief-template.md](./resources/architecture-brief-template.md)
and adapt it cleanly to the selected mode:

- Include a concise **ASCII or Mermaid architecture/flow diagram** showing
  major layers and direction of data flow.
- Keep **Key Entry Points & Core Files** tight—1 line per file explaining its
  exact responsibility.
- Include verified **Local Run / Build / Test Commands** (only commands found
  in real manifests/scripts).
- In **Mode C**, end with a crisp **"Where to Edit"** table mapping each part
  of the requested task to exact files and conventions to match.

## Step 4: Validate & Handoff

Before finishing, verify:

- [ ] Every cited file path, symbol, and command was directly observed in the
      repo.
- [ ] No source files were modified during exploration.
- [ ] Architecture diagram and data flow are clear and free of filler.
- [ ] The user knows exact next steps (e.g., trace a deeper flow, spec a
      feature with `project-spec-planner`, or debug an issue with
      `root-cause-debugger`).

Deliver the walkthrough in chat (or save to the user's chosen Markdown path if
requested) and ask which flow or module they want to inspect deeper next.
