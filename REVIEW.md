---
pr: kubernetes-sigs/prow#1033
title: "chore(deps): bump cloud.google.com/go/storage from 1.67.1 to 1.69.0"
head_sha: 4760be369328c488efada6d6305933fc41013bd2
base: main
reviewed_at: 2026-10-27T21:20:03Z
verdict: approve
---

# Review

## Verdict

Safe to merge: a dep-only bump of a direct dependency to a 26-day-old tagged release, with no vulnerable-version movement and no behavior change on the code path Prow actually exercises.

`cloud.google.com/go/storage` goes 1.67.1 -> 1.69.0 across `go.mod`/`go.sum` only. The two intervening releases (1.68.0, 1.69.0) are docs fixes, a gRPC-only read-stall-retry feature plus follow-ups, PCU cleanup, metrics label churn, and dependency-declaration housekeeping. The one code change that touches the HTTP/XML read path Prow uses (`pkg/io` reads default to the XML API) is refactoring of a retry branch that is inactive unless the experimental `WithReadStallTimeout` option is set, which Prow does not set. OSV reports nothing for either version and `govulncheck` output is identical at base and head.

## What this PR does

- Bumps the direct dependency `cloud.google.com/go/storage` from `v1.67.1` to `v1.69.0` (`go.mod:10`); `go.sum` regenerated (`go.sum:43-44`).
- Pulls one indirect module along in `go.sum` only: `go.opentelemetry.io/otel/exporters/stdout/stdoutmetric` 1.44.0 -> 1.45.0, because `storage@v1.69.0`'s own `go.mod` requires it; `go.mod` itself is unchanged for that module.
- Touches no project code, config, docs, or tests — dependency manifests only.
- Upstream releases in range: `storage/v1.68.0` (2026-09-17, documentation fixes only) and `storage/v1.69.0` (2026-10-01).

## Findings

### [nit] `stdoutmetric` left at 1.45.0 while the rest of otel is 1.46.0

- where: `go.sum:556-557`
- concern: The bump resolves `stdoutmetric` to 1.45.0 (dragged in by `storage@v1.69.0`), while `go.mod:155` already pins `go.opentelemetry.io/otel v1.46.0`. No functional impact — `stdoutmetric` is an indirect test/example exporter that Prow does not import — and `go mod tidy -diff` is clean, so this is purely a version-skew observation, not a problem with the PR.
- excerpt: |
    go.opentelemetry.io/otel/exporters/stdout/stdoutmetric v1.45.0 h1:dm9iyzn6tioYZtwqaiBSU0TSI8Yu/8dTIbfG0+B49DY=
    go.opentelemetry.io/otel/exporters/stdout/stdoutmetric v1.45.0/go.mod h1:xAvxYjYK28qvt+yu4BYZ/zMmAjwMXINXD6JiMyeB8iI=

## Checked

- Freshness: `storage/v1.69.0` tagged 2026-10-01T05:22:37Z (`9981d08`), 26 days old at review — past the soak window. Real tag (`refs/tags/storage/v1.69.0`), not a pseudo-version. Module `go` directive is 1.26.0, below the repo's `go 1.26.4` (`go.mod:3`).
- Vulnerabilities: OSV returns no advisories for `cloud.google.com/go/storage` at either `v1.67.1` or `v1.69.0`. `govulncheck ./...` run at base `6c4d88e3b` and at head produced identical findings: `GO-2023-1901` (`tektoncd/pipeline`, called) and `GO-2026-5932` (`golang.org/x/crypto` openpgp, imported-only) — both pre-existing and unrelated to storage; nothing fixed and nothing introduced by this bump.
- Usage: direct dependency; only `pkg/io` imports it (`pkg/io/iterator.go:52`, `pkg/io/opener.go:52,134-159,177,190,288,383,451,480`, `pkg/io/option.go:60`), with test-only imports in `pkg/gerrit/client`, `pkg/spyglass`, `pkg/tide/history`. Runtime reach is nonetheless broad: `io.NewOpener` is constructed by `cmd/deck`, `cmd/webhook-server`, `cmd/prow-controller-manager`, `cmd/checkconfig`, `pkg/flagutil/storage.go:62` and `pkg/pod-utils/gcs/upload.go:64,86`, i.e. every GCS artifact read/write in Prow.
- Changelog 1.67.1 -> 1.69.0: gRPC read-stall retry (`8bfc486`, follow-up `24eacd5`), parallel-composite-upload `PartSize` docs/cleanup (`3d09abf`), App Hub `destination.id` metric prefix (`2bca92a`), buffer-pool/`Abort` experimental additions (`e1196fa`, `6f663ea`), metrics `server.address`/exemplar labels (`f1b952a`), format-directive fixes (`e2e1047`, storage test lines only), gapic-generator 0.65.0 regeneration, otel 1.45 / gax 2.26.2 / grpc declaration bumps. No API change and no default-behavior change on the JSON/HTTP transport path.
- Exposure on the path we use: Prow reads default to the XML API (`useJSONforReads` is false and Prow sets no `WithJSONReads`), so `http_client.go`'s `newRangeReaderXML` is live code for us. The 1.69.0 refactor there (`8bfc486`) preserves the old `if c.dynamicReadReqStallTimeout == nil { return c.hc.Do(...) }` fast path, and the stall timeout is only populated via `experimental.WithReadStallTimeout` (`option.go:248-271`); Prow imports no `storage/experimental` option. The `24eacd5` change only re-snapshots the `x-goog-api-client` header per retry attempt.
- Sensitive surfaces in `pkg/io` exist but are untouched upstream: credential loading with `storage.ScopeFullControl` (`pkg/io/opener.go:144`), write preconditions (`pkg/io/opener.go:288`), object metadata updates (`pkg/io/opener.go:383`), and signed-URL generation (`pkg/io/opener.go:451`) — none of these upstream files changed in this range.
- Verification: `go build ./pkg/io/... ./pkg/spyglass/... ./pkg/tide/history/... ./pkg/gerrit/...` passes; `go mod tidy -diff` produces no diff. CI `pull-prow-unit-test`, `pull-prow-unit-test-race-detector-nonblocking`, `pull-prow-verify-lint`, `pull-prow-image-build-test` pass; `pull-prow-integration` still pending.
- Local `govulncheck`/`go build` in this sandbox need `GOEXPERIMENT=jsonv2` because of the `encoding/json/jsontext` import in `pkg/config/zz_generated.deepcopy.go`; base fails identically, so this is pre-existing and unrelated to the bump.

## Open questions

- Prow's GCS reads are exactly the path the new read-stall retry targets; worth evaluating `storage/experimental.WithReadStallTimeout` for `pkg/io` separately, once it has more soak time than the two weeks since it landed — not a reason to hold this bump.
