---
name: init
description: Audit a project's CLAUDE.md files against the flow contract, ask how each tracker and PR operation is done (CLI, MCP server or manually), verify those connections, and fill in what is missing with the user's confirmation. Use only when the user types /flow:init, or when another flow skill stopped on a missing contract.
argument-hint: "[--check]"
disable-model-invocation: true
---

Make a project ready for `/flow:implement` and `/flow:fix` by getting its `CLAUDE.md` files to carry the contract below. The other skills refuse to start until this passes.

**Usage:**
- `/flow:init` — audit, ask about what is missing, write after the user confirms
- `/flow:init --check` — audit and verify connections only, change nothing

The user has run `/flow:init $ARGUMENTS`.

## The contract

### 1. Root `CLAUDE.md` — a `## Workflow contract` section with these fields

| Field | Required | Meaning |
|---|---|---|
| Specs directory | yes | Where feature specs live, e.g. `docs/features` |
| Read first | yes | Files to read before any feature work. `none` is allowed if stated |
| Issue tracker | yes | `provider / host / project`, e.g. `github / github.com / acme/app`, `github / git.acme.com / platform/app`, `jira / acme.atlassian.net / APP`, `bitbucket / bitbucket.org / acme/app`; or `none` when specs live only in files |
| Code host | yes | `provider / host` where PRs live. May differ from the tracker |
| Integrations | yes | The operations table below |
| Closing an issue | yes | `commit keyword` (give the exact form), `close issue operation` (use the Integrations row), or `manual`. `none` when there is no tracker |
| Repos | yes | Table: Folder, Role, Depends on. A single-repo project lists `.` |
| Phases | yes | Ordered phases, each with when it applies and what gates the next one |
| After implementation | yes | Which project docs to update, and when each is invalidated |
| Author handle | no | Used in change logs. Default: `git config user.name` |
| Scoping rules | no | Project-specific rules for what is in or out of scope |

### 2. Integrations: how each operation is done

A table of operation, method, notes. The method is **one of**:

- `cli: <command>`: a shell command. Placeholders the flow fills in: `<n>` issue number, `<tracker>` the tracker's `host/project`, `<title>`, `<body>`, `<body-file>`, `<comment>`, `<label>`, `<base>`, `<head>`. Any CLI works (`gh`, `glab`, `jira`, `bb`, a script of your own).
- `mcp: <server>` or `mcp: <server>/<tool>`: an MCP server, optionally one named tool. If only the server is given, the flow finds the matching tool by its description and asks when more than one fits.
- `manual`: the flow stops at that step, tells the user exactly what to do, and waits for them to say it is done.
- `n/a`: the operation does not apply here, with the reason in the notes.

Operations the flow uses:

| Operation | Used for | Needed when |
|---|---|---|
| `read issue` | Title, body, labels or type of issue N | tracker is not `none` |
| `mark in progress` | Label or status when work starts | tracker is not `none` |
| `comment on issue` | Summary when closing | tracker is not `none` |
| `close issue` | Closing after the last PR merges | tracker is not `none` and closing is `close issue operation` |
| `open PR` | Opening a PR from the working branch | any repo that lands by PR |
| `update PR` | Rewriting title and body of an open PR | any repo that lands by PR |
| `enable auto-merge` | Turning on auto-merge | any repo that lands by `PR + auto-merge` |

Methods are mixed freely: issues through an MCP server and PRs through a CLI is fine. The root table is the default for every repo. **A repo overrides any row** with an `### Integrations` list under its own `## Git workflow`, in the same syntax (for example one repo hosted somewhere else).

### 3. Every repo in the table has its own `CLAUDE.md` with these sections

A single-repo project puts them in the root file as well.

**`## Git workflow`** — all of:
- Base branch and working branch
- How changes land: `direct push`, `PR + auto-merge`, or `PR + manual merge`
- When to push: `immediately` or `only when asked`
- Commit rules: message format, and whether attribution trailers are allowed
- Integration overrides (optional)
- Anything that must never be done (optional)

**`## Test`** — all of:
- Build command and test command
- Coverage expectation, or `none`
- Live or integration checks, and what to do when they cannot run
- Extra checks (lint, dead-code scan, translations), or `none`

**`## Version bump`** — which file moves and the patch/minor/major convention, or `none` with a reason.

**`## Release notes`** — where they are authored and how they are published, or `none` with a reason. The flow never publishes them.

### What counts as missing
A section, field or operation is missing if it is absent, empty, or still holds a `<TODO>` placeholder. `none`, `n/a` and `manual` pass only when written explicitly, with a reason where one is asked for. Never accept a guess in place of a stated policy.

## Procedure

1. **Locate.** Find the root `CLAUDE.md` and, from its Repos table, every repo's `CLAUDE.md`. If there is no Repos table yet, treat the current directory as a single-repo project.
2. **Audit.** Check every field above. For each repo, work out which operations are needed (see the table) and whether each resolves to a method, from the repo's override or else the root. Print a table: file, item, status (ok / missing / placeholder).
3. **Verify connections** (below), whether or not the audit passed. Add each result to the table.
4. **Stop if `--check`** or if everything passes: report and finish.
5. **Gather evidence** for each gap without guessing: git remotes and default branch, branch protection via the host's CLI, `Makefile`/`package.json`/solution files for build and test commands, version files, `changelog/` folders, CLIs on `PATH` (`gh`, `glab`, `jira`, `bb`, `acli`), and MCP servers whose tools are present in this session (look for names such as github, gitlab, bitbucket, atlassian, jira, linear). Say where each proposal came from.
6. **Ask.** One question per decision, never inferred:
   - **For each unmapped operation (or one question for a group that share a method):** offer what was detected as options, plus "give me a command", "name an MCP server" and "manual". A detected CLI or server is a suggestion, not a choice made for the user.
   - Push policy, merge mode, attribution rules, closing mechanism and anything else that is a decision rather than a fact.
7. **Write** the confirmed sections into the `CLAUDE.md` files, keeping existing content and ordering. Do not commit; tell the user which files changed.
8. **Re-audit** (contract and connections) and report. The project is ready when every row is ok.

## Verify connections

Every check is read-only: no issue, comment, label or PR is created, changed or closed. If something fails, say exactly what to install, enable or authenticate, and stop; never ask for tokens, passwords or authorisation codes. Offer `manual` or another method as the alternative.

1. **Local specs mode.** Tracker `none`: the specs directory exists, is tracked by git and is writable. Skip the tracker operations and say that `#issue` arguments will be refused.
2. **Hosts match.** For each repo, `git remote -v`'s host matches `Code host`. A mismatch (an Enterprise or Data Center remote against a cloud host) is a failure, since the commands would target the wrong server.
3. **`cli:` methods.** The command's executable is on `PATH`. For `read issue`, run the command against the lowest-numbered open issue, or list one issue, as a probe of authentication and access for that host. For every write operation (`mark in progress`, `comment on issue`, `close issue`, `open PR`, `update PR`, `enable auto-merge`) check the executable and that the subcommand exists (for example `--help`); do not run it.
4. **`mcp:` methods.** The server's tools are present in this session; deferred tools count as present once found. With only a server named, confirm a tool exists for each operation it is used for. For `read issue`, make one read call. For write operations, confirm the tool exists and do not call it. If the server is absent or needs sign-in, report it as unavailable and tell the user to add or enable it, authorise it in their settings, and restart.
5. **`manual`.** Always ok. Note that the flow will pause at that step.
6. **Markers.** If `mark in progress` is a label, confirm the label exists, read-only, and report if it does not.
7. **Other providers.** Do not assume GitHub's behaviour, such as cross-repository closing keywords, applies elsewhere; `Closing an issue` must say how closing works for this tracker.

Report each check as ok, failed (with the fix) or skipped (with why).
