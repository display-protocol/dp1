# Profile fixtures

Documents for [`../../schemas/profile.json`](../../schemas/profile.json), described in [`../../profile.md`](../../profile.md).

| Location | Contract |
|:---------|:---------|
| `*.json` here | A profile that **MUST** validate. |
| `rejected/*.json` | A profile that **MUST** be refused; each changes one thing relative to `self-signed-profile.json` and is named after it. |

The signatures are placeholders: the fixtures exercise the schema, not signature verification. Nothing here is normative.
