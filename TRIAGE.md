---
issue: kubernetes-sigs/prow#1078
title: "Stale queued presubmits run after the base advances"
state: open
labels: area/prowcm
main_sha: 9c8eff7c98cc979e833369aefe5d1e86afcf063f
triaged_at: 2026-12-04T12:27:04Z
verdict: needs-discussion
refresh_log:
  - at: 2026-12-04T12:27:04Z
    since: 2026-12-03T23:19:36Z
    summary: "dhiller confirmed kubevirt controls concurrency via memory requests plus max_concurrency; no label change, PR #1080 unchanged, no commits in the affected packages."
  - at: 2026-12-03T23:19:36Z
    since: 2026-12-01T18:34:12Z
    summary: "oshoval clarified 'queue' as the creation-to-run gap and named job-level max_concurrency plus memory requests; petr-muller confirmed that answered his question. PR #1080 unchanged."
  - at: 2026-12-01T18:34:12Z
    since: 2026-12-01T13:06:09Z
    summary: "petr-muller added area/prowcm, asked what 'queue' means, and stated a leaning toward no change (base injection is a hack, an opt-in flag doubles behavior), suggesting any knob belong with the queue settings."
  - at: 2026-12-01T13:06:09Z
    since: 2026-11-20T00:36:57Z
    summary: "oshoval quantified stale starts (398/7744, 5.1%) and proposed a Plank-level opt-in with Gerrit and pinned-base guards; jmguzik asked petr-muller for a decision signal."
advice:
  advised_at: 2026-12-03T23:19:36Z
  based_on_triaged_at: 2026-12-03T23:19:36Z
---

# Triage

## Verdict

Needs discussion: Prow works as designed here; the only defect is that a queued job spends a run
that cannot count, because the base moved before it started.

A presubmit captures its base SHA when the PR event fires and never re-evaluates it. A job held
behind `max_concurrency` therefore runs pre-move base + current PR head. That is the same outcome as
a base advance during a run, and Tide's base-SHA validity rule means the result is not evidence for
the new base, so Tide re-triggers the job for pooled PRs. The maintainer's reading (2026-11-20) is
that this is intended behavior and a mild inefficiency rather than a bug; queueing differs from a
running base advance only by the pre-flight window, where something smarter could be done. Disposition
(keep as a backlog enhancement vs. close `wontfix` with documentation) is open.

## What the issue reports

- A presubmit that waits in Prow's queue starts with the base SHA from its creation, so it tests stale
  base + current PR head; the reporter's example ran 4h41m after creation and ~3h40m after another PR
  merged to `main`.
- The reporter argues the run "can't vote, nor present the fresh state", so the PR needs at least one
  more run before it can merge.
- Requested remedy: stale queued jobs "should be cancelled or superseded / auto rebased".
- Scope is presubmits only ("non tide batch jobs"); Tide batch staleness is tracked separately.
- The run was created by the trigger plugin, not Tide: labels show `created-by-prow` and
  `event-GUID`, and no `created-by-tide`.

Since previous triage:
- Reporter (oshoval, 2026-11-22) measured two weeks of successful non-Tide `kubevirt/kubevirt`
  presubmits against `main`: 398 of 7,744 (5.1%) started on a stale base, and proposed a Plank-level
  opt-in (default `false`) that skips Gerrit jobs via `prow.k8s.io/gerrit-instance` and pinned bases
  via a new annotation for `mkpj --base-sha` and Deck original-spec reruns.
- jmguzik (2026-11-23) asked petr-muller for a clear signal before proceeding, so the issue is
  blocked on a maintainer decision, not on analysis.
- Issue #650 was cross-referenced again; PR #1080 is still WIP with no new commits.
- petr-muller (2026-12-01) labeled the issue `area/prowcm`, asked what "queue" means (pod scheduling,
  global `max_concurrency`, job `max_concurrency`, or `job_queue_name`), then acknowledged the waste
  while leaning toward no change: injecting a base is a hack, an opt-in flag means maintaining two
  behaviors, and any knob should sit with the queue settings. He was explicit that this is an opinion,
  not a strong rejection, and that anything done would be presubmit-only.
- oshoval (2026-12-03) defined "queue" as the time between creation and run, and named the cause:
  job-level `max_concurrency` plus large memory requests on kubevirt's e2e jobs; petr-muller
  confirmed at 17:28:28Z that job-level `max_concurrency` was what he was asking about.
- oshoval also floated recreating the job as an alternative to refreshing it, noting it changes
  first-come-first-serve order and is less deterministic; the opt-in refresh stays their preference,
  with the Gerrit and `mkpj` guards.
- dhiller (2026-12-04) confirmed kubevirt's answer: it tails memory requests and `max_concurrency`
  to control how many jobs run at once.

## Findings

### [reproducibility] stale base confirmed from the ProwJob artifacts
- detail: ProwJob created 2026-11-18T14:19:47Z with `prow.k8s.io/is-optional: "false"` and no
  `created-by-tide`; `started.json` refs are `main:e9b962f598371bf9d002d94536ff0c32eff8fc08,18626:4cca9de8...`,
  so the pod checked out the pre-merge base. Status: `pendingTime` 19:00:31Z, `completionTime`
  20:34:54Z, state `success`.
- evidence: `storage.googleapis.com/kubevirt-prow/pr-logs/pull/kubevirt_kubevirt/18626/pull-kubevirt-e2e-k8s-1.37-sig-compute-serial/2123129241695424512/{prowjob,started}.json`

### [reproducibility] the delay is a per-job concurrency limit, not a Prow queue
- detail: spec has `max_concurrency: 11` and no `job_queue_name`. Prow has no presubmit queue unless
  a concurrency limit or `job_queue_name` is configured; the job sat in `TriggeredState` while Plank
  waited for a slot, so it is not a pod-scheduling delay.
- evidence: example prowjob.json; `pkg/plank/reconciler.go:905-975`

### [cause] base SHA is captured once, at event time
- detail: the trigger plugin resolves `heads/<base ref>` on the PR event and freezes it into
  `refs.base_sha`; nothing re-reads the branch while the ProwJob waits.
- evidence: `pkg/plugins/trigger/pull-request.go:52-59`, `pkg/pjutil/pjutil.go:130-150`

### [cause] three independent Plank gates can hold a job in Triggered
- detail: `plank.max_concurrency` is a deployment-wide cap on running pods, not scoped to a job or
  queue and without FIFO ordering; `spec.max_concurrency` caps one job name (pending plus older
  triggered runs, so creation order is preserved); `spec.job_queue_name` caps a named queue shared
  across jobs, with the same ordering rule, where capacity 0 blocks and a negative value is
  unlimited. All three checks run, so the tightest limit wins. Only the second is in play for
  kubevirt.
- evidence: `pkg/plank/reconciler.go:905-985`, `:1039-1072`, `pkg/config/config.go:620-622,726-732`, `pkg/config/jobs.go:251-253`

### [cause] supersede requires a newer run to already exist
- detail: `terminateDupes` aborts older pending/triggered runs of the same job and PR set; the digest
  excludes commit SHAs, so a base advance alone supersedes nothing. Replacements come from Tide (pool
  PRs only), a new PR event, or `/test`.
- evidence: `pkg/plank/reconciler.go:438-450`, `pkg/pjutil/abort.go:61-118`

### [cause] Tide retests only PRs that are in its pool
- detail: subpools contain only PRs matching `tide.queries` with required labels. kubevirt runs Tide
  (`sync_period: 2m`), but PR #18626 was not merge-eligible, so no fresh run was created and
  `terminateDupes` had no newer run to prefer.
- evidence: `pkg/tide/tide.go:642-662`

### [cause] queueing differs from a running base advance only by the pre-flight window
- detail: both leave a run pinned to an old base with that base recorded; queueing adds an
  arbitrarily long wait plus the option to decide before spending the run.
- evidence: `pkg/pod-utils/clone/clone.go:266-300`, `pkg/config/config.go:3533-3552`

### [cause] a stale green keeps the PR pooled, so Tide re-triggers and the PR is not stuck
- detail: `filterPR` judges required contexts by state only, so green keeps the PR in the pool;
  `prowJobsFromContexts` drops it as evidence on the base mismatch, `accumulate` records the job as
  missing, and `takeAction` triggers a fresh run. A stale red behaves like any failing required
  context (push or `/test`), not as a distinct failure mode.
- evidence: `pkg/tide/tide.go:825-860`, `:935-959`, `:1110-1145`, `:1183-1184`, `:1653-1655`, `:1328-1381`

### [related-code] clonerefs pins the checkout to BaseSHA
- where: `pkg/pod-utils/clone/clone.go:266-300`
- excerpt: |
    if refs.BaseSHA != "" {
        fetchRef = refs.BaseSHA
        target = refs.BaseSHA
    } else {
        fetchRef = refs.BaseRef
        target = "FETCH_HEAD"
    }
    ...
    commands = append(commands, g.gitCommand("checkout", target))

### [related-code] the reported status carries the base SHA
- where: `pkg/github/report/report.go:84-94`
- excerpt: |
    Description: config.ContextDescriptionWithBaseSha(pj.Status.Description, refs.BaseSHA),

### [related-code] Tide lists ProwJobs by base SHA
- where: `pkg/tide/tide.go:2043-2056`, key at `:2232-2234`
- excerpt: |
    ctrlruntimeclient.MatchingFields{cacheIndexName: cacheIndexKey(sp.org, sp.repo, sp.branch, sp.sha)}

### [related-code] Plank has no GitHub client today
- where: `cmd/prow-controller-manager/main.go:65,88`
- excerpt: |
    github prowflagutil.GitHubOptions // TODO(fejta): remove

### [related-pr] PR #1080 is the WIP implementation
- ref: kubernetes-sigs/prow#1080
- relevance: refreshes `refs.base_sha` in Plank before `startPod`; review raised job-definition
  drift, Gerrit presubmits failing the GitHub lookup, and pinned runs (`mkpj --base-sha`, Deck rerun)
  being silently re-based.

### [related-issue] #650 and PR #744 are the Tide batch analog
- ref: kubernetes-sigs/prow#650, kubernetes-sigs/prow#744
- relevance: obsolete batch ProwJobs not aborted when superseded; same family, different job type.

### [related-issue] #986 covers a neighbouring retest gap
- ref: kubernetes-sigs/prow#986
- relevance: manually triggered required presubmits not retested by Tide when the base moves.

### [related-issue] #1041 was a base-SHA retest livelock
- ref: kubernetes-sigs/prow#1041
- relevance: closed; shows how delicate Tide's base-SHA retest decisions are.

### [reproducibility] the reporter quantified the frequency at 5.1%
- detail: over a two-week corpus of successful non-Tide `kubevirt/kubevirt` presubmits against
  `main`, 398 of 7,744 (5.1%) started on a stale base; the reporter expects the rate to grow with
  merge volume.
- evidence: `kubernetes-sigs/prow#1078` comment 7075460480, 2026-11-22T06:40:13Z

### [cause] job-definition drift is not new for centrally defined jobs
- detail: kubevirt defines its jobs in `kubevirt/project-infra`, so editing a command there leaves
  the tested base SHA unchanged and Tide cannot tell command versions apart today. Refreshing the
  base adds the in-repo `.prow.yaml` path to the same limitation rather than a new class of problem;
  closing it needs job-definition versioning, which is out of scope here.
- evidence: comment 7075460480; `pkg/config/config.go:3533-3552`

### [related-pr] PR #1080 is unchanged and does not carry the opt-in proposal yet
- ref: kubernetes-sigs/prow#1080
- relevance: still WIP, last updated 2026-11-19T10:24:52Z (+604/-3, 6 files); the Plank flag, Gerrit
  skip and pin annotation exist only in the issue discussion at this point.

### [related-issue] #650 cross-referenced again during the discussion
- ref: kubernetes-sigs/prow#650
- relevance: referenced 2026-11-23T13:45:36Z; remains the closest prior art as the Tide batch analog.

## Resolved

### [cause] "Tide will ignore the stale result"
- detail: withdrawn as overstatement. The green is not evidence for the new base, but it is not
  discarded: it keeps the PR pooled and Tide re-triggers. See the stale-green finding above.
- evidence: `pkg/tide/tide.go:1110-1145`, `:1653-1655`

### [cause] "a stale red strands the PR"
- detail: withdrawn. A stale red blocks like any failing required context and is resolved by a push
  or `/test`; it is not a separate failure mode.
- evidence: `pkg/tide/tide.go:825-860`

### [cause] "the reported 'queue' mechanism was ambiguous"
- detail: settled on 2026-12-03. The reporter means the creation-to-run gap; kubevirt holds jobs
  behind job-level `max_concurrency` and large memory requests, and petr-muller confirmed that is the
  cause he was asking about; dhiller confirmed the same on 2026-12-04. The three-gate finding above
  remains the code-side answer.
- evidence: comments 7380508019 (2026-12-03T13:51:48Z), 7386567807 (2026-12-03T17:28:28Z), 7406844468 (2026-12-04T09:06:23Z)

## Checked

- `gh api repos/kubernetes-sigs/prow/issues/1078/timeline --paginate` — cross-references are PR #1080 and, since 2026-11-23, issue #650.
- `gh issue list --search` for "stale presubmit", "base sha queued", "presubmit base", "queued job base" — no earlier report of stale queued presubmits.
- Ruled out a Tide merge-correctness bug: stale runs cannot add passing evidence (base-keyed index and description check).
- Ruled out batch/Tide jobs: #650/#744 are explicitly batch-only; the issue is presubmit-scoped.
- Ruled out clonerefs as a culprit: the base pin is intentional and deterministic.
- Ruled out pod scheduling: `pendingTime` proves Plank held the ProwJob, matching `max_concurrency: 11`.
- Confirmed there is no runtime precedent for mutating `spec.refs.base_sha`; all assignments are at creation or in Tide batch creation.
- Confirmed Plank has no GitHub client today, only leftover `GitHubOptions` flags.
- Confirmed what "queue" can mean in kubevirt: the job is defined with `max_concurrency: 11` in `kubevirt/project-infra` `jobs/kubevirt/kubevirt/kubevirt-presubmits.yaml:1494`; that file uses `max_concurrency` on 36 jobs and `job_queue_name` on none, and the deployment's `plank` block defines no `job_queue_capacities`.
- Checked kubevirt's Prow config in `kubevirt/project-infra`: Tide is enabled for `kubevirt/kubevirt` (`sync_period: 2m`, `batch_size_limit: 8`).
- Verified the artifacts directly instead of trusting the issue's evidence table.
- `gh api repos/kubernetes-sigs/prow/issues/comments/7002427182` is a bot `ok-to-test` comment on unrelated PR #1081, not relevant to this issue.
- Refresh on 2026-12-01: 2 new comments (oshoval 2026-11-22, jmguzik 2026-11-23), 1 new cross-reference (#650); issue still open with no labels; PR #1080 still open and unmodified.
- `git log 9c8eff7c..upstream/main -- pkg/plank pkg/tide pkg/plugins/trigger pkg/pjutil pkg/pod-utils/clone` is empty — upstream moved to `14b3a13de` but not in the affected packages, so the analysis is not re-anchored.
- Re-checked upstream on 2026-12-04 without git (the worktree's `.git` points at an unavailable host path in this session): `main` is `0e0c9f8c`, and the commits API reports no commits in `pkg/plank`, `pkg/tide`, `pkg/plugins/trigger`, `pkg/pjutil` or `pkg/pod-utils/clone` since 2026-11-19.

## Next steps

- Decide disposition with the maintainer: keep as `kind/feature` + `priority/backlog`, or close `wontfix` with a documentation note.
- Done (2026-12-03): the "what queue" question was answered on the issue — job-level `max_concurrency` plus memory requests, confirmed by petr-muller; no further comment needed.
- Tell jmguzik where petr-muller landed: leaning no-change, not a veto; the opt-in direction is not accepted as-is.
- Weigh job recreation (raised by oshoval on 2026-12-03) against the opt-in refresh if the direction is revisited: recreation preserves the current spec but breaks first-come-first-serve ordering and is less deterministic.
- If the leaning holds, park or close PR #1080 and record why, rather than leaving a WIP fix against a no-change decision.
- If kept: decide cancel-on-base-push vs. Plank refresh, and tell PR #1080 to wait or narrow to the agreed direction.
- If accepted: ask PR #1080 to add the flag and both guards, and to put the 5.1% measurement in its description.
- Link #986 and #650/#744 from the issue if the maintainer wants the relationships recorded.
- If `wontfix`: document that a queued or concurrency-limited presubmit pins its base SHA and that Tide re-runs it against the current base.

## Advice

Advised 2026-12-03, based on triage 2026-12-03T23:19:36Z. Live state: open, labeled `area/prowcm`
only, no assignee, no milestone; PR #1080 open, draft, mergeable, no review decision.

### 1. Answer the "what queue" question and give jmguzik the signal

Resolved on the issue on 2026-12-03: oshoval named job-level `max_concurrency` plus memory requests,
and petr-muller confirmed that answered his question. No comment needed. The remaining outstanding
signal is jmguzik's 2026-11-23 request for a direction, covered by item 2.

### 2. Park PR #1080

Rationale: the PR is a draft, untouched since 2026-11-19T10:24:52Z, and implements the direction the
maintainer is leaning against; leaving it open invites more work on a shape that may not be wanted.

```
gh pr comment 1080 --repo kubernetes-sigs/prow --body "$(cat <<'EOF'
> *This was generated by AI during triage.*

Holding this for now. The discussion in #1078 is currently leaning toward not taking the change:
the waste is real but emergent, and an opt-in flag means maintaining two behaviors. Nothing has
been decided, but please don't invest more in the current shape until #1078 says whether we want
this at all. If it comes back, the guards raised there (`prow.k8s.io/gerrit-instance` for Gerrit,
a pin annotation for `mkpj --base-sha` and Deck original-spec reruns) are the starting point.
EOF
)"
```

Close it instead if the leaning hardens: `gh pr close 1080 --repo kubernetes-sigs/prow`.

### 3. Add category and priority labels

Rationale: the issue carries only `area/prowcm`; the triage classifies it as an enhancement, not a
bug, and the disposition is backlog unless the data argues otherwise.

```
gh issue edit 1078 --repo kubernetes-sigs/prow --add-label kind/feature,priority/backlog
```

### 4. Optional second opinion

Rationale: the decision is whether Plank should carry a second behavior; `pkg/plank/OWNERS` lists
cjwagner as the only reviewer/approver, and SIG Testing Slack (`kubernetes.slack.com/messages/sig-testing`,
listed in CONTRIBUTING.md) is the documented discussion venue.

```
gh issue comment 1078 --repo kubernetes-sigs/prow --body "> *This was generated by AI during triage.*\n\n/cc @cjwagner for a second opinion on carrying queue-time behavior in Plank."
```

If the disposition becomes "no change", the remaining action is a docs note that a queued presubmit
pins its base SHA and that Tide re-runs it against the current base.

## Open questions

- Is the pre-flight window worth acting on at all, given that a base advance during a running job produces the same stale result and is not treated as a bug?
- If it is: cancel or re-base? Cancelling needs coverage for PRs outside Tide's pool; re-basing needs a guarantee that the job definition still matches the new base.
- Should pinned runs (`mkpj --base-sha`, Deck's original-spec rerun) be excluded explicitly if a refresh is ever implemented?
- Should the pinning behavior be documented in user-facing docs, independent of the disposition?
- Is a Plank-level opt-in flag (default `false`) the right gate, and are `prow.k8s.io/gerrit-instance` plus a new pin annotation the right skip signals?
- Should any knob live with the queue settings (alongside `max_concurrency` and `job_queue_capacities`) instead of as a separate Plank flag, as petr-muller suggested?
