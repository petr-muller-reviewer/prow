---
pr: kubernetes-sigs/prow#1099
title: "chore(deps): bump the aws group across 1 directory with 3 updates"
head_sha: d23a2fb09f72dbe107b31c58f8d20591d4b73260
base: main
reviewed_at: 2026-12-04T00:23:02Z
verdict: approve
---

# Review

## Verdict

Approve — safe to bump now.

Dependency-only bump of three direct AWS SDK modules plus two indirect ones, all ~15–16 days old, with no open advisories and no behavior changes on the S3 operations prow actually exercises. `go.mod`/`go.sum` stay tidy, the only production consumer (`pkg/io/providers`) builds and its tests pass, and `go.sum` churn is confined to exactly the five named modules.

## What this PR does

- Bumps direct modules `aws-sdk-go-v2/config` v1.33.19 → v1.33.21, `credentials` v1.21.1 → v1.21.3, and `service/s3` v1.114.10 → v1.116.0.
- Pulls indirect `service/signin` v1.13.1 → v1.14.0 and `service/sts` v1.52.0 → v1.53.0, required by the new `config`/`credentials`.
- Mirrors `config`/`credentials`/`signin`/`sts` as indirect bumps in the separate `hack/tools` module (tooling only, no shipped code).
- No project code changes: only `go.mod`, `go.sum`, `hack/tools/go.mod`, `hack/tools/go.sum`.

## Findings

No findings.

## Checked

- Classification: dep-only — `git diff --stat` touches only the four manifest/lockfile files.
- Freshness: s3/signin released 2026-11-18, config/credentials/sts 2026-11-19; 15–16 days old on 2026-12-04. All real tags, no pseudo-versions.
- OSV: no advisories for any of the five modules at either old or new version.
- govulncheck `-scan module` at base `6dceccd02` and head `d23a2fb09`: both exit 0 with the same single pre-existing `GO-2023-1901` in `tektoncd/pipeline` v1.16.0 (unrelated, unchanged). No module-level findings on the bumped modules, so no symbol-level scan was needed.
- Changelog: `config` v1.33.20/v1.33.21 and `credentials` v1.21.2/v1.21.3 are dependency-only releases (only `go.mod`/`go_module_metadata.go` differ; `logincreds` is byte-identical 1.21.1↔1.21.3). `s3` v1.115.0 adds Object Version ID response headers for multipart ops; v1.116.0 adds replication `Not` filters and Multi-Region KMS resolution — additive only, no bug/security fixes in range. `signin` v1.14.0 adds session list/view/revoke APIs; `sts` v1.53.0 adds `GetScopedCredentials` — new APIs we do not call.
- Usage: `config`/`credentials`/`s3` imported only in `pkg/io/providers/aws.go:29-31`, used by `newS3Client` (`pkg/io/providers/aws.go:60-112`) to build the gocloud `s3blob` bucket. One production import point, but that bucket backs artifact storage across deck, crier, plank, pod-utils, spyglass and resultstore. Touches credentials/session tokens and TLS (`InsecureSkipVerify`), so it is a sensitive path — but the changed code is additive and not on the paths we use.
- `signin`/`sts` are indirect and not imported by project code; they arrive via the `config`/`credentials` credential chain.
- `go.sum` diff contains only the five bumped modules (plus their `/go.mod` lines) in both modules; core `aws-sdk-go-v2` v1.48.0 and `smithy-go` v1.28.9 are unchanged and satisfy the new requirements.
- `go mod tidy -diff` clean for the root module and `hack/tools`.
- `go build ./pkg/io/providers/` and `go test ./pkg/io/providers/` pass.

## Open questions

None.

## Dependency followups

No improvement opportunities identified. Changelog ranges examined and why each yielded nothing:

- `github.com/aws/aws-sdk-go-v2/config` v1.33.19 → v1.33.21 — dependency-only releases; only `go.mod`/`go_module_metadata.go` changed, no deprecations or new APIs.
- `github.com/aws/aws-sdk-go-v2/credentials` v1.21.1 → v1.21.3 — dependency-only; `logincreds` is byte-identical, so nothing to migrate.
- `github.com/aws/aws-sdk-go-v2/service/s3` v1.114.10 → v1.116.0 — adds Object Version ID response headers (v1.115.0) and replication `Not` filters / Multi-Region KMS resolution (v1.116.0); we reach S3 only through `s3.NewFromConfig` + gocloud `s3blob` (`pkg/io/providers/aws.go:60-112`), which surfaces none of these.
- `github.com/aws/aws-sdk-go-v2/service/signin` v1.13.1 → v1.14.0 — adds sign-in session list/view/revoke APIs; `signin` is indirect and not imported by project code.
- `github.com/aws/aws-sdk-go-v2/service/sts` v1.52.0 → v1.53.0 — adds `GetScopedCredentials` and deprecates `PackedPolicySize` in favor of `SessionTokenUtilization`; `sts` is indirect, not imported, and neither the `config`/`credentials` source nor our code reads `PackedPolicySize` (only doc comments in `stscreds`).
- `hack/tools` mirrors `config`/`credentials`/`signin`/`sts` as indirect tooling deps; same conclusion, no shipped code affected.

No regressions or breaking changes land on our call sites, so there are no `regression` candidates either.
