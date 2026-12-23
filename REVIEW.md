---
pr: kubernetes-sigs/prow#674
title: "tide: skip unmergeable PRs instead of retrying indefinitely"
head_sha: d6d08d0b2b40c9ef3fee39d3886a44be0c993f23
base: main
reviewed_at: 2026-12-23T16:00:07Z
verdict: approve
refresh_log:
  - from: 910f6c95a54b8370a167f1b8453ce1d53cb08ac5
    to: d6d08d0b2b40c9ef3fee39d3886a44be0c993f23
    summary: "Author addressed both should-fix findings: batch-merge path now filters/records exclusions, and TTL-based expiry was replaced with a sync-cycle counter aged unconditionally every Sync(), closing the unbounded-growth gap."
  - from: d6d08d0b2b40c9ef3fee39d3886a44be0c993f23
    to: d6d08d0b2b40c9ef3fee39d3886a44be0c993f23
    summary: "No new commits. A second-pass code review (with a working Go toolchain) found two should-fix gaps the prior pass missed: the serial-trigger gate still tests unfiltered `successes`, and the pre-existing-batch merge path never consults the exclusion set. Verdict downgraded approve -> request-changes; the prior 'Resolved: batch-merge path' entry was only partially correct."
  - from: d6d08d0b2b40c9ef3fee39d3886a44be0c993f23
    to: d6d08d0b2b40c9ef3fee39d3886a44be0c993f23
    summary: "No code changes; PR remains open. k8s-triage-robot posted a lifecycle/rotten inactivity notice on 2026-10-17; no inline comments or reviews were added."
  - from: d6d08d0b2b40c9ef3fee39d3886a44be0c993f23
    to: d6d08d0b2b40c9ef3fee39d3886a44be0c993f23
    summary: "Recorded removal of lifecycle/rotten, confirmed both scheduling findings, and corrected the serial test example, batch retry conditions, and exclusion timing."
previous_gate:
  decision: hold
  gated_at: 2026-10-28T00:56:46Z
  gated_head_sha: d6d08d0b2b40c9ef3fee39d3886a44be0c993f23
  reviewed_head_sha: d6d08d0b2b40c9ef3fee39d3886a44be0c993f23
---

## Gate

The October 28 gate recommended holding `d6d08d0b2` for two scheduling gaps, both related to @petr-muller's April 1 and 4 feedback on earlier filtering. The findings walkthrough superseded that hold. Both gaps remain reproducible by inspection and are recorded as follow-ups.

The earlier gate found no API, configuration, or data format changes. Cycle-based tracking, recording individual batch errors, and the map key and cleanup feedback were addressed. The gate also noted that the PR description referred to a five-minute TTL, whereas the implementation counts sync attempts. The test results in **Checked** are from the earlier review.

## Verdict

**Approve.** Tide can advance to another PR that is ready to merge after GitHub rejects the first one. Serial presubmit scheduling and retries of an already successful batch retain existing limitations. Both can be addressed in follow-ups.

## What this PR does
- Addresses #673: before this change, `takeAction()` could pick the same successful PR every sync, using the lowest PR number within the highest eligible priority. If GitHub kept returning `UnmergablePRError` for that PR, other PRs in its subpool could stay blocked.
- Adds `syncController.mergeExclusions map[string]int` keyed by `org/repo#number@sha`, with `excludeFromMerge`/`isExcludedFromMerge`/`filterExcludedFromMerge` (mutex-guarded).
- `isUnmergableError()` unwraps `*mergeFailure` → `mergeErr.err` → `fmt.Errorf`-wrapped `github.UnmergablePRError` via `errors.As`.
- `takeAction()` filters `successes` through `filterExcludedFromMerge` before `pickHighestPriorityPR`, and calls `excludeFromMerge` when `mergePRs` returns an unmergeable error; `pickBatch` filters candidates too, and `excludeUnmergablePRsFromBatch` records per-PR exclusions after a failed batch merge.
- Entries age via `ageMergeExclusions()`, called once per `Sync()`; `mergeExclusionSyncs = 3`. SHA-scoped key means a new push auto-clears the exclusion without waiting for it to age out.

Since previous review: no new commits (`head_sha` unchanged). A second review pass was run with a working Go toolchain (`go test ./pkg/tide/...` and `go vet ./pkg/tide/` both pass — the first pass could not execute either).
- Two new `should-fix` findings, both in `takeAction`: the serial-trigger gate and the pre-existing-batch merge path each still operate on unfiltered data, so an excluded PR can still block other PRs.
- The prior "Resolved — batch-merge path bypassed the exclusion filter" entry is downgraded to partially resolved: `pickBatch` selection and post-failure exclusion recording were fixed, but merging an already-successful batch was not.
- Verdict downgraded from `approve` to `request-changes`.

Since previous review: no code changes (`head_sha` is unchanged), and the PR remains open.
- On 2026-10-17, `k8s-triage-robot` posted a `lifecycle/rotten` inactivity notice. No inline comments or reviews were added.

Since previous review: the head is still `d6d08d0b2` and the PR remains open.

- On 2026-10-28 at 00:56:29 UTC, `petr-muller` requested removal of `lifecycle/rotten`. `kubernetes-prow[bot]` removed the label at 00:56:31 UTC. [PR comment](https://github.com/kubernetes-sigs/prow/pull/674#issuecomment-6457749118)
- There were no new inline comments or submitted reviews. Static inspection confirmed both open scheduling findings and clarified their conditions and the exclusion timing.

## Findings

The findings walkthrough left no changes requested for this PR. The two scheduling findings and two optional cleanups are listed under **Followups**.

- **Aging during failed or blocked syncs** (`pkg/tide/tide.go:670`). Revisit if consuming the countdown without a scheduling opportunity causes a problem in practice.
- **Debug logging for each skip** (`pkg/tide/tide.go:588`). Keep it at `Debug`. The first rejection already logs a warning at `pkg/tide/tide.go:1720`.
- **Repeated traversal of `mergeFailure.errs`** (`pkg/tide/tide.go:599`, `pkg/tide/tide.go:622`). Drop the cleanup. Error matching needs the error, and excluding batch members also needs the PR number.
- **Configuration and metrics for the exclusion window** (`pkg/tide/tide.go:519`). Defer both. Add configuration if operators need to tune the window.

## Resolved

### [was should-fix] Exclusion map entries for abandoned PRs were never cleaned up
- Fixed in `d6d08d0b2` by switching from lazy wall-clock expiry to a sync-cycle counter: `ageMergeExclusions()` is called once per `Sync()`, decrementing (and deleting at zero) every entry regardless of whether it is looked up again. A PR that never resurfaces in `successes` (closed, abandoned, loses labels) is cleaned up within `mergeExclusionSyncs` cycles. `excludeFromMerge` additionally drops the PR's prior-SHA entries on re-exclusion. Covered by `TestMergeExclusionAging`.

### [partially resolved, was should-fix] Batch-merge path bypassed the exclusion filter
- Fixed in `d6d08d0b2` for two of three sub-paths: `pickBatch` now runs candidates through `filterExcludedFromMerge()` before batch selection, and `excludeUnmergablePRsFromBatch()` inspects a failed batch merge's per-PR errors and excludes only the PR(s) that returned `UnmergablePRError`, leaving batch-mates alone. Covered by `TestTakeActionExcludesPRThatFailsInBatch` and `TestPickBatchExcludesMergeExcludedPR`.
- Retrying an already successful batch remains a follow-up. The earliest refresh had marked this finding fully resolved.

## Checked
- `go test ./pkg/tide/...` and `go vet ./pkg/tide/` both pass (the previous review pass had no Go toolchain and relied on static tracing only).
- Full error-unwrap chain traced end-to-end: `tryMerge()` wraps `github.UnmergablePRError` as `fmt.Errorf("PR is unmergable...: %w", err)` → `GitHubProvider.mergePRs()` wraps into `&mergeFailure{errs: []mergeErr{...}}` → `isUnmergableError()` type-asserts `*mergeFailure`, recurses into `me.err`, falls back to `errors.As`. Matches the actual runtime error shape.
- `errors.As` works against `github.UnmergablePRError` (value receiver on `Error()`), and correctly does *not* match the distinct `UnmergablePRBaseChangedError`, `UnauthorizedToPushError` or `MergeCommitsForbiddenError` types — the predicate is not overly broad.
- Key scheme is collision-safe: `o/r#1@` cannot prefix-match `o/r#12@`, so the prior-SHA cleanup loop in `excludeFromMerge` won't delete unrelated PRs' entries.
- A PR excluded during sync N starts at 3. Aging runs before selection, leaving 2 at N+1 and 1 at N+2. The entry is deleted before selection at N+3, so Tide can retry then. `TestMergeExclusionAging` checks the same countdown.
- SHA-keyed invalidation genuinely works: `filterExcludedFromMerge` checks the current `HeadRefOID`, so a force-push clears the exclusion immediately.
- `mergeExclusionsMu` is the correct primitive and correctly scoped: `syncSubpool` runs concurrently across org/repo/branch subpools, the map is genuinely shared, locking is flat (no nested acquisition between `filterExcludedFromMerge` and `isExcludedFromMerge`), and `syncController` is only used through a pointer so the added mutex introduces no copylock issue.
- `takeAction` only calls `mergePRs` with a single-element slice on the non-batch path, so `mergeFailure.errs` has exactly one entry there — no ambiguity about which PR triggered the exclusion.
- New tests (`TestTakeActionSkipsExcludedPRs`, `TestIsUnmergableError`, `TestMergeExclusionAging`, `TestExcludeFromMergeReplacesPriorSHA`, `TestTakeActionExcludesPRThatFailsInBatch`, `TestPickBatchExcludesMergeExcludedPR`) are structurally consistent with existing helpers; the two `takeAction` ones are genuine end-to-end regression tests, not unit tests of map internals.
- Feature is GitHub-only (Gerrit provider untouched), consistent with the PR's stated scope. No config/API/schema changes; all state is in-memory and lost on restart, so the change is drop-in and safely revertible.
- A claim surfaced during the first review that this PR also changes `mergeFailure`/`historyMessage`/`operatorError` redaction behavior, an `interface{}`→`any` signature, and removes two `Debug` log lines was checked against `gh pr diff 674` and found to be **false** — that code is pre-existing and untouched. Disregarded.

## Followups

PR #674 merged at `e1781e34452a5eb3e798e18064908a5e00849fde`. The five handoffs below were accepted in the follow-up walkthrough.

### Let Tide schedule serial presubmits while a successful PR is excluded

- Category: scheduling
- Necessity: should
- Mode: deliver
- Where: `pkg/tide/tide.go:1783`, `pkg/tide/tide.go:1814`, `pkg/tide/tide_test.go`

```text
In kubernetes-sigs/prow after PR #674, “tide: skip unmergeable PRs instead of retrying indefinitely” (merge commit e1781e34452a5eb3e798e18064908a5e00849fde), work from the merged default branch.

Update syncController.takeAction in pkg/tide/tide.go. It filters successes for a direct merge but still checks the original successes slice before triggering serial presubmits. Use the same exclusion-aware successes for both decisions. Preserve the conditions for pending serial jobs and pending batches, and keep the original test-state reporting.

Add a regression test in pkg/tide/tide_test.go with an excluded successful PR, a second PR with passing head contexts whose required serial presubmit must rerun against the current base, and no viable batch. Check that Tide triggers the second PR's presubmit while the first is excluded. Keep the existing behavior when an eligible success remains. Leave batch retry selection and exclusion timing to separate follow-ups.
```

### Honor exclusions when retrying a batch that already passed

- Category: scheduling
- Necessity: should
- Mode: deliver
- Where: `pkg/tide/tide.go:1155`, `pkg/tide/tide.go:1768`, `pkg/tide/tide.go:687`, `pkg/tide/tide_test.go`

```text
In kubernetes-sigs/prow after PR #674, “tide: skip unmergeable PRs instead of retrying indefinitely” (merge commit e1781e34452a5eb3e798e18064908a5e00849fde), work from the merged default branch.

Update existing successful batch selection in pkg/tide/tide.go. If a passing batch includes a PR with an active exclusion for the tested head SHA, skip the entire batch and let Tide consider other eligible work. Preserve batch ref validation and ensure that a subset never inherits the original batch's passing results. Keep the semantics of pending batch handling. Update the comment on excludeUnmergablePRsFromBatch to reflect where the exclusion is honored.

Add a regression test with a passing batch where no member merges and at least one returns UnmergablePRError. Keep the batch refs valid on the next sync and check that Tide skips that batch and advances other eligible work while the exclusion is active. Preserve the behavior for passing batches without excluded members. Keep serial presubmit scheduling and retry timing out of scope.
```

### Document the sync-based merge exclusion window

- Category: docs
- Necessity: could
- Mode: deliver
- Where: `pkg/tide/tide.go:585`, `pkg/tide/tide.go:637`, `site/content/en/docs/components/core/tide/config.md`

```text
In kubernetes-sigs/prow after PR #674, “tide: skip unmergeable PRs instead of retrying indefinitely” (merge commit e1781e34452a5eb3e798e18064908a5e00849fde), work from the merged default branch.

Clarify the mergeExclusionSyncs comment in pkg/tide/tide.go and add a short explanation to the Tide operator guide at site/content/en/docs/components/core/tide/config.md. Describe the behavior on the branch you are working from. At the merge of #674, a qualifying GitHub merge rejection puts that PR head on a countdown of three sync attempts. Tide ages the entry at the start of each sync, so two subsequent syncs skip the PR and it can be retried on the third. A new head SHA bypasses the old exclusion. Explain the relationship to sync_period without describing the delay as a fixed number of minutes.

The implementation and documentation should agree on when retries resume and how a new SHA affects them. Limit the change to the operator guide and relevant source comments.
```

### Back off after repeated merge rejections at the same SHA

- Category: retry policy
- Necessity: could
- Mode: deliver
- Where: `pkg/tide/tide.go:589`, `pkg/tide/tide.go:608`, `pkg/tide/tide.go:637`, `pkg/tide/tide_test.go`

```text
In kubernetes-sigs/prow after PR #674, “tide: skip unmergeable PRs instead of retrying indefinitely” (merge commit e1781e34452a5eb3e798e18064908a5e00849fde), work from the merged default branch.

Extend the exclusion state in pkg/tide/tide.go so repeated UnmergablePRError failures at the same head SHA increase the delay in sync cycles. Keep the current first delay and use a finite cap. Track failure history long enough for the next retry to count as a repeat, and bound how long stale history survives even if a PR never returns to the pool. A different head SHA must start fresh. Apply the same policy when an individual merge fails and when a batch reports the qualifying error for a member.

Test the first and repeated delays, the cap, a fresh SHA, and cleanup for a PR that leaves the pool. Keep the state in memory and update any timing documentation that lands before this change. Leave config knobs, new metrics, and changes to which errors qualify out of scope.
```

### Clarify the debug message when batch candidates are excluded

- Category: logging
- Necessity: could
- Mode: deliver
- Where: `pkg/tide/tide.go:1430`

```text
In kubernetes-sigs/prow after PR #674, “tide: skip unmergeable PRs instead of retrying indefinitely” (merge commit e1781e34452a5eb3e798e18064908a5e00849fde), work from the merged default branch.

Update pickBatch in pkg/tide/tide.go to distinguish two reasons it can return no candidates. If no PR is eligible for retesting, report that at Debug. If candidates were eligible but all were excluded after merge failures, report that instead. Keep the existing Debug entries for individual skips and preserve the candidate list and return behavior.

Check that the two cases produce accurate summaries and that a mixed candidate set still reaches normal batch selection with the eligible PRs. Keep the change limited to the batch selection messages and any control flow needed to distinguish them.
```
