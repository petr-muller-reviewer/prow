---
pr: kubernetes-sigs/prow#1131
title: "chore(deps): bump gocloud.dev from 0.47.0 to 0.50.0"
head_sha: 014d810a6d0b8e198ae44157a83a7efbab368bdc
base: main
reviewed_at: 2026-12-14T18:57:48Z
verdict: approve
---

# Review

## Verdict
Approve: dep-only bump of `gocloud.dev` 0.47.0 → 0.50.0 with no advisories at either version, bug-fix-only changes on the blob paths Prow exercises, and green build plus `pkg/io` tests.

`gocloud.dev/blob` is a direct dependency, but usage is confined to the `pkg/io` blob wrapper (5 files), which 46 other files consume across deck, plank, crier, tide, spyglass and the rest of Prow's artifact path. The two breaking changes in the range (azureblob emulator strictness in v0.48, secrets `BeforeEncrypt`/`BeforeDecrypt` hooks in v0.50) land in packages Prow does not import, and every blob change reachable from our call sites is a correctness or locking fix. The only caveat is freshness: v0.50.0 is 10 days old, short of a full two-week soak but well outside the dangerous first-days window, and it is not driven by a security fix. The notable indirect move, AWS `transfermanager` 0.4.3 → 0.4.16, sits on gocloud's S3 upload path, but both versions are months old and our call sites are unchanged.

## What this PR does
- Bumps the direct dependency `gocloud.dev` from 0.47.0 to 0.50.0, crossing intermediate releases v0.48.0 and v0.49.0.
- Also bumps the direct `google.golang.org/genproto` pseudo-version from `20261012…` to `20261019…`; Prow only uses it for `protobuf/field_mask` in the webhook secret manager.
- Regenerates `go.sum` and updates 23 indirect modules, including otel exporters 1.46 → 1.47, grpc-gateway 2.30 → 2.31, go-openapi `swag` 0.28 → 0.29.2, spiffe 2.8.1 → 2.9.0 and AWS `transfermanager` 0.4.3 → 0.4.16.
- Adds no new or removed module paths; there are no project source, test, or vendor changes.

## Findings
None. No blocking, should-fix, nit, or question findings.

## Checked
- Freshness: v0.50.0 is a tagged, immutable release published 2026-12-04T21:46Z, about 10 days old at review; v0.48.0 (Nov 11) and v0.49.0 (Nov 12) are the intermediate tags.
- OSV: no advisories for `gocloud.dev` at 0.47.0 or 0.50.0, and none for either `google.golang.org/genproto` pseudo-version.
- `govulncheck`: module-level scan gives an identical, pre-existing finding set at base and head — `GO-2023-1901` (tektoncd/pipeline), `GO-2026-7051` and `GO-2026-7052` (golang.org/x/net). None involve the bumped modules, so the bump neither fixes nor introduces advisories. A full-repo symbol scan could not complete in this container (OOM/timeout); a scoped `./pkg/io/...` run timed out at 300s, with partial output showing those advisories only at package/module level.
- Import surface: `gocloud.dev/blob` in `pkg/io/opener.go`, `iterator.go`, `option.go`, `providers/aws.go` and `providers/providers.go` (plus `gcerrors`); 46 files outside `pkg/io` import that wrapper.
- Exercised API: `NewReader`, `NewRangeReader`, `NewWriter`, `Attributes`, `SignedURL` and `List`; S3 via `s3blob.OpenBucketV2` with a custom client and `RequestChecksumCalculation`, GCS partly via the direct Cloud Storage client.
- Changelog: breaking changes are azureblob emulator strictness (v0.48) and secrets per-call hooks (v0.50), both in packages we do not import. On our paths: ListIterator lock fix, blob mutex corrections, S3 zero-length-read body close, and the `internal/escape` fix. Not exercised: parallel download/`DownloadAt`, `SetDefaultReaderOptions`/`SetDefaultWriterOptions`, `WriteAll` buffer sizing, gcsblob `BeforeRead`, pubsub/docstore/runtimevar/secrets.
- Indirect `transfermanager` 0.4.3 → 0.4.16 (2026-09-04 → 2026-10-09) is used by gocloud's S3 upload path (`NewTypedWriter`) and its new `DownloadAt`; both versions are well-soaked and our upload call sites are unchanged.
- Build/tests: `go build ./pkg/io/...` and `go test ./pkg/io/...` both pass at the PR head.

## Open questions
None.

## Dependency followups
No improvement opportunities identified. Modules examined: `gocloud.dev` 0.47.0 → 0.50.0 (blob, s3blob, gcerrors), `google.golang.org/genproto` `20261012…` → `20261019…`, and the indirect bumps `aws-sdk-go-v2/.../transfermanager` 0.4.3 → 0.4.16, otel exporters/proto 1.46 → 1.47, grpc-gateway 2.30 → 2.31, go-openapi `swag`/jsonpointer/jsonreference 0.28/1.0.0 → 0.29.2/1.0.1, spiffe 2.8.1 → 2.9.0, cloud monitoring 1.30 → 1.31 and `x/exp`.

No release in the range marks any symbol Prow calls as deprecated, and the new APIs have no call site to convert: `SetDefaultReaderOptions`/`SetDefaultWriterOptions`, parallel `DownloadAt` and its `AllowParallelDownload`/`BufferSize`/`MaxConcurrency` knobs, and the URL-opener `ConfigureHTTPTransport` hook are all unused. `pkg/io` already builds `blob.WriterOptions` per write and streams reads via `NewReader`/`NewRangeReader`, so there is no whole-object download or default-options code to replace. The rest of the changelog touches packages Prow does not import (pubsub, docstore, secrets, runtimevar, azureblob, fileblob), and the `genproto`/`transfermanager` bumps are generated-code and transitive changes with no API surface we call.
