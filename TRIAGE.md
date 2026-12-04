---
issue: kubernetes-sigs/prow#912
title: "tide fails to merge stacked PRs that use github's new stacked PR system"
state: open
labels:
main_sha: 0e0c9f8c6ecf15ede7c316d2161f0eb4f816f47a
triaged_at: 2026-12-04T13:08:55Z
verdict: accepted
---

# Triage

## Verdict

`accepted` — a confirmed bug in Tide's interaction with GitHub stacked PRs, with three independent root causes in discovery, pooling and merging. Not `ready-for-agent`: the fix needs a maintainer decision on stack semantics (does Tide merge a whole stack on one member?) before code is written; a usable downstream reference implementation exists for the merge half.

## What the issue reports

- Tide cannot merge a PR that belongs to GitHub's new stacked-PR system: the classic merge endpoint answers 403 "Merging stacked PRs via this endpoint is not supported. Use the asynchronous merge endpoint instead."
- `dobesv` (2026-08-31T19:37:47Z) confirmed the API never merges a single member — it merges the stack — which contradicts Tide's one-PR-per-merge-call model.
- Real-world scale: `PingCAP-QE/ci` stack `#5256` has 21 layers; the bottom PR (`#5255`) is the only one Tide can see or merge (`ti-community-infra/prow#38` problem statement, `#37` links `PingCAP-QE/ci#5254`).
- `dobesv` (2026-12-04T02:31:50Z): "could there be a workaround in the meantime where we could tell tide not to even try to merge stacked pull requests?" — unanswered.
- A maintainer scoping comment already splits the work into discovery, pooling and async-merge tracks and asks for a design doc before implementation.

## Findings

### [reproducibility] Classic merge endpoint rejects stacked PRs
- detail: `PUT /repos/{org}/{repo}/pulls/{n}/merge` returns 403 with `{"message":"Merging stacked PRs via this endpoint is not supported. Use the asynchronous merge endpoint instead."}`. Reproduced by the downstream fork against `PingCAP-QE/ci#5254` before they wrote their fix; no further repro is needed beyond a stacked PR in a Tide repos.
- evidence: issue body; `ti-community-infra/prow#37` description (403 body quoted); `PingCAP-QE/ci#5254`.

### [cause] Discovery misses non-bottom stack members
- detail: Tide's search query is built per org from `IncludedBranches`/`ExcludedBranches` as `base:"<branch>"` / `-base:"<branch>"` qualifiers. Only the bottom PR of a stack targets `main`; every layer above targets a synthetic intermediate branch that no query matches, so those PRs are invisible to Tide, not merely mis-pooled.
- evidence: `pkg/config/tide.go:710-745` (`constructQuery`; `-base:` at :735, `base:` at :738), `pkg/config/tide.go:657` (`OrgQueries`) at `main_sha`.

### [cause] Subpool partitioning splits stack members across pools
- detail: PRs are grouped by `org/repo:branch` into subpools and every status/blocker/merge decision is made per subpool. Even with discovery fixed, each stack layer lands in its own subpool keyed by its intermediate base branch, so Tide has no unit representing the stack.
- evidence: `pkg/tide/tide.go:1978` (`type subpool struct`), `:2010` (`poolKey`), `:643` (`dividePool` call site) at `main_sha`.

### [cause] Merge loop is one-PR-per-call and one stack member poisons the batch
- detail: `mergePRs` walks the batch serially, calling the synchronous `Merge()` per PR and sleeping 5s between successes "to give GitHub time to recalculate mergeability". The async endpoint (`PUT /pulls/{n}/merge-async` + job polling) merges the whole stack and returns a job UUID instead of a merge — a different call/response shape Tide has no support for. GitHub evaluates CI for stacked PRs against the *base of the stack*, not the parent branch, so the layers above also lack the required contexts (see next finding).
- evidence: `pkg/tide/github.go:385-440` (`mergePRs`) and `pkg/github/client.go:4428` (`client.Merge`) at `main_sha`.

### [cause] Merge failures are swallowed at Debug level
- detail: `log.WithError(err).Debug("Merge failed.")` means a stacked PR is retried on every sync forever with no error log and `error=null` in tide history, which is why the bug surfaced as "Tide never merges" rather than as a visible 403.
- evidence: `pkg/tide/github.go` inside `mergePRs` at `main_sha`; fixed downstream in `ti-community-infra/prow#37` with a `tidemergefailures{org,repo,branch,reason}` counter plus a `Warn` log.

### [cause] Trigger presubmits filter on the direct base branch
- detail: GitHub evaluates rules for the whole stack against the stack base, but Prow's trigger plugin passes `pr.Base.Ref` into `CouldRun`/`FilterPresubmits`. A mid-stack PR therefore matches none of the `branches: [^main$]` jobs and gets zero presubmit contexts until it becomes bottom-most; this is not bypassable, because `Presubmit.ShouldRun()` calls `CouldRun(baseRef)` before honouring `forced`, so `/test all`, `/retest` and `always_run: true` are all ineffective.
- evidence: `pkg/plugins/trigger/generic-comment.go:265` (`FilterPresubmits`), `:166` and `:282` (`pr.Base.Ref`), `pkg/plugins/trigger/pull-request.go:55`; analysis and fix in `ti-community-infra/prow#38`.

### [related-code] No stack-awareness anywhere upstream
- where: repo-wide (`pkg/`, `cmd/`), at `main_sha`
- excerpt: |
    `git grep -iE 'merge-?async|MergeAsync|stacked' upstream/main -- pkg/ cmd/` → no matches.
    `pkg/github/types.go` has no `Stack` field on `PullRequest`; the webhook `stacked` action is not handled.

### [related-code] Test extension points
- where: `pkg/tide/tide_test.go:967` (`TestDividePool`), `pkg/tide/tide_test.go:2723` (`TestFilterSubpool`), `pkg/tide/github_test.go:340` (`TestPrepareMergeDetails`)
- excerpt: |
    Natural homes for stack-grouping regression tests. No existing merge test asserts the sequence/count of `Merge()` calls for a subpool; that coverage must be added for any multi-PR-per-call semantics.

### [related-pr] Downstream reference implementation of the async merge path
- ref: `ti-community-infra/prow#37` (merged 2026-09-20T03:26:51Z into `release`, +672/−13, 7 files)
- relevance: Adds `MergeMode` (`sync`/`auto`/`async`, default `auto`) plus `--merge-mode`, `MergeAsyncPollInterval` (5s) and `MergeAsyncTimeout` (45s, deliberately under Tide's 1m sync period). In `auto`, `Merge()` keeps the synchronous PUT unchanged and falls back only on the stacked-PR 403; the check inspects both `forbiddenError` and `requestError` because the retry layer rewrites 403s before exit-code handling. `mergeAsync()` calls `PUT .../merge-async` (200/202/409, 400/422 → `UnmergablePRError`), then polls `GET .../merge-async/{uuid}` until `merged`/`enqueued` (nil), `failed` (`UnmergablePRError`) or timeout; a timeout or expired result (404) is a retryable error and the next sync reuses the job via 409, so `Merge()` keeps its synchronous contract. Leaves discovery and pooling untouched — the stopgap, not the full fix.

### [related-pr] Downstream trigger fix for stack base evaluation
- ref: `ti-community-infra/prow#38` (merged 2026-09-21T05:51:39Z, 8 files)
- relevance: Parses the webhook `stack` object (`id`, `number`, `size`, `position`, `base.ref`, `base.sha`) and the new `stacked` action, and filters presubmits against `stack.base.ref` while leaving `baseSHAGetter`/`createRefs` on the direct parent so `PULL_BASE_SHA` still means "diff against the parent layer". Orthogonal to the merge work and independently upstreamable; implements the "Trigger presubmits filter on the direct base branch" finding.

## Resolved

### [confirmation] Reporter confirms whole-stack merge semantics
- detail: `dobesv` (2026-08-31T19:37:47Z) expected Tide to merge only the PR targeting the configured branch, but GitHub's API does not allow merging a single stack member. This confirms the stack-level merge requirement and closed the question of whether Tide could keep merging one PR at a time.
- evidence: kubernetes-sigs/prow#912#issuecomment-5483512075.

## Checked

- Repo-wide grep for `stacked`, `merge-async`, `merge_async`, `MergeAsync` at `main_sha` — nothing upstream; the only near-hit is an unrelated comment about GitHub's older merge queue in `pkg/statusreconciler/doc.go`.
- Confirmed `pkg/github/types.go` has no `Stack` field and no `stacked` action handling, so `#38`'s parsing is genuinely new upstream work.
- Confirmed `pkg/plugins/trigger` feeds `pr.Base.Ref` into branch filtering (`generic-comment.go:265`, `pull-request.go:55`) — the presubmit gap is real upstream, not a downstream-only artifact.
- Read the full bodies and file lists of `ti-community-infra/prow#37`/`#38`; read the `pkg/github/client.go`, `pkg/tide/github.go` and `pkg/tide/tide.go` hunks of `#37`. Neither PR touches `pkg/config/tide.go` or `dividePool`, so discovery/pooling remain unsolved everywhere.
- Verified the `MergeAsync` REST surface is documented (`docs.github.com/rest/pulls/pulls#merge-a-pull-request-asynchronously`); no information found on GitHub Enterprise Server support.
- File:line references are at `main_sha` (`0e0c9f8c`, 290 commits past the previous anchor `88f56c0e`); the `912-triage` worktree checkout is still at `88f56c0e` from the original triage run.
- Read the maintainer (Prucek) scoping comment on the issue and Prucek's 2026-11-09 comment on `ti-community-infra/prow#37`: "why not implement the issue upstream?" — no reply as of 2026-12-04.

## Next steps

- Post the reference implementation on #912 and answer `dobesv` there: propose `wuhuizuo` open the upstream PR for the merge half (Prucek already asked him to), and state plainly that no "skip stacked PRs" switch exists today.
- For `dobesv`'s workaround, be precise: `TideQuery.excludedBranches` (`pkg/config/tide.go:666`, emitted as `-base:`) matches PR base refs, so it can only skip stacks whose intermediate branches follow a naming convention (e.g. `-base:"bots/*"`); there is no stack-aware or label-based exclusion today. Say that rather than implying one exists.
- Ask whether `ti-community-infra/prow#38` (stack-base presubmit filtering) can go upstream first — it is self-contained, fixes a second blocking symptom, and does not depend on the merge design.
- Keep the design-doc request open for the hard part: whether Tide discovers whole stacks and treats them as one merge unit, and how that interacts with subpools and batching.
- Labels: `area/tide`, `kind/feature`; not `good-first-issue` until the design exists.

## Open questions

- Should upstream adopt the downstream `--merge-mode` flag shape, or land only an async fallback inside `Merge()` with no new flag? (GHES users may lack the endpoint entirely.)
- Should Tide merge a whole stack when it merges one member, or refuse until every layer is independently green and then merge bottom-up? Who opts in — per repo via Tide config, or automatic stack detection?
- Is a design doc already in progress, or does it need to be initiated from scratch?
