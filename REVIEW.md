---
pr: kubernetes-sigs/prow#1050
title: "chore(deps): bump github.com/tektoncd/pipeline from 1.16.0 to 1.18.0"
head_sha: 7964ea2d93fbd48ee9e83506b011ad5e969234c1
base: main
reviewed_at: 2026-11-02T13:32:24Z
verdict: request-changes
---

# Review

## Verdict

The dependency bump itself is low-risk and worth taking, but the PR cannot merge as-is: the induced `go` directive bump turns on a Go 1.27 vet check that fails on pre-existing code in `pkg/jira`, leaving three required CI jobs red.

This is a dep-only PR (`go.mod`, `go.sum`): a direct bump of `github.com/tektoncd/pipeline` v1.16.0 to v1.18.0, which also forces `go 1.26.4` to `go 1.27.3` because Tekton 1.18.0 requires it. Prow only consumes Tekton's API types and generated clients, no changelog behavior in sensitive or hot paths lands in code Prow executes, and the bump neither fixes nor introduces any OSV/govulncheck finding. The blocker is mechanical: with the module at language version 1.27, `go test`'s built-in vet and golangci-lint now reject `%w` wrapping a `*JiraError` in tests, which is why `pull-prow-unit-test`, its race-detector sibling, and `pull-prow-verify-lint` fail.

## What this PR does

- Bumps `github.com/tektoncd/pipeline` from v1.16.0 to v1.18.0 (direct; Tekton Pipeline API types embedded in `ProwJobSpec` and job config, plus the in-tree generated clientset/informers/listers).
- Raises the `go` directive from 1.26.4 to 1.27.3, which is mandatory because Tekton 1.18.0's `go.mod` declares `go 1.27.3`; `.go-version` was already 1.27.3, so the CI toolchain is unchanged.
- Pulls the usual tidy churn: `github.com/google/cel-go` v0.31.0 is replaced by `cel.dev/cel-go` v0.32.0, `spiffe/go-spiffe/v2` v2.8.1 to v2.9.0, `k8s.io/kube-openapi` pseudo-version 2026-07-21 to 2026-08-21, and require-block regrouping. No other direct dependency changes.
- Adds no project code: `git diff --stat` shows only `go.mod` (139 changed lines) and `go.sum` (16 lines), 76 insertions and 79 deletions in total.

## Findings

### [blocking] `go 1.27.3` enables a vet check that fails in `pkg/jira`, breaking three CI jobs
- where: `pkg/jira/jira_test.go:42-59`
- concern: With the module's language version at 1.27, the `printf` analyzer flags `%w` wrapping `*JiraError` even though `JiraError` implements `error` on a value receiver. `go test ./pkg/jira/...` fails at head under go1.27.3 but passes with the base `go.mod` (1.26.4) on the same source, so the failure is caused by this PR's directive bump, not by Tekton. It is visible as `pull-prow-unit-test`, `pull-prow-unit-test-race-detector-nonblocking`, and `pull-prow-verify-lint` failures. `//nolint` will not help because `go test` runs its own vet; the code has to be made consistent (for example, move `JiraError.Error` to a pointer receiver) in this PR or in a prerequisite that lands first.
- excerpt: |
    if code := JiraErrorStatusCode(fmt.Errorf("This is a wrapped error: %w", err)); code != 400 {
        t.Errorf("status code of wrapped JiraError is %d; expected 400", code)
    }
    ...
    if body := JiraErrorBody(fmt.Errorf("This is a wrapped error: %w", err)); body != "something went wrong" {
        t.Errorf("body of wrapped JiraError is `%s`; expected `something went wrong`", body)
    }

## Resolved

None.

## Checked

- `go mod tidy -diff` is empty; the manifest is tidy.
- No struct fields changed in `github.com/tektoncd/pipeline/pkg/apis/pipeline/v1` between 1.16.0 and 1.18.0; the only type-level addition is the `ContinueAndFail` value of `OnErrorType`, so JSON compatibility with stored ProwJobs and job config is intact.
- Tekton's controller/webhook-internal changes (bundle truncation fix, PVC cleanup, pod-event surfacing behind a disabled alpha flag, Windows script here-string hardening, resolver enqueueing) are not exercised by Prow, which consumes only the API types and clientset.
- The new immutable-controller-label admission check does not affect Prow: `cmd/pipeline/controller.go:337` updates only `spec.status`, leaving labels unchanged.
- OSV: `GO-2023-1901` (CVE-2023-37264) affects both 1.16.0 and 1.18.0 and has no fixed version, so it is pre-existing and not addressable by this bump; it is a Tekton-controller validation issue, and Prow never runs the controller.
- `govulncheck` (base vs. head, both with the Go 1.27.3 toolchain the repo requires): identical 53 findings, no delta. That is 48 package/module-level hits for GO-2023-1901, plus pre-existing unrelated `GO-2026-5932` (`x/crypto/openpgp` unmaintained) and `GO-2026-6860`/`GO-2026-6866` (`x/net/html`, fixed in v0.62.0 while the module is at v0.61.0). The bump fixes no advisories and introduces none.
- The dep bump does not break compilation: `govulncheck` type-checks the whole module successfully, and `pkg/config/...`, `pkg/apis/prowjobs/v1/...`, `cmd/pipeline/...`, and `pkg/pipeline/...` tests pass at head.
- Freshness: v1.18.0 was tagged 2026-10-26T12:45:28Z (7 days ago) and the GitHub release was published 2026-10-29T19:38:39Z (4 days ago). It is a real tag, not a pseudo-version, and the current LTS line; 1.16 has been moved to EOL. This is on the fresh side of the soak window.
- The `go` directive bump is not optional: the main module's `go` line must be >= every dependency's, and Tekton 1.18.0 declares 1.27.3. The Go 1.27.3 move also carries Tekton's cited fix for CVE-2026-111943, although that applies to Tekton's published images rather than to Prow builds.

## Open questions

- Do you want to fold the `pkg/jira` vet fix into this dependabot PR, or land it separately first and have dependabot rebase?
- Given the release is only 4 days old, is waiting a few more days (or taking 1.17.1 first) preferable to merging 1.18.0 immediately?
- Should the pre-existing `golang.org/x/net` v0.61.0 vulnerabilities (fixed in v0.62.0) get their own bump PR?
