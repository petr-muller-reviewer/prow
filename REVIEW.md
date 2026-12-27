---
pr: kubernetes-sigs/prow#1132
title: "chore(deps): bump the aws group across 1 directory with 4 updates"
head_sha: d08708baf32ec3c4e21a4bc6e3a244f2185fd248
base: main
reviewed_at: 2026-12-27T15:03:56Z
verdict: approve
---

# Review

## Verdict

Safe to bump now — approve.

Dependency-only bump of the AWS SDK for Go v2 group. All new versions are tagged releases from 2026-12-17 (10 days old), OSV shows no advisories at either the old or new version of any of the 18 bumped modules, and govulncheck results are identical at base and head with no AWS module implicated. Prow's entire AWS surface is one provider file, and CI is green at this head. The only substantive change on an exercised path is S3's new schema-based serialization, which the unit and integration jobs already cover.

## What this PR does

- Bumps the four direct AWS SDK modules in the root `go.mod`: `github.com/aws/aws-sdk-go-v2` v1.49.0 → v1.51.1, `config` v1.33.25 → v1.34.2, `credentials` v1.21.7 → v1.22.2, `service/s3` v1.117.1 → v1.119.2.
- Pulls 14 indirect AWS modules along with them, including `service/sts` v1.54.0 → v1.57.2 and `github.com/aws/smithy-go` v1.28.11 → v1.31.2.
- Applies the same set of bumps to the `hack/tools` module, where AWS arrives indirectly through `ko`'s ECR credential helper.
- Raises the SDK's minimum Go version to 1.25; Prow builds with go 1.26.9 / toolchain 1.27.5, so this is satisfied.
- Changes no project source, config, or tests — `go.mod`/`go.sum` only, in two directories.

## Findings

No findings. This is a dependency-only bump; there is no project code to review, and the dependency analysis surfaced nothing that argues against merging.

## Checked

- Freshness: every new version is a tagged release cut 2026-12-17 (10 days old, past the 5-day caution window, under two weeks). No pseudo-versions.
- OSV: zero advisories for all 18 bumped modules at both old and new versions — the bump neither fixes nor introduces a known advisory.
- govulncheck: module-level scans identical at base and head; symbol-level scans of `./pkg/io/...` and `github.com/google/ko/pkg/commands` (hack/tools) also identical. Reachable findings are pre-existing and unrelated (GO-2023-1901 tektoncd/pipeline, GO-2026-7051/7052 x/net; x/crypto, sigstore, docker-credential-acr-env, klauspost/compress, otel in the ko path). No AWS module appears in any scan.
- Usage: the only non-vendor AWS imports are `pkg/io/providers/aws.go` and `pkg/io/providers/aws_test.go`. Direct call sites: static credentials (`credentials.NewStaticCredentialsProvider`, line 65), `config.LoadDefaultConfig` (line 76), checksum mode (lines 83-92), `awshttp.NewBuildableClient` with TLS options (lines 95-104), `s3.Options.BaseEndpoint` (line 108), `s3.NewFromConfig` (line 112), and Go Cloud `s3blob.OpenBucketV2` (line 51). `go mod why` confirms all four direct modules are needed by `pkg/io/providers`.
- Changelog exposure: config fixes (lone-quote panic, directory-as-missing-file) land on Prow's `LoadDefaultConfig` path and are pure robustness gains. S3 v1.119.0 enables schema-based (de)serialization on the storage path Prow exercises via Go Cloud; its flattened-list fix targets `ListObjectVersions`, which Prow does not call. Cred-cache refresh/invalidate targets SSO/login/container providers, not Prow's static credentials. smithy-go v1.31.0's `ShapeSerializer`/`ShapeDeserializer` breaking change is generated-code-only; Prow implements neither and does not import smithy-go. No deprecation in range touches a Prow call site.
- Go toolchain: root `go.mod` says 1.26.9, `.go-version` is 1.27.5, both above the new 1.25 minimum.
- CI at head `d08708b`: `pull-prow-unit-test`, `pull-prow-integration`, `pull-prow-verify-lint`, and `pull-prow-image-build-test` all pass. The `pkg/interrupts.TestInterrupts` failure seen on the pre-rebump head was an unrelated flake.
- Dependency followups: none. No deprecated API is used, and the new APIs (S3 `GetPart`, STS `GetScopedCredentials`/optional `RoleSessionName`, cred caching) have no Prow call site.

## Open questions

None.
