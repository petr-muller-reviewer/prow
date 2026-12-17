---
pr: kubernetes-sigs/prow#1125
title: "pipeline: mark aborted jobs as done"
head_sha: dd562828453711efa2e96154d7c71007aed800c1
base: main
reviewed_at: 2026-12-10T19:12:41Z
verdict: approve
---

# Review

## Verdict
LGTM. Aborted Tekton ProwJobs now get a `CompletionTime`, the exact gate sinker uses to reclaim the job and its pods; the change matches Plank's `syncAbortedJob` and is idempotent. Remaining feedback is test hardening and small observability/doc polish, all non-blocking.

## What this PR does
- In the `cancelledState` branch of `reconcile`, after issuing PipelineRun cancellation, sets `newpj.Status.CompletionTime` when still zero and patches the ProwJob.
- Leaves state and description untouched; only the completion timestamp is added.
- Updates the existing `TestReconcile` aborted-job case to expect the completion time.
- Aligns the Tekton controller with Plank's `syncAbortedJob` / `SetComplete()` behavior.

## Findings

### [should-fix] Cancel-then-complete path is untested
- where: `cmd/pipeline/controller_test.go:405-421`
- concern: The updated case has no `observedPipelineRun`, so `p` is nil and `cancelPipelineRun` is skipped; only the completion time is asserted. The reported scenario — aborting a running job that has a PipelineRun — is not exercised, so the "cancel, then mark done" ordering is unverified.
- excerpt: |
    Status: prowjobv1.ProwJobStatus{
        State:   prowjobv1.AbortedState,
        BuildID: pipelineID,
    },
    ...
    expectedJob: func(pj prowjobv1.ProwJob, _ pipelinev1.PipelineRun) prowjobv1.ProwJob {
        pj.Status.CompletionTime = &now
        return pj
    },

### [should-fix] No idempotency or cancel-failure coverage
- where: `cmd/pipeline/controller.go:526-531`
- concern: Nothing pins that an aborted job which already has `CompletionTime` is left unchanged (the `IsZero()` short-circuit), or that a `cancelPipelineRun` failure returns before stamping completion. Both are the intended safeguards.
- excerpt: |
    if newpj.Status.CompletionTime.IsZero() {
        now := c.now()
        newpj.Status.CompletionTime = &now
        if _, err = c.patchProwJob(pj, newpj); err != nil {
            return fmt.Errorf("failed to mark aborted prowjob done: %w", err)
        }
    }

### [nit] Error omits the job key and the transition is not logged
- where: `cmd/pipeline/controller.go:530`
- concern: `failed to mark aborted prowjob done` omits `key`, unlike sibling errors (`get pipelinerun %s`, `nil PipelineRunSpec in ProwJob/%s`), and the success path logs nothing, so the transition is invisible when diagnosing sinker-cleanup issues.
- excerpt: |
    return fmt.Errorf("failed to mark aborted prowjob done: %w", err)

### [nit] Completion-time mutation lives in three places
- where: `cmd/pipeline/controller.go:425,526-531,577-580`
- concern: `abortDuplicatedProwJobs`, this new block, and `updateProwJobState` each set `CompletionTime` from `c.now()`. They agree today, but a shared helper would keep future terminal-state changes deliberately coupled.
- excerpt: |
    if newpj.Status.CompletionTime.IsZero() && !runningState(state) {
        now := c.now()
        newpj.Status.CompletionTime = &now
    }

### [nit] Comment omits the ordering rationale; stale `cancelledState` doc
- where: `cmd/pipeline/controller.go:524-525,611`
- concern: The comment explains the sinker dependency but not why completion is stamped only after cancellation (so sinker cannot delete the ProwJob and cascade-delete the PipelineRun before cancellation takes effect). The adjacent `cancelledState` doc says "aborted or errored" but the function only matches `AbortedState`.
- excerpt: |
    // Mark the job as done so sinker can clean it up. Without this,
    // an aborted job never gets a completion time and is never removed.

## Checked
- Matches Plank: `syncAbortedJob` marks aborted ProwJobs complete (`pkg/plank/reconciler.go:789`).
- Sinker only deletes ProwJobs/pods when `ProwJob.Complete()` (`cmd/sinker/main.go:357-467`); before this change aborted Tekton jobs stayed incomplete forever, so the ProwJob and its pods leaked.
- Duplicate aborts already set `CompletionTime` in `abortDuplicatedProwJobs`, so the new guard short-circuits them and avoids a redundant patch.
- `metav1.Time.IsZero()` has a pointer receiver and is nil-safe, so the guard does not panic on an unset `CompletionTime`.
- Uses `c.now()` instead of `ProwJob.SetComplete()` (which hardcodes `metav1.Now()`), keeping tests deterministic.
- Reporting is unaffected in practice: abort already changes state to `AbortedState`, and crier's `PrevReportStates` prevents re-reporting; completion time only feeds the latency metric.
- No config, flag, API, CRD, or RBAC changes; rollback is safe and controller/sinker can roll out independently.
- `go test ./cmd/pipeline/...`, `go build ./cmd/pipeline/...`, `go vet ./cmd/pipeline/...` pass, and `gofmt -l` is clean.

## Open questions
- `CompletionTime` is only set after `cancelPipelineRun` succeeds, so a persistently failing cancel keeps the job incomplete and retried. That looks deliberate (retry the cancel first), but worth confirming it is the intended ordering for cleanup.

## Followups

### tests: Harden aborted-job reconcile tests
- mode: probe
- necessity: should
- where: `cmd/pipeline/controller_test.go:405`

```
In kubernetes-sigs/prow, following PR #1125 ("pipeline: mark aborted jobs as done"), write throwaway probe tests for the Tekton pipeline controller's handling of aborted ProwJobs, then triage what they reveal. Work against the current main tree; do not modify production code unless a probe proves a real bug.

Target behaviours (in the table-driven tests in cmd/pipeline/controller_test.go, or a scratch test in the same package):
1. Aborted ProwJob + an existing PipelineRun whose Spec.Status is not CancelledRunFinally: reconcile must set the PipelineRun's Spec.Status to CancelledRunFinally AND set the ProwJob's Status.CompletionTime, in the same reconcile.
2. Aborted ProwJob that already has Status.CompletionTime: reconcile must not patch it again (idempotent; no repeated write / no overwrite).
3. Cancellation failure (the fake cancel path returns an error): reconcile must return the error and must NOT stamp CompletionTime on the ProwJob.
4. Aborted ProwJob with no PipelineRun present: reconcile must stamp CompletionTime.

For each case, run the probe and classify every failure as either a real implementation bug (the code violates the intended semantics above) or a wrong test expectation/mistake, with evidence (the assertion and the observed object).

Acceptance criteria: every behaviour above is exercised; each failure is classified with evidence; if a real bug is found, apply the minimal fix and nothing else; if none, leave the tree with no changes.

Scope guard: this is a probe — delete the probe tests before finishing (the deliverable is any bug found, never the tests). Do not fix test-only problems, style, or unrelated code. Report the failing case for each bug found so it can be turned into a regression test.
```

### tech-debt: Extract a shared "mark complete" helper
- mode: deliver
- necessity: could
- where: `cmd/pipeline/controller.go:425,526-531,577-580`

```
In kubernetes-sigs/prow, following PR #1125 ("pipeline: mark aborted jobs as done"), extract the duplicated "mark complete" logic in cmd/pipeline/controller.go into one helper.

Current duplication: Status.CompletionTime is set from c.now() in three places — abortDuplicatedProwJobs (~line 425), the cancelledState branch of reconcile (~lines 526-531), and updateProwJobState (~lines 577-580).

Task:
- Add a small helper that sets Status.CompletionTime from the reconciler's injectable clock (c.now()) only when it is currently zero, e.g. func markComplete(c reconciler, pj *prowjobv1.ProwJob).
- Call it from all three sites so the "when to stamp completion" rule lives in one place.
- Preserve existing behavior exactly: same timestamps via c.now(), same IsZero() guard, same error wrapping and early returns.

Acceptance criteria:
- All three sites use the helper; no remaining direct Status.CompletionTime assignments for this rule in the package.
- go test ./cmd/pipeline/..., go build ./cmd/pipeline/..., go vet ./cmd/pipeline/... pass and gofmt -l cmd/pipeline/ is clean.
- The fake clock in TestReconcile still produces the expected timestamps.

Scope guard:
- Do not switch to ProwJob.SetComplete()/metav1.Now() (it bypasses the injectable clock).
- Do not change timestamp semantics, error messages, or control flow beyond the extraction.
- Do not refactor unrelated status handling or other packages.
```
