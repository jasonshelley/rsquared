# The estate

> Status: draft. Nothing here is accepted yet. This folder stands in for an
> estate repository until one is needed.

The estate's truths: **Rules** every project must follow, and
**Infrastructure** contracts every project can rely on. Both are owned by the
estate owner. Requirements live in each project's own repository, under
`docs/truths/`.

| Kind | Folder | ID prefix |
|---|---|---|
| Rules | [rules/](rules/) | `RULE-` |
| Infrastructure | [infrastructure/](infrastructure/) | `INFRA-` |

## Rules

| ID | Title | Status |
|---|---|---|
| [RULE-TEST-001](rules/RULE-TEST-001.md) | Every device can be tested over USB | Draft |

## Infrastructure

| ID | Title | Status |
|---|---|---|
| [INFRA-BENCH-001](infrastructure/INFRA-BENCH-001.md) | The USB test bench (tools in [bench/](bench/)) | Draft |

## Candidate rules not yet drafted

Seen in the GPS logger pilot, to discuss:

- No secrets in source code.
- Dependencies are pinned to exact versions.
- Times are stored in UTC and shown in local time (Sydney).
- Releases are signed, and a device installs only signed updates.
