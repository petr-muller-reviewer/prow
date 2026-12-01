---
issue: kubernetes-sigs/prow#650
title: "tide: obsolete batch ProwJobs not aborted when a new batch supersedes them"
repo: kubernetes-sigs/prow
reporter: "@Prucek"
opened: 2026-03-11
category: Feature request (reclassified from bug)
component: "Tide — pkg/tide/"
verdict: LEGITIMATE
effort: "Level 2 — Moderate"
state: open
labels: area/tide, kind/feature
triaged_at: 2026-11-30T19:17:58Z
refresh_log:
  - previous: "2026-06-09"
    summary: "k8s-triage-robot applied lifecycle/stale; help-wanted removed. No substantive new information."
  - previous: "2026-06-09T15:13:53Z"
    summary: "k8s-triage-robot applied lifecycle/rotten (30 days after stale, no response). Still open, no substantive new information."
  - previous: "2026-07-26T23:18:05Z"
    summary: "Issue remains open with unchanged labels and no comments. Open PR #744 proposes the previously recommended superseded-batch abort; a separate OpenShift release cross-reference is unrelated."
  - previous: "2026-10-10T15:20:21Z"
    summary: "lifecycle/rotten removed after /remove-lifecycle rotten; new cross-reference to complementary non-Tide presubmit issue #1078 (WIP draft #1080); maintainer thread confirmed batch abort is wanted and leaned default-on. PR #744 unchanged."
advice:
  advised_at: 2026-11-30T19:17:58Z
  based_on_triaged_at: 2026-11-30T19:17:58Z
---

# Triage: Issue #650

`tide`: obsolete batch ProwJobs not aborted when a new batch supersedes them

[View on GitHub](https://github.com/kubernetes-sigs/prow/issues/650)

## Overview

| Field     | Value                                                  |
|-----------|--------------------------------------------------------|
| Reporter  | [@Prucek](https://github.com/Prucek)                  |
| Opened    | 2026-03-11                                             |
| Category  | Feature request (reclassified from bug)                |
| Component | Tide — `pkg/tide/`                                     |

**Since previous triage (2026-06-09):**
- `k8s-triage-robot` applied `lifecycle/stale` at 2026-06-09T14:23:49Z (90 days of inactivity). The `help-wanted` label is no longer present.
- No substantive comments, no linked PRs, no cross-references.

**Since previous triage (2026-06-09T15:13:53Z):**
- `k8s-triage-robot` applied `lifecycle/rotten` at 2026-07-09T14:33:28Z (30 days of inactivity since `lifecycle/stale`). Per the bot's stale/rotten/close policy, the issue will be auto-closed after another 30 days of inactivity unless someone comments `/remove-lifecycle rotten`.
- No substantive comments, no linked PRs, no cross-references. Issue remains open.

**Since previous triage (2026-07-26T23:18:05Z):**
- Issue remains open with the same labels (`area/tide`, `kind/feature`, `lifecycle/rotten`); no new issue comments were posted.
- Open [kubernetes-sigs/prow#744](https://github.com/kubernetes-sigs/prow/pull/744), authored by @carterpewpew and updated 2026-09-18, says `Fixes #650`. It lists Tide-created batch ProwJobs for the same org/repo/branch regardless of base SHA and aborts stale ones before selecting a new batch, matching the recommended Approach 3. It adds an opt-out config and coverage for aborting old while retaining current-base jobs.
- A 2026-09-22 cross-reference by `coderabbitai[bot]` points to merged [openshift/release#85675](https://github.com/openshift/release/pull/85675), which only changes OpenShift `oc-mirror` Tide configuration and is unrelated to this issue.

**Since previous triage (2026-10-10T15:20:21Z):**
- `/remove-lifecycle rotten` by @petr-muller at 2026-10-10T15:21:57Z; the bot removed `lifecycle/rotten` seconds later. Current labels are `area/tide`, `kind/feature` (no lifecycle label).
- @oshoval cross-referenced open [kubernetes-sigs/prow#1078](https://github.com/kubernetes-sigs/prow/issues/1078) ("Stale queued presubmits run after the base advances") on 2026-11-18T19:31:52Z. That issue covers a different, complementary mechanism: a Plank-level opt-in that refreshes a queued presubmit's base before it starts, prototyped in WIP draft [#1080](https://github.com/kubernetes-sigs/prow/pull/1080) (`pkg/plank/reconciler.go`). It does not abort Tide batch ProwJobs.
- On 2026-11-23 @jmguzik asked whether to proceed given #1078's active work; @oshoval replied the issues are complementary, @jmguzik said the reference was in the wrong place, and @oshoval asked whether #1080 affects Tide jobs too. On 2026-11-30T14:28:18Z @petr-muller answered that aborting a batch job whose result is useless is "definitely" wanted, and that he leans toward making it the default ("I'd say yes but there may be some nuances I'm missing").
- [kubernetes-sigs/prow#744](https://github.com/kubernetes-sigs/prow/pull/744) is unchanged: still open, last updated 2026-09-18T06:30:36Z, a single commit, and no reviews.

When the base branch SHA advances (merge, manual or via Tide), Tide starts a new batch without aborting ProwJobs from the previous batch. The old ProwJobs continue running to completion even though their results are no longer relevant, wasting CI resources. The reporter provided a real-world example from Azure/ARO-HCP where a manual merge caused a third parallel batch to start.

## Root Cause

**In one sentence:** `dividePool()` queries ProwJobs using a cache index keyed by `org/repo:branch@baseSHA`. When baseSHA advances, old batch ProwJobs vanish from the query results — Tide can't see them, sees `batchPending == 0`, and triggers a fresh batch.

### How it happens

baseSHA advances → `dividePool()` queries new SHA → old batch ProwJobs invisible → `accumulateBatch()` returns empty → `takeAction()`: batchPending == 0 → new batch triggered

Old batch ProwJobs continue running on the cluster, orphaned. Their results will never be used.

### Contributing factors

- `TerminateOlderJobs` in `pkg/pjutil/abort.go:64` **explicitly excludes batch jobs** — Plank won't clean them up
- No state is persisted between sync iterations — Tide has no memory of previous baseSHAs
- The cache index (`cacheIndexFunc` at `tide.go:2082`) keys on baseSHA — no way to find stale-SHA jobs

## Code Map

| Function             | Location             | Role                                                        |
|----------------------|----------------------|-------------------------------------------------------------|
| `Sync()`             | `tide.go:531-623`    | Main sync loop, runs periodically                           |
| `dividePool()`       | `tide.go:1864-1909`  | Partitions PRs into subpools, queries ProwJobs by current baseSHA |
| `syncSubpool()`      | `tide.go:1721-1790`  | Syncs a single org/repo/branch subpool                      |
| `accumulateBatch()`  | `tide.go:937-1038`   | Classifies batch ProwJobs into pending/success              |
| `takeAction()`       | `tide.go:1483-1526`  | Decides action; triggers batch when `batchPending == 0`     |
| `trigger()`          | `tide.go:1425-1466`  | Creates ProwJob objects with current baseSHA                |
| `cacheIndexFunc()`   | `tide.go:2082-2095`  | Indexes ProwJobs by `org/repo:branch@baseSHA`               |

### Existing abort mechanisms

| Mechanism                    | Location                | Handles batches?                                      |
|------------------------------|-------------------------|-------------------------------------------------------|
| `pjutil.TerminateOlderJobs()`| `abort.go:58-122`      | No — explicitly excluded at line 64                   |
| `trigger.abortAllJobs()`     | `pull-request.go:170-199` | Yes, but triggered by PR events, not Tide          |
| `plank.terminateDupes()`     | `reconciler.go:444-451`| No — calls TerminateOlderJobs                         |
| `plank.syncAbortedJob()`     | `reconciler.go:783-804`| Yes — handles cleanup of any aborted job               |

### Test coverage gaps

- `TestAccumulateBatch` (`tide_test.go:89-308`) — does NOT test baseSHA change scenarios
- `TestDividePool` (`tide_test.go:933-1122`) — does NOT test what happens when baseSHA advances with pending batches
- `TestTerminateOlderJobs` (`abort_test.go:123`) — explicitly confirms batch jobs are NOT terminated

## Proposed Solutions

### Approach 1: Abort stale batches in dividePool/syncSubpool

After querying ProwJobs by current baseSHA, also query for batch ProwJobs with stale baseSHAs for the same org/repo/branch and abort them.

- **Pros:** Directly addresses the issue at the source; cleanup happens early in sync cycle
- **Cons:** Additional ProwJob query per subpool; breaks `dividePool()` read-only role

### Approach 2: Extend TerminateOlderJobs to include batch jobs

Remove the batch job exclusion in `abort.go:64` so Plank automatically aborts stale batch jobs.

- **Pros:** Minimal code change; leverages existing abort infrastructure
- **Cons:** Digest comparison may not suit batch jobs; exclusion was intentional — reason unknown

### Approach 3: Abort stale batches in takeAction before triggering (Recommended)

Before triggering a new batch, query for batch ProwJobs with stale baseSHAs for the same org/repo/branch and set them to `AbortedState`. Plank's `syncAbortedJob()` handles cleanup.

- **Pros:** Clear intent: abort old → trigger new; follows established abort pattern; no changes to `dividePool()` semantics; can be made configurable
- **Cons:** May need new cache index; only cleans up when new batch is about to start

### Key implementation considerations

1. Need a way to query batch ProwJobs by org/repo/branch *without* baseSHA — either a new index or a broader list query
2. Abort should set `Status.State = AbortedState` following the established pattern — Plank handles pod cleanup
3. Consider whether to abort on every sync or only when triggering a new batch
4. Configurability: some deployments may want stale batches to complete

## Effort Assessment

**Level 2 — Moderate (help-wanted)**

Well-defined problem with established abort patterns to follow. Moderate scope (2-4 files, ~100-200 LOC) but requires understanding Tide's batch lifecycle and ProwJob indexing.

| Factor             | Assessment                                                | Level |
|--------------------|-----------------------------------------------------------|-------|
| Scope              | 2-4 files, 100-200 LOC                                   | 2-3   |
| Complexity         | Abort pattern well-established; main challenge is index query | 2     |
| Required expertise | Tide sync loop, cache indexes, controller-runtime         | 2-3   |
| Clarity            | Well-defined problem and solution                         | 1-2   |
| Testing            | Follow existing patterns, add baseSHA-change scenarios    | 2     |
| Backwards compat   | Minor — changes behavior for stale jobs only              | 1-2   |
| Arch alignment     | Follows established abort pattern exactly                 | 1-2   |
| External deps      | None                                                      | 1-3   |

## Draft Comment

The root cause is in Tide's `dividePool()` function, which queries ProwJobs using a cache index keyed by `org/repo:branch@baseSHA`. When baseSHA advances, old batch ProwJobs no longer match the index and become invisible to subsequent sync iterations. `takeAction()` then sees `batchPending == 0` and triggers a fresh batch, while the old one continues running to completion. In effect, the old batch ProwJobs are orphaned — still consuming CI resources but with results that Tide will never use.

Prow already has a well-established pattern for aborting superseded jobs: `pjutil.TerminateOlderJobs()` in `pkg/pjutil/abort.go` does exactly this for presubmit jobs, and Plank's `syncAbortedJob()` handles the cleanup (pod deletion, marking complete). However, `TerminateOlderJobs` explicitly excludes batch jobs (line 64). The fix would involve either removing that exclusion (if batch job digest comparison works correctly for this case) or adding batch-specific abort logic in Tide itself — for example, querying for batch ProwJobs with stale baseSHAs before triggering a new batch and setting them to `AbortedState`.

`/help-wanted`

## Contributor Guide

### Files to review before starting

- `pkg/tide/tide.go` — `dividePool()`, `takeAction()`, `trigger()`, `accumulateBatch()`
- `pkg/pjutil/abort.go` — `TerminateOlderJobs()` — the established abort pattern
- `pkg/plank/reconciler.go` — `syncAbortedJob()` — how aborted jobs are cleaned up
- `pkg/tide/tide_test.go` — `TestAccumulateBatch`, `TestDividePool` — existing test patterns

### Tests to write

- baseSHA changes with pending batch → old batch aborted, new batch triggered
- Multiple stale batches from sequential baseSHA advances → all aborted
- Configuration to disable abort behavior (if config option added)
- Full sync cycle with baseSHA advance (integration-style)

### Caveats

- The `TerminateOlderJobs` batch exclusion at `abort.go:64` was intentional. Investigate before removing.
- Consider abort-on-every-sync vs. abort-only-before-new-batch. Every-sync is more aggressive but prevents orphans when no new batch is needed.
- Some deployments may want stale batches to complete (artifacts beyond merge gating). Config option could address this.

## Findings

### [related-pr] Proposed fix for superseded batches is in flight
- ref: kubernetes-sigs/prow#744
- relevance: The open PR adds a base-SHA-independent query for Tide batch ProwJobs on the same branch and aborts stale jobs before triggering a replacement batch, matching the previously recommended approach; review/track it for correctness and merge progress.

### [related-issue] Non-Tide queued-presubmit analogue is tracked separately
- ref: kubernetes-sigs/prow#1078
- relevance: The open issue and its WIP draft PR #1080 solve stale *queued presubmits* by refreshing their base in Plank; @oshoval describes it as complementary to this issue's Tide batch abort, and the 2026-11-30 maintainer thread confirmed both are wanted. It does not address Tide batch lifecycle, so it is not a duplicate or an alternative fix.

## Next steps

- Review and track [kubernetes-sigs/prow#744](https://github.com/kubernetes-sigs/prow/pull/744), which directly addresses the diagnosed cause. It has had no review activity since 2026-09-18T06:30:36Z; nudge the author or request review.
- The config default is aligned with the maintainer's stated preference: PR #744 reads `abort_superseded_batch_jobs` as default `true` (opt-out), matching @petr-muller's 2026-11-30 "I'd say yes" on default-on.
- Keep [#1078](https://github.com/kubernetes-sigs/prow/issues/1078)/[#1080](https://github.com/kubernetes-sigs/prow/pull/1080) on their own track: they change Plank presubmit refresh, not Tide batch selection, so no duplicate work is needed here.

## Advice

### Label state is settled

`lifecycle/rotten` was removed on 2026-10-10T15:21:57Z via `/remove-lifecycle rotten`; the issue now carries only `area/tide` and `kind/feature`. No further label change is needed while PR #744 is in flight.

### Review and track PR #744

PR #744 remains open and unchanged since 2026-09-18T06:30:36Z, with no reviews. Its change follows the previously recommended approach, including a default-on `abort_superseded_batch_jobs` config. Nudge the author or request review, then follow its checks.

```sh
gh pr view 744 --repo kubernetes-sigs/prow
gh pr diff 744 --repo kubernetes-sigs/prow
```

### Leave #1078/#1080 to their own track

They implement a Plank-side queued-presubmit base refresh, not Tide batch aborting. @petr-muller's 2026-11-30 comment already clarified the relationship in the thread, so no further action is needed here.
