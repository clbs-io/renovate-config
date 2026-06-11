# renovate-config

Shared Renovate presets for the clbs-io GitHub organization.

## Usage

Every repo's `renovate.json` extends `:base` **plus** the tech preset(s)
matching its contents (explicit layering — nothing is implied):

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "local>clbs-io/renovate-config:base",
    "local>clbs-io/renovate-config:go"
  ]
}
```

Order matters: later presets override earlier ones.

## Presets

| Preset | For | Automerge policy |
|---|---|---|
| `base` | every repo | none (org policy only: timezone, semantic commits, labels, 1-day soak, no rate limits, `rebaseWhen=automerging`, docker `timestamp-optional`, …) |
| `go` | anything with `go.mod` | minor+patch for gomod; deny-list: grpc pin, go toolchain directives, golang image |
| `helm` | anything with `Chart.yaml` | none; allow-list vetted charts per repo |

## Policy: deny-list vs allow-list

Trustworthy semver -> broad automerge + deny-list (go).
Untrustworthy semver -> no automerge + allow-list (helm charts).
Majors are NEVER automerged anywhere.

To allow-list a vetted package, add a `packageRules` entry in the consumer
repo; promote it into the shared preset once proven. For helm charts the
rule must also ungroup the package (`"groupName": null`), otherwise the
grouped chart branch never automerges.

## Strategy & limits (what `:base` actually sets)

On top of `config:recommended` (Dependency Dashboard, monorepo grouping,
lockfile-update defaults):

- **No rate limits.** `prHourlyLimit`, `prConcurrentLimit` and
  `branchConcurrentLimit` are all `0` (= unlimited).
- **Always target the newest release.** `internalChecksFilter: none` —
  Renovate waits for the newest release to pass the soak instead of
  proposing an older in-between version.
- **1-day soak before a PR exists.** `minimumReleaseAge: 1 day` +
  `prCreation: not-pending`. Exception: the `docker` datasource runs
  `timestamp-optional` — only Docker Hub returns release timestamps; GHCR
  and OCI Helm charts return none and would otherwise stay pending
  forever.
- **Rebase only what will automerge.** `rebaseWhen: automerging`; refresh
  other branches via the Dependency Dashboard or the `rebase` label.
- **Closed PRs come back.** `recreateWhen: always` — to drop an update,
  disable it with a `packageRules` entry.
- **Automerge is PR-based.** `automergeType: pr`; the merge method is the
  GitHub repo setting (Renovate's `automergeStrategy` is **not supported
  on GitHub** — do not set it).
- **Housekeeping.** `semanticCommits: enabled`, `configMigration: true`,
  timezone `Europe/Prague`, no `schedule` (runs every cycle), label
  `dependencies` on every PR.

## Notes

- Validate changes with
  `npx --yes --package renovate@latest -- renovate-config-validator --strict <file>`
  (the `@latest` matters — older cached versions reject newer options).
