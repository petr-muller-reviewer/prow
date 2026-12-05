---
pr: kubernetes-sigs/prow#1111
title: "chore(deps): bump the aws group across 1 directory with 4 updates"
head_sha: 79b453cb7deab7c4edffa462fb79ba3ee19cb036
base: main
reviewed_at: 2026-12-05T21:52:34Z
verdict: needs-discussion
---

# Review

## Verdict

Clean, functionally safe dependency bump; the only concern is timing, since all four direct AWS modules are 4 days old.

Dep-only PR: it updates four direct `aws-sdk-go-v2` modules plus their transitive AWS submodules in the root module and `hack/tools`, with no source, test, or config changes. No advisories affect either the old or new versions, `govulncheck` reports no AWS findings at base or head, the affected package builds, and the changes we actually exercise (S3 upload/download via `gocloud.dev/blob/s3blob`) are reliability fixes. The one thing to weigh is that the releases were cut on 2026-12-01, i.e. 4 days before this review, and the window contained a transfermanager correctness regression that upstream introduced and then reverted. Let it soak a few more days unless there is a reason to take the transfermanager deadlock/abort-failure fixes now.

## What this PR does

- Bumps the four direct AWS SDK v2 modules: core `v1.48.0 → v1.49.0`, `config v1.33.21 → v1.33.25`, `credentials v1.21.3 → v1.21.7`, `service/s3 v1.116.0 → v1.117.1`.
- Moves the matching transitive AWS submodules in lockstep (`smithy-go v1.28.9 → v1.28.11`, `imds`, `sts`, `sso`, `ssooidc`, `signin`, `eventstream`, `internal/*`, `service/internal/*`).
- Applies the same AWS version set to the `hack/tools` module, where all of them are indirect.
- Adds no new modules, removes none, and touches no non-AWS lines in either manifest.

## Findings

### [should-fix] Hold a few days: all four direct AWS modules are only 4 days old
- where: `go.mod:15-18`
- concern: `v1.49.0`, `config v1.33.25`, `credentials v1.21.7`, and `service/s3 v1.117.1` were all released 2026-12-01, which is 4 days before today (2026-12-05) and under the ~5-day soak threshold. The same window contained the transfermanager range/integrity regression that upstream added (#3647) and then reverted (#3660), so the release churn is demonstrably regression-prone even though the bug is net absent here. Recommend waiting roughly another week before merging unless you want the transfermanager fixes now.
- excerpt: |
    github.com/aws/aws-sdk-go-v2 v1.49.0
    github.com/aws/aws-sdk-go-v2/config v1.33.25
    github.com/aws/aws-sdk-go-v2/credentials v1.21.7
    github.com/aws/aws-sdk-go-v2/service/s3 v1.117.1

## Checked

- Classification: dep-only. The diff is limited to `go.mod`, `go.sum`, `hack/tools/go.mod`, and `hack/tools/go.sum`; 18 changed require lines each way, no modules added/removed, no non-AWS lines.
- OSV: no advisories for any of `aws-sdk-go-v2`, `config`, `credentials`, `service/s3`, or `smithy-go`, at either the old or new version.
- `govulncheck` module and symbol scans at both merge-base and PR head: no AWS findings on either side. The only finding is pre-existing and unrelated — `GO-2023-1901` in `tektoncd/pipeline v1.16.0`, reached via `cmd/pipeline` (`makePipelineRun` → `pipeline/v1.DeepCopy`) — identical at base and head.
- Build: `go build ./pkg/io/providers/` passes at the PR head.
- Usage: AWS SDK is imported only in `pkg/io/providers/aws.go` (plus its test), reached via `pkg/io/opener.go:222`. `pkg/io` has 35 runtime importers, but the S3 client path only runs for deployments configured with `s3://` storage.
- Changelog: `service/s3`/core carry transfermanager fixes (preserve multipart abort failures #3645, retry part-body read failures in `GetObject` #3602, fix `GetObject` empty-body deadlock #3651, download perf #3661); the login credentials provider now refreshes tokens in the token file's `signInRegion` (#3639, only affects cached `aws login` tokens); event-stream prelude-length validation (#3654, not exercised by our S3 paths); the range-past-object-end change #3647 was added and reverted within the range; DynamoDB CRC32, Kinesis long-poll, and Route 53 changes are unused here.
- `smithy-go v1.28.11` (2026-11-27, 8 days old) is fine; changes are a JSON-blob rescan perf fix, the event-stream length check, and a Go 1.27 test fix.

## Open questions

- Is there a production reason to take this now (e.g. the `GetObject` empty-body deadlock or multipart abort handling is biting us), or is this just the routine weekly bump and can wait for soak?
- Do we have enough S3-backed deployments exercising uploads/downloads that an upstream transfermanager regression would show up in CI or staging before it reaches production?

## Dependency followups

No improvement opportunities identified. Examined every module changed by this PR.

- Direct: `aws-sdk-go-v2 v1.48.0→v1.49.0`, `config v1.33.21→v1.33.25`, `credentials v1.21.3→v1.21.7`, `service/s3 v1.116.0→v1.117.1`.
- Indirect: `smithy-go v1.28.9→v1.28.11`, `eventstream v1.7.27→v1.7.29`, `imds v1.20.9→v1.20.12`, `configsources/endpoints/v4a` internal moves, `service/internal/{accept-encoding,checksum,presigned-url,s3shared}`, `service/{signin,sso,ssooidc,sts}`, plus the same set in `hack/tools` (all indirect there).

Reason: the old→new commit range contains only generated API/endpoint model updates, S3 transfermanager internals we reach through `gocloud.dev/blob/s3blob` rather than an SDK API we call, and service-specific changes (DynamoDB CRC32 validation, Kinesis long-poll classification, Route 53 resource IDs) for services Prow does not import. No deprecation lands in this range — verified both from the commit messages (no deprecation/breaking/removal entries) and from the new sources' `Deprecated:` markers in the packages we import (`aws`, `aws/transport/http`, `config`, `credentials`, `service/s3`); none sit on the APIs Prow calls (`config.LoadDefaultConfig`, `config.WithRegion`, `config.WithCredentialsProvider`, `credentials.NewStaticCredentialsProvider`, `awshttp.NewBuildableClient`, `s3.NewFromConfig`, `s3.Options.BaseEndpoint`/`UsePathStyle`/`HTTPClient`). The `signInRegion` token-refresh change (#3639) is a correctness fix for cached `aws login` tokens and needs no call-site change in `pkg/io/providers/aws.go`; the event-stream length validation is on a path Prow does not exercise.
