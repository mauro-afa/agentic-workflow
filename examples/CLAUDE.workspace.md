# Example: root CLAUDE.md for a two-repo project (api + web)

## Workflow contract

- **Specs directory:** `docs/features`
- **Read first:** `docs/specs/architecture.md`, `docs/specs/data-model.md`
- **Issue tracker:** `acme/product`
- **Author handle:** `@jane`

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
