---
name: spec
description: Scaffold a new feature spec, or list existing specs and their status. Use only when the user types /flow:spec.
argument-hint: "[feature-name]"
disable-model-invocation: true
---

Scaffold or list feature specs.

**Usage:**
- `/flow:spec <feature-name>` — create a spec file ready to fill in
- `/flow:spec` — list every spec and its status

The user has run `/flow:spec $ARGUMENTS`.

## Step 0 — Find the specs directory

Read the project's root `CLAUDE.md` section `## Workflow contract` and take `Specs directory` from it. If the section or that field is missing or still a `<TODO>` placeholder, stop and tell the user to run `/flow:init`. Do not fall back to a default location.

## No arguments — list

Read every `.md` file in the specs directory except `_template.md`. Take each file's `## Status` value and print a table: file name, status. Stop.

## With a feature name — scaffold

1. Derive the filename: lowercase, spaces to hyphens, `.md`.
2. If the file already exists, say so and stop.
3. If `<specs directory>/_template.md` exists, use it. Otherwise use the built-in template below. Replace `<Feature Name>` with the title-cased name and `YYYY-MM-DD` with today's date; the change-log author is the `Author handle` in the contract, or `git config user.name`.
4. Write the file, then confirm: "Created `<path>`. Fill in Overview, Business rules and Interfaces, then run `/flow:implement <name>`."

Built-in template:

```markdown
# Feature: <Feature Name>

## Status
planned

## GitHub issue
<!-- Optional: #42 or a full issue URL -->

## Overview
<!-- What this does and why it exists -->

## Business rules
<!-- Invariants and constraints the implementation must uphold -->
-

## Scope
<!-- Which repos or components this touches, named as in the Workflow contract -->
-

## Interfaces
<!-- Endpoints, screens, commands or events involved. "No interface changes" is a valid answer -->
-

## Implementation notes
<!-- Filled in after implementation -->

## Change log
- YYYY-MM-DD: Initial spec (<author>)
```
