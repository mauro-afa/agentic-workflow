---
name: implement
description: Build a feature from its spec in phases (understand, confirm, implement, test, document), across every repo the project's contract lists. Use only when the user types /flow:implement.
argument-hint: "<feature-name | #issue>"
disable-model-invocation: true
---

Implement a feature spec in phases. The phases and their gates are fixed here; what each one means in a given repo (git flow, tests, versioning) comes from that repo's `CLAUDE.md`.

**Usage:**
- `/flow:implement <feature-name>` — spec from `<specs directory>/<feature-name>.md`
- `/flow:implement #<N>` or `/flow:implement <N>` — spec from issue N in the project's issue tracker

The user has run `/flow:implement $ARGUMENTS`. If `$ARGUMENTS` is empty, show the usage and stop.

## Step 0 — Check the contract, then read the project

Read the root `CLAUDE.md` section `## Workflow contract` and each listed repo's `CLAUDE.md`. **Stop before doing anything else** if any item is missing, empty or a `<TODO>` placeholder:

- Root: Specs directory, Read first, Issue tracker, Repos, Phases, After implementation.
- Every repo in scope: `## Git workflow` (base and working branch, how changes land, when to push, commit rules), `## Test`, `## Version bump`, `## Release notes`.

Print what is missing as a table and tell the user to run `/flow:init`. Never fill a gap by guessing, and never fall back to a default for a policy such as pushing or merging.

When the contract passes, read every file under `Read first` in parallel, even if the project feels familiar. Those files are the source of truth.

## Step 1 — Locate the spec

A bare number or `#number` is an issue; anything else is a feature name.

**Issue path.** `gh issue view <n> --repo <issue tracker> --json title,body,labels,type`. The title is the feature name and the body is the spec. If the issue is typed or labelled as a bug, say `/flow:fix` is probably the right tool and confirm before continuing. Record `#<n>` for the document phase and add the `in-progress` label (create it if it does not exist; if that still fails, log it and continue). If the issue cannot be read, stop and report the error.

**File path.** `<specs directory>/<feature-name>.md` in lowercase with hyphens. If it is missing, suggest `/flow:spec <name>`. Stop if Overview, Business rules or Interfaces is empty or placeholder-only, or if Status is already `implemented`, and name the sections that need filling. Set `## Status` to `in-progress`.

## Step 2 — Validate the spec

For both paths: there is a clear description, at least one business rule, and at least one interface or interaction. If not, summarise what is unclear and ask the user to fill the gap.

## Step 3 — Scope

Using the contract's Repos and Phases, state which phases and repos this feature touches and in what order. A repo that depends on another waits for it only when the feature actually needs the upstream change (a new or changed interface); do not drag a repo in just because a neighbour changed. Apply any `Scoping rules` from the contract.

## Step 4 — Phase 1: Understand

Read the spec in full, then the code in every repo in scope: the layers it will cross, the tests around them, and adjacent features it could affect. Match each repo's conventions as its `CLAUDE.md` states them. Summarise what is needed at each layer, every file or area to be touched, and any gap in the spec. Ask the clarifying questions now. **Do not continue until the user answers.**

## Step 5 — Phase 2: Locate and confirm

List exactly which files or areas change, per repo, and why. **Wait for explicit confirmation before writing any code.**

## Step 6 — Phase 3 and 4: Implement and test, repo by repo

Implement directly in this session, in dependency order. If a repo gates another, finish it, run its checks, land it as its `## Git workflow` says, and wait for it to land before starting the dependent one.

For each repo, before moving on:
1. Read enough of its code to match its conventions; deepen the Step 4 list as you learn more.
2. Implement.
3. Run its `## Test` section: build, tests, extra checks. Add tests for new behaviour, covering the success path, each error case and permission checks, to the coverage the repo states. If a live or integration check cannot run here, say so explicitly rather than implying it passed.
4. Apply its `## Version bump` and author release notes per `## Release notes`. **Author them; never publish them.** Publishing announces a version nobody has yet, is hard to undo, and belongs to the user at release time.
5. Follow its `## Git workflow` exactly for committing, pushing and opening a PR, including when to push. Never add attribution that its commit rules forbid.

If more than one client implements the same rule, compare any number, sign, ordering or flag a user could expect to match across them before the document phase, and flag any quiet disagreement.

## Step 7 — Phase 5: Document

**Feature spec.** Set `## Status` to `implemented`, fill `## Implementation notes` (key files, patterns, non-obvious decisions), and append a dated `## Change log` entry with the author handle from the contract (or `git config user.name`).

**Project docs.** Update every file named under `After implementation` that this feature invalidated. Leave the rest alone. A stale doc is worse than none.

**Issue.** If there was one, it must end this phase closed, or set to close when the last PR merges, and never left open with `in-progress` on it.
- A closing keyword in a **PR body** does not close an issue in a different repository.
- A closing keyword in a **commit message** does, in the full-URL form `Closes https://github.com/<owner>/<repo>/issues/<n>`, once that commit reaches its repo's default branch. A bare `#<n>` resolves inside the commit's own repo.
- Put `Closes <full URL>` in the commit of the repo that lands last. Earlier repos use `Refs <full URL>` so the issue stays open while later work is outstanding. PR bodies carry `Refs` only, never a closing keyword.
- If the last repo merges manually, the issue closes only when the user merges it. Say so in the final report, and verify later with `gh issue view <n> --repo <issue tracker> --json state` if the user says it merged.

Before finishing, run `gh issue view <n> --repo <issue tracker> --json state,labels`. If it is still open and every PR has merged, close it with a comment summarising what shipped and any behaviour worth reviewing. Remove the `in-progress` label however it closed; if that fails, log it and go on.

When the input was an issue, create `<specs directory>/<derived-name>.md` at the end with Status `implemented`, the issue body as the Overview, and the notes and change log filled in, so the local record matches the file workflow.

End with a short summary of what changed and a tree of every file modified, created or deleted, by repo.
