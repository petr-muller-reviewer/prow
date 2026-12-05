---
pr: kubernetes-sigs/prow#1114
title: "chore(deps): bump cloud.google.com/go/pubsub/v2 from 2.7.0 to 2.9.0"
head_sha: abc6ac8560d47f91542a7e82087c2e36d783074c
base: main
reviewed_at: 2026-12-05T16:36:15Z
verdict: approve
---

# Review

## Verdict

Safe to bump now: 25-day-old release, no advisories before or after, and every code change in the range is opt-in or codegen-only relative to our default gRPC usage.

This is a dep-only PR touching only `go.mod` and `go.sum`. `cloud.google.com/go/pubsub/v2` moves from `v2.7.0` to `v2.9.0`; it is a direct dependency used by the crier pubsub reporter (`pkg/crier/reporters/pubsub/reporter.go:78,132-134`), the pull subscriber (`pkg/pubsub/subscriber/server.go:86-100`) and a fake server in integration tests. The release is not fresh (`v2.9.0` published 2026-11-10, intermediates `v2.8.0` 2026-10-21 and `v2.8.1` 2026-11-04), OSV reports no advisories for either endpoint, and `govulncheck` finds nothing new. The changelog is publish hedging (opt-in, default `nil`), REST RPC validation in generated clients we don't use (we default to gRPC), and an API/proto regeneration. The module's own requirement bumps (grpc, api, gax, otel, iam) do not move our build list because the root module already pins equal-or-newer versions, which is why `go.sum` has no transitive churn.

## What this PR does

- Bumps the direct `cloud.google.com/go/pubsub/v2` requirement from `v2.7.0` to `v2.9.0` in `go.mod`.
- Updates the two matching `go.sum` hashes; no other module hashes change.
- Pulls in the `v2.8.0` publish-hedging feature (disabled unless `PublishSettings.HedgingSettings` is set, which Prow never does).
- Pulls in the `v2.8.1` generated-client REST request validation and the `v2.9.0` API source regeneration.
- Does not modify project code, tests, config or docs.

## Findings

None. No blocking, should-fix, nit or question findings against this PR.

## Checked

- Classification: dep-only (`git diff --stat` is `go.mod` + `go.sum` only); no project code to line-review.
- Freshness: proxy metadata for `v2.9.0` is `2026-11-10T23:12:04Z`, 25 days before review; real tag `pubsub/v2.9.0` (not a pseudo-version).
- OSV: zero advisories for `cloud.google.com/go/pubsub/v2` at both `v2.7.0` and `v2.9.0`.
- `govulncheck` module scan, base vs head: identical single module-level result, `GO-2023-1901` in `github.com/tektoncd/pipeline`; unrelated to this bump.
- `govulncheck` symbol scan (`./pkg/... ./cmd/...`), base vs head: identical 48 findings, all `GO-2023-1901`, tracing into imported Tekton API types (DeepCopy/Validate/etc.). Pre-existing and out of scope of this bump.
- Changelog: `v2.8.0` hedging is opt-in (`HedgingSettings` defaults to `nil`, incompatible with message ordering which Prow doesn't enable); `v2.8.1` only adds validation to REST transport; `v2.9.0` is API/proto regeneration only.
- Transitive requirements: module now wants `go 1.26.0`, grpc 1.84.0, api 0.304.0, gax 2.27.0, otel 1.47.0, iam 1.14.0; root `go.mod` already has `go 1.26.9`, grpc 1.85.0, api 0.317.0, gax 2.27.0, otel 1.47.0, iam 1.15.1, so the effective build list is unchanged (consistent with the empty `go.sum` churn).
- Build: `go build ./pkg/crier/reporters/pubsub/... ./pkg/pubsub/... ./test/integration/internal/fakepubsub/...` succeeds at head.
- Tests: `go test ./pkg/crier/reporters/pubsub/...` passes at head (exercises the real `pstest` server).
- Tests: `go test ./pkg/pubsub/subscriber/...` panics in `TestHandleMessage` (nil `InRepoConfigCache`, `pkg/config/cache.go:358`) at head — reproduced identically at the merge-base, so it is pre-existing and not caused by the bump.
- Our client usage stays on defaults: `pubsub.NewClient`, default `PublishSettings`, `ReceiveSettings` with `MaxOutstandingMessages` and `NumGoroutines = 1`; no hedging, ordering, compression or REST transport is configured.

## Open questions

- Unrelated to this bump, but discovered while running tests: `go test ./pkg/pubsub/subscriber/...` panics in `TestHandleMessage` on a nil `InRepoConfigCache` at both base and head. Is there an existing issue for this, or should it be filed separately?

## Dependency followups

No improvement opportunities were identified for this bump.

- Examined: `cloud.google.com/go/pubsub/v2` `v2.7.0 → v2.9.0`, including intermediates `v2.8.0` and `v2.8.1`. There are no transitive version changes in our module graph: the `go.mod`/`go.sum` diff touches only this module, and the module's own grpc/api/gax/otel/iam requirement bumps are already superseded by newer root pins.
- No deprecations to migrate off: the `pubsub/v2` root package at `v2.9.0` contains no `// Deprecated:` markers, so nothing Prow calls is deprecated.
- Publish hedging (`v2.8.0`, `PublishSettings.HedgingSettings`) is the only new feature with a plausible call site (`pkg/crier/reporters/pubsub/reporter.go:132-134`), but it would be a no-op as used today: the reporter creates a fresh `Publisher` per report and stops it after a single publish, while the hedging token bucket starts empty and refills 0.1 token per successful publish (`hedging.go` in the dep), so one publish per `Publisher` can never accumulate the token needed to send a hedged attempt. It only becomes meaningful together with caching the client/publisher (the pre-existing TODO at `reporter.go:114`), which this bump does not unlock.
- `v2.8.1` "additional validation for REST RPC requests" affects only generated REST-transport clients; Prow uses the default gRPC transport, so there is nothing to adopt.
- The `v2.8.0`/`v2.9.0` "Update API sources and regenerate" entries add/regenerate `pubsubpb` protos we use only to construct requests; no hand-rolled code of ours becomes redundant.
- `v2.8.0` "Update supported go versions" raises the module's `go` directive to `1.26.0`; the repo already declares `go 1.26.9`, so no toolchain or build-setting followup.
