---
pr: kubernetes-sigs/prow#1102
title: "chore(deps): bump cloud.google.com/go/storage from 1.70.0 to 1.71.0"
head_sha: 3c2a7a8307a25dcea279d1780834289119c05038
base: main
reviewed_at: 2026-12-02T16:58:43Z
verdict: approve
---

# Review

## Verdict

Safe to merge: a soaked, tagged storage release with no advisories, light centralized usage, and a clean build.

`cloud.google.com/go/storage` 1.71.0 (released 2026-11-14, ~16 days old) is additive OpenTelemetry tracing/metrics plus reader bug fixes on paths we actually exercise (`ObjectHandle.NewReader` in `pkg/io`). OSV has no storage advisories at old/new, and govulncheck shows no change in module-level findings. Usage is centralized in `pkg/io` plus tests. The tree builds and `go mod verify` passes. The only nuance is that v1.71.1 already exists and pulls further fixes; its headline path-traversal fix is in `DownloadDirectory`, which we don't use.

## What this PR does

- Bumps `cloud.google.com/go/storage` 1.70.0 → 1.71.0 (dependabot).
- Pulls required direct transitives: `cloud.google.com/go/auth` 0.24.3 → 0.24.4 and `google.golang.org/api` 0.307.0 → 0.312.0, plus the `genproto/googleapis/api` pseudo-version.
- Sweeps indirect deps (`iam`, `longrunning`, `oauth2adapt`, `enterprise-certificate-proxy`, `x/mod`, genproto rpc, OTel exporter/detectors) as a consequence of `go mod tidy`.
- Drops `GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp` in favor of `go.opentelemetry.io/contrib/detectors/gcp` v1.47.0.
- Changes only `go.mod` and `go.sum`; no project source.

## Findings

### [nit] PR pins 1.71.0 while 1.71.1 is already published
- where: `go.mod:10`
- concern: v1.71.1 shipped 2026-11-26 (before this PR was opened on 2026-11-27) and carries further bug fixes. The security-relevant one (path-traversal/symlink confinement in `DownloadDirectory`) does not affect us because we don't call `DownloadDirectory`/`Composer`/`MultiRangeDownloader`, so merging 1.71.0 is acceptable. Worth a follow-up to 1.71.1 once it has soaked, rather than blocking this.
- excerpt: |
    cloud.google.com/go/storage v1.71.0

## Checked

- Classification: dep-only (`git diff --stat` shows only `go.mod`, `go.sum`), so no standard code review applies.
- Freshness: tagged release `refs/tags/storage/v1.71.0`; proxy commit time 2026-11-16, release-please date 2026-11-14 — past the 2-week soak.
- OSV: no advisories for storage 1.70.0, 1.71.0, or 1.71.1.
- govulncheck module scan (base vs head): identical findings, both unrelated and unchanged — GO-2023-1901 (`tektoncd/pipeline` v1.16.0) and GO-2026-5932 (`golang.org/x/crypto` v0.58.0). No storage findings, so no symbol scan needed.
- Usage: `go mod why` → `sigs.k8s.io/prow/pkg/io`; 7 non-test files in `pkg/io`, `pkg/spyglass`, `pkg/tide/history`, `pkg/gerrit/client` (the latter three mostly tests).
- Changelog: reader fix "Do not discard seen bytes on 206 Partial Content during reader reopen" applies to our `NewReader` calls (`pkg/io/opener.go:237`, `:247`); MultiRangeDownloader/Composer fixes don't apply.
- Transitives: `google.golang.org/api` range is 27 commits, essentially all "auto-regenerate discovery clients"; `auth` 0.24.4 fixes are favorable (DirectPath TLS, JWT exp expiry); `enterprise-certificate-proxy` 0.3.25 hardens its proxy (loopback + shared-secret), relevant only if ECP is configured.
- Build/verify: `go build ./pkg/io/... ./pkg/spyglass/... ./pkg/tide/history/... ./pkg/gerrit/client/...` exit 0; `go mod verify` all modules verified.

## Open questions

- None blocking. If we actively use `enterprise-certificate-proxy` credential proxying, the 0.3.25 hardening is a definite win; otherwise it's incidental.

## Dependency followups

No improvement opportunities identified.

Examined ranges:
- `cloud.google.com/go/storage` 1.70.0 → 1.71.0 (direct): 1.71.0 adds opt-in OpenTelemetry tracing/metrics and `ReaderObjectAttrs.Unfinalized`. The repo imports no `go.opentelemetry.io/otel` SDK/exporter (nothing outside the module graph), so there is no pipeline to surface the new spans/metrics, and we do not consume `ReaderObjectAttrs`. The only non-generated deprecation in the package (`PublicAccessPreventionUnspecified`, `bucket.go`) predates this bump and we don't use it.
- `cloud.google.com/go/auth` 0.24.3 → 0.24.4 (direct): bug fixes only (DirectPath TLS, JWT exp expiry); no deprecations.
- `google.golang.org/api` 0.307.0 → 0.312.0 (direct): 27 commits, essentially all "auto-regenerate discovery clients"; nothing actionable for our GCS usage.
- `google.golang.org/genproto/googleapis/{api,rpc}` pseudo bumps (direct/indirect): generated API surface only.
- `github.com/googleapis/enterprise-certificate-proxy` 0.3.23 → 0.3.25 (indirect): proxy hardening only; no API change at our call sites.
- `cloud.google.com/go/iam` 1.14.0 → 1.15.1, `cloud.google.com/go/longrunning` 1.3.0 → 1.5.0, `cloud.google.com/go/auth/oauth2adapt` 0.3.0 → 0.3.1, `golang.org/x/mod` 0.42.0 → 0.43.0, and the OTel exporter/detector bumps: not imported by us directly; no deprecations touching our code.

Reason: the changelog only adds opt-in observability and fixes; it deprecates no API we call and offers no new feature with a concrete call site in `pkg/io`.
