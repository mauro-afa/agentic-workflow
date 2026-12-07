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
| Issue tracker | yes | `owner/repo` for specs and defects, or `none` |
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

## Rules the skills always follow

- Nothing is written before you confirm the file list.
- Release notes are authored, never published, from a feature or fix run.
- Push, merge and attribution behaviour comes from the repo's `## Git workflow`, never from a default.
- A live or integration check that could not run is reported as not run.
- A defect investigation may end in "there is no code defect", and the loop stops there.

## Not included

Coding-style rules (comment length, logging, error handling) are not part of this plugin; they stay in each project's `.claude/rules/` or `CLAUDE.md`, since they differ between teams.
