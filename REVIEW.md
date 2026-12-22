---
pr: 1132
title: "chore(deps): bump the aws group across 1 directory with 4 updates"
head_sha: 9a76366664bdf1727961aad95539e328916424b3
base: main
reviewed_at: 2026-12-22T17:14:00Z
verdict: approve
---

# Review of PR #1132 — chore(deps): bump the aws group across 1 directory with 4 updates

## Classification

**Dep-only.** 4 files changed: `go.mod`, `go.sum`, `hack/tools/go.mod`, `hack/tools/go.sum`. No project source, config, or docs touched. All changes are version bumps of the AWS SDK Go v2 family and `smithy-go`, with `go.sum` hash updates. No code review of project logic required.

### Bumped modules (`go.mod` primary)

| Module | Old | New | Direct? |
|--------|-----|-----|---------|
| `github.com/aws/aws-sdk-go-v2` | v1.49.0 | v1.49.1 | direct |
| `github.com/aws/aws-sdk-go-v2/config` | v1.33.25 | v1.33.30 | direct |
| `github.com/aws/aws-sdk-go-v2/credentials` | v1.21.7 | v1.21.11 | direct |
| `github.com/aws/aws-sdk-go-v2/service/s3` | v1.117.1 | v1.118.1 | direct |
| `github.com/aws/smithy-go` | v1.28.11 | v1.29.0 | indirect |
| `github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream` | v1.7.29 | v1.7.30 | indirect |
| `github.com/aws/aws-sdk-go-v2/feature/ec2/imds` | v1.20.12 | v1.20.13 | indirect |
| `github.com/aws/aws-sdk-go-v2/internal/configsources` | v1.5.15 | v1.5.16 | indirect |
| `github.com/aws/aws-sdk-go-v2/internal/endpoints/v2` | v2.8.15 | v2.8.16 | indirect |
| `github.com/aws/aws-sdk-go-v2/internal/v4a` | v1.5.15 | v1.5.16 | indirect |
| `github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding` | v1.13.27 | v1.13.28 | indirect |
| `github.com/aws/aws-sdk-go-v2/service/internal/checksum` | v1.11.16 | v1.11.17 | indirect |
| `github.com/aws/aws-sdk-go-v2/service/internal/presigned-url` | v1.14.15 | v1.14.16 | indirect |
| `github.com/aws/aws-sdk-go-v2/service/internal/s3shared` | v1.20.15 | v1.20.16 | indirect |
| `github.com/aws/aws-sdk-go-v2/service/signin` | v1.14.3 | v1.15.0 | indirect |
| `github.com/aws/aws-sdk-go-v2/service/sso` | v1.39.8 | v1.40.0 | indirect |
| `github.com/aws/aws-sdk-go-v2/service/ssooidc` | v1.44.8 | v1.45.0 | indirect |
| `github.com/aws/aws-sdk-go-v2/service/sts` | v1.54.0 | v1.56.1 | indirect |

`hack/tools/go.mod` mirrors the same set (all indirect there, pulled via `ecr-login`/`cloud-provider-aws` tooling).

## Dependency analysis

### 1. Freshness — fine, ~12–14 days soak

All new versions are tagged releases (not pseudo-versions), with proxy timestamps:

- `aws-sdk-go-v2 v1.49.1` — `2026-12-08T19:14:35Z` (14 days old)
- `smithy-go v1.29.0` — `2026-12-08T17:43:08Z` (14 days old)
- `config v1.33.30`, `credentials v1.21.11`, `service/s3 v1.118.1`, `sts v1.56.1` — `2026-12-10T19:15:21Z` (12 days old, shared commit `69047b9`)
- `sso v1.40.0`, `ssooidc v1.45.0` — `2026-12-09T19:14:51Z` (13 days old)

All exceed the ~5-day freshness flag and the ~2-week note threshold is essentially met. No soak concern. Provenance is strong: each proxy `Origin.Ref` points to a proper tag (e.g. `refs/tags/v1.49.1`, `refs/tags/config/v1.33.30`).

### 2. What the dependency is and how we use it

**What it does:** AWS SDK for Go v2 is the official AWS client library. `config` loads credentials/region from env/shared config, `credentials` provides static credential providers, `service/s3` is the S3 client, `smithy-go` is the underlying codegen/runtime for all AWS services.

**Direct vs indirect:** The four bumped top-level modules are all `direct` in the main `go.mod` (no `// indirect` marker). `smithy-go` and the `service/*`, `internal/*` family are `// indirect` — pulled transitively. In `hack/tools/go.mod` the same AWS modules appear only as `// indirect` (via `awslabs/amazon-ecr-credential-helper`).

**Import surface — very narrow:**

`grep -rn '"github.com/aws' --include='*.go' | grep -v vendor` hits only:

- `pkg/io/providers/aws.go:27-31` — the sole production file importing `aws`, `aws/transport/http`, `config`, `credentials`, `service/s3`
- `pkg/io/providers/aws_test.go:26-28` — test file importing `aws`, `aws/transport/http`, `credentials`

No other package imports AWS. `go mod why` confirms the chain is `sigs.k8s.io/prow/pkg/io/providers → github.com/aws/aws-sdk-go-v2/*`. Blast radius is isolated to S3-backed storage (used by `s3blob.OpenBucketV2` and deck/artifact upload paths).

**Sensitive paths?** Yes, partially. `pkg/io/providers/aws.go:80-102` configures TLS (`InsecureSkipVerify = creds.Insecure`) and credential loading — security-adjacent. However the bump does not change our TLS logic; it only updates the SDK that we delegate to.

### 3. Vulnerabilities

**OSV:** Queried `api.osv.dev/v1/query` for old and new versions of all five key modules (`aws-sdk-go-v2`, `config`, `credentials`, `service/s3`, `smithy-go`) — zero advisories at either version. No CVE fixed or introduced by the bump.

**govulncheck:** Module-level scan could not complete in this environment — `govulncheck -scan module` (and `-scan module ./...`) returns `no Go files in /workspace` due to the worktree's `.git` gitdir indirection, and symbol-level scans (`govulncheck ./pkg/...`) time out on this large repo. Given OSV is clean for every bumped module and the import surface is narrow, the missing `govulncheck` signal is low-risk. Report as **govulncheck: not run (worktree module-scan error + large-repo timeout)**.

### 4. Changelog and exposure

**Substantive changes between old → new (from `gh api repos/aws/aws-sdk-go-v2/compare/...` and `aws/smithy-go`):**

- **Config panic fix:** `config: don't panic on a lone quote character in shared config values (#3659)` — between `config v1.33.25 → v1.33.30`. Fixes an unconditional panic when `~/.aws/config` contains a single `"`. We call `config.LoadDefaultConfig` in `newS3Client` (`pkg/io/providers/aws.go:65`), so we exercise this path directly. Taking the fix is a net positive; it cannot regress us (panic → error handling).

- **Smithy-go v1.28.11 → v1.29.0:** Fixes `rpcv2cbor` corpus issues, `ec2query`/`awsquery` schema-serde, typo fix, plus `generate schemas as statically initialized package-level variables (#749)` — a codegen optimization that produces compact static schema tables (3.4× smaller: 221 MB → 65 MB across 473 files). Pulled in via `aws-sdk-go-v2 v1.49.1 → smithy-go v1.29.0` (`#3668`). No exported API change; the SDK then regenerated clients with `Regenerate clients with compact static schema codegen (#3672)` (`2026-12-08` batch) — codegen-only, no runtime behavior change.

- **Service/S3 and other service bumps (v1.117.1 → v1.118.1, sts v1.54.0 → v1.56.1, sso/ssooidc, etc.):** `Update API model`, `Update endpoints model`, `Regenerated Clients` — routine AWS API model refreshes. No breaking API removals; the S3 client surface we use (`s3.NewFromConfig`, `s3blob.OpenBucketV2`, `RequestChecksumCalculation` passthrough) is unchanged.

- **Indirect internals** (`configsources`, `endpoints/v2`, `v4a`, `accept-encoding`, `checksum`, `presigned-url`, `s3shared`, `eventstream`, `ec2/imds`): patch bumps in lockstep with the main release train; no standalone changelog entries — they track the same regenerated-client batch.

**Exposure verdict — light:**

- Heavy vs light: **light**. Single production consumer (`pkg/io/providers`), not on the hot path for most prow jobs (only when S3 storage is configured).
- Sensitive vs not: moderately sensitive (credential/TLS handling) but the changelog touches are **outside** our exercised surface except the panic fix, which we do exercise and which improves robustness.
- Risk of behavior change landing in our code: low. The only behavioral fix (config panic) is a strict improvement; the rest is API model regeneration and smithy codegen size optimization.

### 5. Take

**Safe to merge.** All four direct bumps (+ transitive family) are ~2 weeks old, no CVEs, narrow import surface, and the changelog is panic-fix + API model refresh + codegen size win with no breaking changes. No reason to wait for additional soak.

---

*Generated for PR #1132 at head 9a76366, base b8e11f0. No project code changes to review.*

## Dependency followups

No followup opportunities identified for this bump. Modules examined (old→new in `go.mod`):

- `github.com/aws/aws-sdk-go-v2` v1.49.0→v1.49.1
- `github.com/aws/aws-sdk-go-v2/config` v1.33.25→v1.33.30
- `github.com/aws/aws-sdk-go-v2/credentials` v1.21.7→v1.21.11
- `github.com/aws/aws-sdk-go-v2/service/s3` v1.117.1→v1.118.1
- `github.com/aws/smithy-go` v1.28.11→v1.29.0 (indirect)
- plus 13 further indirect AWS family members (eventstream, ec2/imds, configsources, endpoints/v2, v4a, accept-encoding, checksum, presigned-url, s3shared, signin, sso, ssooidc, sts)

Changelog between old and new consists of: config panic fix (#3659), smithy-go schema-serde fixes + compact static schema codegen (#749/#3672), and routine AWS API model / endpoints model regenerations. No deprecated API we call, no improved replacement for `config.LoadDefaultConfig` / `credentials.NewStaticCredentialsProvider` / `s3.NewFromConfig` / `awshttp.NewBuildableClient` / `UsePathStyle` / `BaseEndpoint` / `RequestChecksumCalculation` usage in `pkg/io/providers/aws.go:27-108`, and no new feature applicable to our single S3 storage wrapper. The `hack/tools/go.mod` AWS modules are indirect (via `ecr-login`) and similarly unaffected.

Recorded: 2026-12-22 — 0 candidates, 0 accepted.
