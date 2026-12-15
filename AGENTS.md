# Agent guidance

This repo holds Edgegap's public OpenAPI specifications:

- `edgegap-openapi.yaml` — v1, v2 and v3 APIs merged into one OpenAPI 3.1.1
  spec (v2 paths carry the `/v2` prefix, all on `https://api.edgegap.com`)
- `edgegap-v1-openapi.yaml` — v1 API (OpenAPI 3.0)
- `edgegap-v2-openapi.yaml` — v2 API (OpenAPI 3.0)

The specs are maintained by hand. Keep edits minimal and preserve the existing
formatting (2-space indentation, `>-` folded descriptions, field order).

## Rules for every change to a spec

1. **Bump `info.version`** in every spec file you change, to today's date in
   `YYYY.MM.DD` format (e.g. `2026.11.23`). It's at the top of the file under
   `info:`. Only bump the files you actually changed.
2. **Match the real API.** The specs document what the API actually accepts
   and returns. Don't document fields, constraints or pagination the API doesn't
   have. If you're unsure how the API behaves, ask before changing the spec.
3. **Keep the specs consistent** for concepts they share. For example,
   environment variables use `is_hidden` (not `is_secret`) everywhere. Make a
   change to v1 or v2 in `edgegap-openapi.yaml` too, and write nullable fields
   there the 3.1 way (`type: [string, 'null']`, not `nullable: true`).
4. **Check the whole file** for other copies of what you're changing. The same
   schema is often defined inline in a path and again under
   `components/schemas`.

## Checks

Every PR to `main` must pass these required checks (enforced by a ruleset,
`main` can't be pushed to directly):

- `Validate edgegap-v1-openapi.yaml` / `Validate edgegap-v2-openapi.yaml` —
  validates each spec in Swagger Editor
  (`.github/workflows/validate-openapi.yml`).
- `Check spec version bump` — fails if a spec changed without its
  `info.version` being set to today's date
  (`.github/workflows/check-version-bump.yml`).

Run the version check locally before opening a PR:

```sh
bash .github/scripts/check-version-bump.sh origin/main
```
