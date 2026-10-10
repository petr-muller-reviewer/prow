---
pr: kubernetes-sigs/prow#817
title: "plank: enforce pending timeout when build cluster is unreachable"
head_sha: e9b0c93495e6f8f5dcc81f4ae2716ad20b2b5eee
base: main
reviewed_at: 2026-10-05T21:46:43Z
verdict: request-changes
gate:
  decision: do-not-merge
  gated_at: 2026-10-05T21:45:04Z
  gated_head_sha: e9b0c93495e6f8f5dcc81f4ae2716ad20b2b5eee
  reviewed_head_sha: e9b0c93495e6f8f5dcc81f4ae2716ad20b2b5eee
refresh_log:
  - at: 2026-10-05T21:46:43Z
    old_sha: e9b0c93495e6f8f5dcc81f4ae2716ad20b2b5eee
    new_sha: e9b0c93495e6f8f5dcc81f4ae2716ad20b2b5eee
    summary: Recorded @petr-muller's non-substantive “bump (myself)” issue comment; no code or review changes.
---

# Review

## Gate

**Decision: do-not-merge.** The PR remains open at the exact reviewed head `e9b0c93495e6f8f5dcc81f4ae2716ad20b2b5eee`; no code changed. The blocking timeout regression and two test/behavior concerns recorded in the review remain in the current code. The added behavior affects existing Plank deployments using the default pending timeout.

### Findings disposition

- **Blocks merge — REVIEW.md, “Measure creation failures instead of total job age” (`pkg/plank/reconciler.go:468-475`):** The code still compares `PendingTime` with `PodPendingTimeout` and completes an old job after one non-4xx pod-start error. `PendingTime` is set when the job first becomes pending (`reconciler.go:753`), so one transient replacement-pod `Create` failure can terminate an otherwise long-running job. Track the failed-creation duration or require repeated failures, and add a regression test.
- **Hold until fixed — REVIEW.md, “Keep cache-wait failures separate from creation failures” (`pkg/plank/reconciler.go:467-475, 887-905`):** `startPod` can return an error after `Create` succeeds while waiting for the pod in cache; this caller applies the timeout to all non-4xx errors. Distinguish post-create cache-wait errors before completing the job.
- **Hold until tested — REVIEW.md, “Assert the expected state in the error test case” (`pkg/plank/controller_test.go:1814-1823`):** The expected-error case returns before checking the ProwJob state or pod count. Assert those outcomes even when `syncPendingJob` returns the expected error.
- **Non-gating feedback — @smg247:** The pending-timeout configuration duplication is addressed by `maxPodPendingTimeout` (`reconciler.go:859-865`). The separate suggestion to centralize error-state updates remains a maintainability cleanup; it does not change this decision.

### Activity since review

- @petr-muller added the issue comment “bump (myself)” at `2026-10-05T21:43:55Z`; there were no commits, reviews, or inline comments, and the comment contains no code feedback.

### Independent merge risk

- **Behavioral change:** Every Plank deployment using the default 10-minute `PodPendingTimeout` gets a new terminal-error path for an old pending job when its pod is missing and a non-4xx `startPod` error occurs. A transient replacement-pod creation failure can therefore terminate a running workload. This is not opt-in and the PR diff contains no release note; this risk overlaps the blocking finding.
- **API and configuration:** The PR changes no exported API, Kubernetes schema, flag, or configuration default.

### Gating list

- `pkg/plank/reconciler.go:468-475` — one transient pod-start error can complete an old job based on total job age.
- `pkg/plank/reconciler.go:467-475, 887-905` — a cache-wait error after successful pod creation can be treated as a failed creation.
- `pkg/plank/controller_test.go:1814-1823` — the expected-error test does not assert state or pod count.
## Verdict

Request changes. The new timeout can complete a long-running job after one transient pod recreation error, or even after pod creation succeeded but its cache update was slow. The new error-path test skips its state assertions.

## What this PR does

- Complete a pending ProwJob as errored when starting a missing pod returns a non-4xx error and the job's `PendingTime` exceeds `PodPendingTimeout`.
- Otherwise, continue returning the creation error for a retry.
- Extract `maxPodPendingTimeout` and add two tests with injected pod creation errors.

**Since previous review:**

- @petr-muller posted “bump (myself)” on the issue at `2026-10-05T21:43:55Z`; there were no code changes or new review feedback.

## Findings

### [blocking] Measure creation failures instead of total job age
- where: `pkg/plank/reconciler.go:468-473`
- concern: `PendingTime` is set once when the job moves from triggered to pending (`reconciler.go:753`); it is not the start of a creation failure. If a long-running job loses its pod and one replacement `Create` attempt hits a transient non-4xx error, this branch completes the job immediately once its age exceeds `PodPendingTimeout` (10 minutes by default). The old path returned the error and retried.
- excerpt: |
    if pj.Status.PendingTime != nil && r.clock.Since(pj.Status.PendingTime.Time) >= r.maxPodPendingTimeout(pj) {
        pj.SetComplete()
        pj.Status.State = prowv1.ErrorState
- fix: Track time since pod creation first failed, or require consecutive failures, and test a long-running job whose first replacement `Create` fails.

### [should-fix] Keep cache-wait failures separate from creation failures
- where: `pkg/plank/reconciler.go:467-473`
- concern: `startPod` can return an error after `client.Create` succeeds if the pod takes more than 10 seconds to appear in the informer cache (`reconciler.go:886-904`). This new branch treats that error as a failed creation and completes an older ProwJob while its pod may already be running. The completed job no longer reconciles that pod; this branch does not delete it either.
- excerpt: |
    if !isRequestError(err) {
        if pj.Status.PendingTime != nil && r.clock.Since(pj.Status.PendingTime.Time) >= r.maxPodPendingTimeout(pj) {
            pj.SetComplete()
- fix: Apply the timeout only to failures before `Create` succeeds, and cover a successful `Create` followed by a cache-wait timeout.

### [should-fix] Assert the expected state in the error test case
- where: `pkg/plank/controller_test.go:1814-1823`
- concern: The new `ExpectError` case returns before checking `ExpectedState` or `ExpectedNumPods`. It passes for any error, including one from another path, so it does not establish that a fresh job remains pending with no pod.
- excerpt: |
    if (err != nil) != tc.ExpectError {
        if tc.ExpectError {
            t.Fatalf("expected an error from syncPendingJob, but got none")
        } else {
            t.Fatalf("syncPendingJob failed: %v", err)
        }
    }
    if err != nil {
        return
    }
- fix: Assert the ProwJob state and pod count for the expected-error case before returning.

## Checked

- Compared PR head `e9b0c93495e6f8f5dcc81f4ae2716ad20b2b5eee` with merge base `7f8580d8da573bcb9e4fe716358d4c0ee1d24b38` against `upstream/main`; only `pkg/plank/reconciler.go` and `pkg/plank/controller_test.go` differ.
- `isRequestError` classifies connection failures as non-4xx, so the new branch is reachable when `client.Create` fails.
- The 4xx creation-error branch retains its previous completion behavior.
- `go test ./pkg/plank -run '^TestSyncPendingJob$' -count=1` passed.
- `git diff --check` passed for the PR diff.

## Open questions

- Can the timeout be based on the first failed creation attempt so a single failure during pod recreation cannot complete an old job?
- Can `startPod` distinguish a failed `Create` from a successful `Create` followed by a cache-wait timeout?
