# Example: root CLAUDE.md for a two-repo project (api + web)

## Workflow contract

- **Specs directory:** `docs/features`
- **Read first:** `docs/specs/architecture.md`, `docs/specs/data-model.md`
- **Issue tracker:** `github / github.com / acme/product`
- **Code host:** `github / github.com`
- **Closing an issue:** `commit keyword`: `Closes https://github.com/acme/product/issues/<n>` in the commit of the last repo to land
- **Author handle:** `@jane`

**Integrations** (defaults for every repo; a repo can override a row)

| Operation | Method | Notes |
|---|---|---|
| read issue | `cli: gh issue view <n> --repo <tracker> --json title,body,labels,type` | |
| mark in progress | `cli: gh issue edit <n> --repo <tracker> --add-label in-progress` | |
| comment on issue | `cli: gh issue comment <n> --repo <tracker> --body <comment>` | |
| close issue | `cli: gh issue close <n> --repo <tracker> --comment <comment>` | only if closing is `close issue operation` |
| open PR | `cli: gh pr create --base <base> --head <head> --title <title> --body <body>` | |
| update PR | `cli: gh pr edit <n> --title <title> --body-file <body-file>` | |
| enable auto-merge | `cli: gh pr merge <head> --auto --merge` | |

**Repos**

| Folder | Role | Depends on |
|---|---|---|
| `api/` | REST API server | none |
| `web/` | Browser client | `api/`, only when the feature adds or changes an endpoint |

**Phases**

1. **API**: endpoint contract in `api/openapi.yaml`, then handlers and storage. Must merge before the web phase starts.
2. **Web**: screens and client code, built against the merged contract.

A feature with no endpoint change skips phase 1.

**After implementation**

- `docs/specs/architecture.md` when a new component or pattern appears
- `docs/specs/data-model.md` when a table, column or enum changes

**Scoping rules**

- `web/` changes only for features a user can see in the browser.
