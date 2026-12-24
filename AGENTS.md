# AGENTS.md — DP-1 Protocol Specification

Guidelines for coding agents working on the DP-1 protocol specification (`core/`, `extensions/`, schemas, and CI workflows).

## Engineering principles

Follow [Canon's engineering principles](https://github.com/feral-file/canon/blob/main/reference/engineering-principles.md) (the 5-step algorithm: question requirements, delete, simplify, shorten the cycle, automate last) and Canon's Error Correction Culture: PRs have no named approver or merge gate; safety comes from checks, harnesses, and fast correction.

## File organization

- Core specifications: `core/v{version}/spec.md`
- JSON Schemas: `core/v{version}/schemas/*.json`
- Extensions: `extensions/{extension-name}/` (schemas at `extensions/{name}/schema.json`)
- Version folders use semantic versioning (`v{major}.{minor}.{patch}`); schema files live in `schemas/` or end with `schema.json`.

## Validation

Run the same checks as `.github/workflows/lint.yaml` (config in `.markdownlint.json`):

```bash
# Markdown
npx markdownlint '**/*.md' --ignore node_modules

# JSON syntax
for json in $(find . -name "*.json" -not -path "./node_modules/*"); do
  jq empty "$json" || exit 1
done

# JSON Schema compilation
find . -type f \( -path "*/schemas/*.json" -o -name "*schema.json" \) -not -path "./node_modules/*" | while read schema; do
  ajv compile -s "$schema" --spec=draft2020 -c ajv-formats
done
```

For workflow changes in `.github/workflows/lint.yaml`, optionally test locally with `act push --container-architecture linux/amd64`.
