# Example: a repo's CLAUDE.md (api/)

## Git workflow

- **Base branch:** `main` (production). **Working branch:** `develop`.
- **How changes land:** PR + auto-merge.
- **When to push:** immediately after the checks pass; do not wait for review.
- **Commit rules:** `type: summary` messages (`feat`, `fix`, `docs`, `chore`). No AI attribution trailers.
- Never commit to `main` or use `git add -A`.

### Integrations

Overrides the root table for this repo only (optional):

| Operation | Method | Notes |
|---|---|---|
| enable auto-merge | `n/a` | this repo is merged by hand |

## Test

- **Build:** `make build`. **Test:** `make test`.
- **Coverage:** at least 80% on changed code.
- **Live checks:** `make e2e` against a local database. If no database is available, run `make e2e-compile` and report that live verification was not done.
- **Extra checks:** `make lint`.

## Version bump

`VERSION`: patch for fixes and copy, minor for new behaviour, major for a breaking change.

## Release notes

Authored as `changelog/<version>.json` in the same PR. Published by `make changelog-publish` at release time, never from a feature or fix.
