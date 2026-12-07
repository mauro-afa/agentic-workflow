# agentic-workflow

A Claude Code plugin (`flow`) that runs features and bug fixes through the same phased, spec-first workflow in every project.

The skills own **how the work flows**: spec, understand, confirm, implement, test, document, close the issue. Each project's `CLAUDE.md` owns **what each phase means there**: the git workflow, the test commands, how versions move. The plugin **refuses to start** until those are written down, so the flow never runs on guesses.

## Skills

| Skill | What it does |
|---|---|
| `/flow:init` | Audits the project's `CLAUDE.md` files against the contract, drafts what is missing from what it can read, asks about the rest, and writes after you confirm. `--check` audits only. |
| `/flow:spec [name]` | Scaffolds a feature spec, or lists specs and their status. |
| `/flow:implement <name \| #issue>` | Builds a feature in phases. Waits for your confirmation before any code is written. |
| `/flow:fix <description \| #issue>` | Test-first defect loop: failing test, fix, full suite, then document and close. |

All four run only when you type them.

## Install

```
/plugin marketplace add mauro-afa/agentic-workflow
/plugin install flow@agentic-workflow
```

Then, in a project, run `/flow:init`.

## The contract

`/flow:implement` and `/flow:fix` stop at step 0 if any of this is missing, empty, or still a `<TODO>`. `none` passes only when written explicitly, with a reason where one is asked for.

### Root `CLAUDE.md`: `## Workflow contract`

| Field | Required | Meaning |
|---|---|---|
| Specs directory | yes | Where feature specs live |
| Read first | yes | Files to read before feature work, or `none` |
| Issue tracker | yes | `provider / host / project` for specs and defects, or `none` when specs live only in files |
| Code host | yes | `provider / host` where PRs live; may differ from the tracker |
| Integrations | yes | How each operation is done: a table of operation and method (below) |
| Closing an issue | yes | `commit keyword`, `close issue operation`, or `manual` |
| Repos | yes | Table of Folder, Role, Depends on (a single-repo project lists `.`) |
| Phases | yes | Ordered phases, when each applies, what gates the next |
| After implementation | yes | Which project docs to update, and when |
| Author handle | no | For change logs; defaults to `git config user.name` |
| Scoping rules | no | Project-specific in/out of scope rules |

### Each repo's `CLAUDE.md`

| Section | Must state |
|---|---|
| `## Git workflow` | Base and working branch; how changes land (`direct push`, `PR + auto-merge`, `PR + manual merge`); when to push (`immediately`, `only when asked`); commit message and attribution rules |
| `## Test` | Build and test commands; coverage expectation or `none`; live or integration checks and the fallback when they cannot run; extra checks or `none` |
| `## Version bump` | Which file moves and the patch/minor/major convention, or `none` with a reason |
| `## Release notes` | Where they are authored and how they are published, or `none` with a reason |

Examples to copy from are in [`examples/`](examples/).

## Integrations: CLI, MCP or manual, per operation

Every operation the flow performs on a tracker or code host is mapped to a method, in the root `## Workflow contract` and optionally overridden per repo. Nothing is hard-wired to GitHub.

| Operation | Used for |
|---|---|
| `read issue` | Title, body and labels of issue N |
| `mark in progress` | Label or status when work starts |
| `comment on issue` | Summary when closing |
| `close issue` | Closing after the last PR merges |
| `open PR` / `update PR` | Opening a PR, rewriting an open one |
| `enable auto-merge` | Only where a repo lands by `PR + auto-merge` |

Each method is one of:

- `cli: <command>`: any command, with placeholders `<n>`, `<tracker>`, `<title>`, `<body>`, `<body-file>`, `<comment>`, `<label>`, `<base>`, `<head>`
- `mcp: <server>` or `mcp: <server>/<tool>`: any MCP server; with only a server named, the flow finds the matching tool
- `manual`: the flow tells you exactly what to do and waits
- `n/a`: with a reason

Mix them as you like. Issues through an MCP server and PRs through a CLI works, and so does a repo that overrides one row with its own `### Integrations` list under `## Git workflow`.

```markdown
**Integrations**

| Operation | Method | Notes |
|---|---|---|
| read issue | `cli: gh issue view <n> --repo <tracker> --json title,body,labels,type` | |
| mark in progress | `cli: gh issue edit <n> --repo <tracker> --add-label in-progress` | |
| comment on issue | `cli: gh issue comment <n> --repo <tracker> --body <comment>` | |
| close issue | `cli: gh issue close <n> --repo <tracker> --comment <comment>` | |
| open PR | `cli: gh pr create --base <base> --head <head> --title <title> --body <body>` | |
| update PR | `cli: gh pr edit <n> --title <title> --body-file <body-file>` | |
| enable auto-merge | `cli: gh pr merge <head> --auto --merge` | |
```

```markdown
**Integrations** (Jira issues through an MCP server, Bitbucket PRs by hand)

| Operation | Method | Notes |
|---|---|---|
| read issue | `mcp: atlassian` | |
| mark in progress | `mcp: atlassian` | transition to "In Progress" |
| comment on issue | `mcp: atlassian` | |
| close issue | `mcp: atlassian` | transition to "Done" |
| open PR | `manual` | open in Bitbucket and paste the link |
| update PR | `manual` | |
| enable auto-merge | `n/a` | repos here merge by hand |
```

### What `/flow:init` does about it

- It resolves every operation each repo needs. Anything unmapped it **asks you about**, one question per decision. It offers what it detected (CLIs on `PATH`, MCP servers present in the session) as suggestions, plus "give me a command", "name a server" and "manual". It never picks one for you.
- It then verifies the connections, read-only: the host of each repo's git remotes matches the declared `Code host`; a `cli:` executable exists and can read the tracker; an `mcp:` server's tools are present (and if not, it says what to enable or authorise); write operations are checked for existence and never run. It never creates, comments on, closes or merges anything, and never asks for tokens or codes.
- With tracker `none`, specs live as files and `#issue` arguments are refused; `init` checks the specs directory exists, is tracked by git and is writable.

| Setup | Status |
|---|---|
| GitHub and GitHub Enterprise through `gh` | The example above; for Enterprise, name the host in `<tracker>` and authenticate `gh` for it |
| Anything else through an MCP server or CLI you name | Supported by design; **not yet exercised** against Bitbucket, Jira, GitLab or Linear |
| `manual` for any row | Always works; the flow pauses at that step |

## Rules the skills always follow

- Nothing is written before you confirm the file list.
- Release notes are authored, never published, from a feature or fix run.
- Push, merge and attribution behaviour comes from the repo's `## Git workflow`, never from a default.
- A live or integration check that could not run is reported as not run.
- A defect investigation may end in "there is no code defect", and the loop stops there.

## Not included

Coding-style rules (comment length, logging, error handling) are not part of this plugin; they stay in each project's `.claude/rules/` or `CLAUDE.md`, since they differ between teams.
