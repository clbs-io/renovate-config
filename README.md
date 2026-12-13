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

| Preset | For |
|---|---|
| `base` | every repo: org policy, images, GitHub Actions, our own packages |
| `go` | anything with `go.mod` |
| `npm` | anything with `package.json` |
| `python` | requirements files, `pyproject.toml` |
| `helm` | anything with `Chart.yaml` |

## Policy: automerge what keeps compatibility

An update automerges when the package's own versioning promises
compatibility and the PR's checks are green; everything else waits for
review:

- **Majors** never automerge.
- **0.x minors** (npm, Python) are breaking releases under semver and wait.
- **Framework stacks** (React, Astro, PrimeNG/PrimeReact, ag-grid)
  wait for review on minors; their patches automerge.
- **Container images**: patch tags automerge; minors usually move the
  language or OS release and wait, except PostgreSQL and Prometheus
  (minor = bugfix release).
- **GitHub Actions** and images used only in workflows: minor and patch
  automerge — only CI is affected.
- **Our own packages** (`github.com/clbs-io/**`, `clbs-io/**`) automerge minor, patch and digest moves.
- **Go**: minor and patch automerge in one grouped PR; digests only for
  untagged modules (`k8s.io/utils`, `k8s.io/kube-openapi`).
- **Helm charts** never automerge unless a repo allow-lists them.

Automerged npm and Python updates wait 3 days after release (review PRs:
1 day), so a compromised publish is usually withdrawn before it could
merge unattended.

To allow-list a vetted package, add a `packageRules` entry in the consumer
repo; promote it into the shared preset once proven. For helm charts the
rule must also ungroup the package (`"groupName": null`), otherwise the
grouped chart branch never automerges.

This repository is public: keep it to update policy. Internal hostnames,
registry layouts and licence terms do not belong here.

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
- **Rebase on conflict.** `rebaseWhen: conflicted` — a branch is rebased
  when it conflicts with its base branch, so review PRs stay mergeable;
  a branch that is merely behind is left alone to save CI.
- **Security fixes first.** `osvVulnerabilityAlerts` — updates that fix a
  known vulnerability open at once, without the release-age soak,
  labelled `security`.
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
