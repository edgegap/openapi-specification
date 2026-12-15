# Agent guidance

This repo holds Edgegap's public OpenAPI specification:

- `edgegap-openapi.yaml` — the v1, v2 and v3 APIs in one OpenAPI 3.1.1 spec,
  served from `https://api.edgegap.com` (v1 paths start with `/v1`, v2 with
  `/v2`, v3 with `/v3`)

The spec is maintained by hand. Keep edits minimal and preserve the existing
formatting (2-space indentation, `>-` folded descriptions, field order).

## Rules for every change to the spec

1. **Bump `info.version`** to today's date in `YYYY.MM.DD` format
   (e.g. `2026.11.23`). It's at the top of the file under `info:`.
2. **Match the real API.** The spec documents what the API actually accepts
   and returns. Don't document fields, constraints or pagination the API doesn't
   have. If you're unsure how the API behaves, ask before changing the spec.
3. **Keep the API versions consistent** for concepts they share. For example,
   environment variables use `is_hidden` (not `is_secret`) in v1 and v2.
4. **Write OpenAPI 3.1.** Nullable fields are `type: [string, 'null']`, not
   `nullable: true`.
5. **Check the whole file** for other copies of what you're changing. The same
   schema is often defined inline in a path and again under
   `components/schemas`.

## Checks

Every PR to `main` must pass these required checks (enforced by a ruleset,
`main` can't be pushed to directly):

- `Validate edgegap-openapi.yaml` — validates the spec as OpenAPI 3.1 with
  `openapi-spec-validator` (`.github/workflows/validate-openapi.yml`).
- `Check spec version bump` — fails if the spec changed without its
  `info.version` being set to today's date
  (`.github/workflows/check-version-bump.yml`).

Run both locally before opening a PR:

```sh
pip install openapi-spec-validator==0.9.0
python -m openapi_spec_validator edgegap-openapi.yaml
bash .github/scripts/check-version-bump.sh origin/main
```
