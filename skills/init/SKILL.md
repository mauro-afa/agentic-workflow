---
name: init
description: Audit a project's CLAUDE.md files against the flow contract and fill in what is missing, with the user's confirmation. Use only when the user types /flow:init, or when another flow skill stopped on a missing contract.
argument-hint: "[--check]"
disable-model-invocation: true
---

Make a project ready for `/flow:implement` and `/flow:fix` by getting its `CLAUDE.md` files to carry the contract below. The other skills refuse to start until this passes.

**Usage:**
- `/flow:init` — audit, then draft the missing parts and write them after the user confirms
- `/flow:init --check` — audit only, change nothing

The user has run `/flow:init $ARGUMENTS`.

## The contract

### 1. Root `CLAUDE.md` — a `## Workflow contract` section with these fields

| Field | Required | Meaning |
|---|---|---|
| Specs directory | yes | Where feature specs live, e.g. `docs/features` |
| Read first | yes | Files to read before any feature work (architecture, data model, requirements). `none` is allowed if stated |
| Issue tracker | yes | `owner/repo` whose issues hold specs and defects, or `none` |
| Repos | yes | Table: Folder, Role, Depends on. A single-repo project lists `.` |
| Phases | yes | Ordered phases, each with when it applies and what gates the next one (e.g. contract before backend before client) |
| After implementation | yes | Which project docs to update, and when each one is invalidated |
| Author handle | no | Used in change logs. Default: `git config user.name` |
| Scoping rules | no | Project-specific rules for what is in or out of scope |

### 2. Every repo in the table has its own `CLAUDE.md` with these sections

A single-repo project puts them in the root file as well.

**`## Git workflow`** — all of:
- Base branch and working branch
- How changes land: `direct push`, `PR + auto-merge`, or `PR + manual merge`
- When to push: `immediately` or `only when asked`
- Commit rules: message format, and whether attribution trailers are allowed
- Anything that must never be done (optional)

**`## Test`** — all of:
- Build command and test command
- Coverage expectation, or `none`
- Live or integration checks, and what to do when they cannot run
- Extra checks (lint, dead-code scan, translations), or `none`

**`## Version bump`** — which file moves and the patch/minor/major convention, or `none` with a reason.

**`## Release notes`** — where they are authored and how they are published, or `none` with a reason. The flow never publishes them.

### What counts as missing
A section or field is missing if it is absent, empty, or still holds a `<TODO>` placeholder. `none` passes only when written explicitly, with a reason where one is asked for. Never accept a guess in place of a stated policy.

## Procedure

1. **Locate.** Find the root `CLAUDE.md` and, from its Repos table, every repo's `CLAUDE.md`. If there is no Repos table yet, treat the current directory as a single-repo project.
2. **Audit.** Check every field above. Print a table: file, section, field, status (ok / missing / placeholder).
3. **Stop if `--check`** or if everything passes: report and finish.
4. **Draft.** For each gap, gather evidence you can read without guessing: git remotes and default branch, branch protection via `gh api`, `Makefile`/`package.json`/solution files for build and test commands, existing version files, existing `changelog/` folders. Propose a value for each field and say where it came from.
5. **Ask for what cannot be read.** Push policy, merge mode, attribution rules and anything else that is a decision rather than a fact are asked, never inferred. Use one question per decision.
6. **Write** the confirmed sections into the `CLAUDE.md` files, keeping existing content and ordering. Do not commit; tell the user which files changed.
7. **Re-audit** and report the result. The project is ready when every row is ok.
