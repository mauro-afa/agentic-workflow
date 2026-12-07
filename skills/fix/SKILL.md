---
name: fix
description: Diagnose and fix a defect with a test-first red-green loop (understand, locate, failing test, fix, verify), then document and close. Use only when the user types /flow:fix.
argument-hint: "<description | #issue>"
disable-model-invocation: true
---

Fix a defect test-first. This is `/flow:implement`'s sibling for bugs: the same contract, documentation and versioning discipline, but the middle is a failing test that proves the bug and later proves the fix.

**Usage:**
- `/flow:fix <plaintext description>` — symptoms, steps to reproduce, when it started
- `/flow:fix #<N>` or `/flow:fix <N>` — defect from issue N in the project's issue tracker

The user has run `/flow:fix $ARGUMENTS`. If `$ARGUMENTS` is empty, show the usage and stop.

## Step 0 — Check the contract, then read the project

Same gate as `/flow:implement`. Read the root `CLAUDE.md` section `## Workflow contract` and each repo's `CLAUDE.md`. Stop if any of these is missing, empty or a `<TODO>` placeholder, list the gaps in a table, and tell the user to run `/flow:init`:

- Root: Specs directory, Read first, Issue tracker, Code host, Integrations, Closing an issue, Repos, Phases, After implementation.
- Every repo in scope: `## Git workflow`, `## Test`, `## Version bump`, `## Release notes`, and a method for every integration operation that repo needs (its own override, else the root table).

When it passes, read every file under `Read first` in parallel.

## Step 1 — Gather the defect

A bare number or `#number` is an issue; anything else is the description, used verbatim.

**Issue path.** Needs a tracker other than `none`. Run the `read issue` operation by its mapped method (`cli:`, `mcp:` or `manual`). Title and body are the description. If the issue is not typed or labelled as a bug, proceed but tell the user about the mismatch. Mark it in progress with the `mark in progress` operation; if that fails, log and continue. If the issue cannot be read, stop and report.

**Plaintext path.** No issue to label. The write-up happens in the final phase.

## Step 2 — Scope

Most defects live in exactly one repo. Treat it as multi-repo only if the investigation finds the same bug duplicated, or the shared interface itself is wrong. Do not assume a contract or interface change by default: usually the interface is right and the implementation is wrong. Apply the contract's `Scoping rules`.

## Phase 1 — Understand

Make sure you know the observed behaviour, the expected behaviour, and the reproduction conditions (how often, under what state, since when). Ask the user about anything missing with narrow, concrete questions. Do not guess: a wrong assumption wastes the whole loop. Continue only when the defect is unambiguous.

## Phase 2 — Locate and confirm

Find where the defect lives in code you have actually read, not in what a doc says the code does. If several root causes are plausible, narrow them with evidence (data, logs, a concrete example) instead of committing to the first one that fits. A hypothesis that could explain the symptom is not one that has been confirmed.

**"There is no code defect" is a valid outcome.** If the cause is bad data, configuration or expected behaviour, say so plainly and stop; that is a data fix, a product decision or an explanation, not a test-driven loop.

With a confirmed root cause, state the exact files and functions that are wrong and why, then **wait for explicit confirmation before writing any test or code.**

## Phase 3 — Red, green, verify

In each repo in scope:

1. Write tests that encode the correct behaviour, following that repo's test conventions.
2. Run them and confirm they fail before touching the fix. A test that passes against unfixed code does not capture the defect: revise it, or if nothing makes it fail, stop and report that the diagnosis may be wrong.
3. Apply the smallest change that makes them pass. No unrelated refactoring and no speculative abstraction; a fix is not a cleanup.
4. Re-run the new tests: green.
5. Run the repo's full `## Test` section to catch regressions. If the fix breaks something else, its scope is probably wrong.
6. If the new test still fails, go back to step 1 and question both the test and the diagnosis. Loop until genuinely green, never until the test is weakened enough to pass.

Where more than one repo is in scope, run the loop in each; neither blocks the other. If more than one client implements the same rule, compare any number, sign, ordering or flag a user could expect to match across them and flag any quiet disagreement before documenting.

Apply each repo's `## Version bump` and author release notes per `## Release notes`. **Author them; never publish them.** Follow its `## Git workflow` exactly for committing, pushing and landing, using the `open PR`, `update PR` and `enable auto-merge` operations by their mapped methods; for `manual`, tell the user what to do and wait.

## Phase 4 — Document and close

- **Feature doc.** If the fixed area has a spec under the specs directory, append a dated `## Change log` entry: what was wrong, the root cause, what changed, and the author handle. Do not create a new spec for a defect. If no single spec fits, skip this.
- **Project docs.** Update anything under `After implementation` that the fix invalidated.
- **Issue.** Same mechanics as `/flow:implement`: close it the way the contract's `Closing an issue` says (commit keyword in the commit of the repo that lands last, with references-only earlier; the `close issue` operation; or manual), never assume a mechanism the contract does not state, and note that a closing keyword in a PR body does nothing across repositories. Before finishing, read the issue back with the `read issue` operation. If it is open with every PR merged, close it with a comment giving the root cause and fix, and clear the in-progress marker however it closed. Never report an issue closed without reading it back.
- **Plaintext path.** There is no issue, so confirm with the user that the reported symptom is gone, restating what changed in plain terms.

End with a short summary and a tree of every file modified, created or deleted, by repo.
