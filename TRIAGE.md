---
issue: kubernetes-sigs/prow#1091
title: "override: synthetic ProwJob uses the first presubmit matching the context, ignoring the PR's base branch"
state: open
labels: kind/bug, triage/accepted, area/plugins
main_sha: d4b241491bf8b10c5d489e34811e1dd77e1b23d1
triaged_at: 2026-11-30T19:14:49Z
verdict: accepted
legitimacy: LEGITIMATE
effort: 2
recommended_labels: [kind/bug, area/plugins, "help wanted"]
refresh_log:
  - at: 2026-11-30T19:14:49Z
    since: 2026-11-30T19:05:54Z
    summary: "Maintainer confirmed the CouldRun(pr.Base.Ref) fix and that status-only overrides must be preserved; applied kind/bug, triage/accepted, area/plugins labels."
advice:
  advised_at: 2026-11-30T19:12:10Z
  based_on_triaged_at: 2026-11-30T19:05:54Z
---

# Triage: kubernetes-sigs/prow#1091

## What the issue reports

- `/override <context>` builds its synthetic ProwJob from the first presubmit whose `Context` matches, ignoring the PR's base branch.
- With generated per-branch jobs sharing a context (e.g. `ci/prow/e2e` on `main` and `release-1.10`), an override on a release-branch PR creates/aborts the `main` job name.
- The GitHub status still turns green, but name-keyed consumers (OpenShift CI) and `abortActiveJob` act on the wrong job.
- Expected: filter presubmits by `CouldRun(pr.Base.Ref)` before matching context.

Since previous triage (`2026-11-30T19:05:54Z`):

- 2026-11-30T19:12:12Z — `petr-muller` confirmed the `CouldRun(pr.Base.Ref)` approach and stated status-only overrides must be preserved, because overriding statuses/checks not owned by Prow is intentional.
- Maintainer applied labels `kind/bug`, `area/plugins`, `triage/accepted` (previously none).
- No new PRs or cross-references; upstream `main` unchanged since `d4b241491bf8b10c5d489e34811e1dd77e1b23d1`.

## Initial validation

**Assessment**: LEGITIMATE

### Analysis

The issue reports a concrete bug in the `/override` plugin: when multiple presubmits across different branches share a GitHub status context (common with generated per-branch jobs, e.g. `pull-ci-<org>-<repo>-main-e2e` and `pull-ci-<org>-<repo>-release-1.10-e2e` both reporting `ci/prow/e2e`), the synthetic ProwJob created by `/override <context>` is named after the *first* presubmit that matches the context, not the one that runs on the PR's base branch.

The report is specific and actionable: it names the functions/line ranges (`presubmits()`, `presubmitForContext()`), the exact failure (right status, wrong job name), the downstream consumer affected (OpenShift CI pipeline controller), and the expected fix (filter `presubmits` with `CouldRun(pr.Base.Ref)` before matching context). The code confirms the described behavior.

**Issue Category**: Bug

**Repository Scope Check**:
- Component mentioned: `/override` plugin (`pkg/plugins/override`)
- Exists in this repo: Yes
- Relevant code paths:
  - `pkg/plugins/override/override.go:165-173` — `client.presubmits` fetches all repo presubmits (no branch filter; `baseBranch` arg is `""`)
  - `pkg/plugins/override/override.go:176-183` — `presubmitForContext` returns first context match, branch-agnostic
  - `pkg/plugins/override/override.go:542-557` — contexts loop maps a status context to only the first matching job name
  - `pkg/plugins/override/override.go:646-670` — builds the synthetic ProwJob from that presubmit and calls `abortActiveJob` with its `Name`

**Information Completeness**:
- Sufficient detail provided: Yes
- Missing information: none material; the reporter provided a precise code-level diagnosis.

### Recommendation

Keep open and continue triage. This is a valid, well-scoped bug in code maintained in this repository, with a clear expected behavior and a suggested implementation direction. No duplicate or existing PR was found.

**Suggested Action**:
- Keep open and continue triage.

## Research findings

### How it works today

`handle` in `pkg/plugins/override/override.go:441` processes `/override` and:

1. Fetches the PR via `GetPullRequest`, then lists commit statuses/check-runs for `pr.Head.SHA`.
2. Fetches presubmits for the repo: `oc.presubmits(org, repo, baseSHAGetter, sha)` at `override.go:534-539`. `client.presubmits` (`override.go:165-173`) calls `config.GetPresubmits` with `baseBranch=""` and the PR's base SHA getter, returning **all** presubmits for the repo with no branch filtering.
3. Builds a set of overridable `contexts` for each non-success status, inserting the status context **and** the first presubmit's `Name` whose `Context` matches (`override.go:542-557`, `break` on first match).
4. For each status being overridden, looks up a presubmit with `presubmitForContext(presubmits, status.Context)` (`override.go:176-183`, `override.go:646`), builds a synthetic successful ProwJob via `pjutil.NewPresubmit(*pr, baseSHA, *pre, ...)`, creates it, then calls `abortActiveJob(..., pre.Name)` (`override.go:650-670`).

Both `presubmitForContext` and the `contexts` mapping iterate the full, unfiltered presubmit list, so the first presubmit in config order with a matching `Context` wins regardless of `pr.Base.Ref`.

### Root cause

The presubmit list is never scoped to the PR's base branch. `config.Presubmit` carries a `Brancher` (`pkg/config/jobs.go:459-469`) and exposes `CouldRun(baseRef string) bool` (`pkg/config/jobs.go:611-613`), which delegates to `Brancher.ShouldRun` (`pkg/config/jobs.go:502-515`). The override plugin simply never calls it.

Consequences for per-branch jobs sharing a context:
- The synthetic ProwJob's `Spec.Job` is named after the wrong branch's job (its refs still come from `pr`, so only the name is wrong).
- `abortActiveJob` aborts jobs named after the wrong job, leaving the in-flight branch job running.
- The `contexts` job-name mapping only recognizes the first matching job name, so `/override <branch-job-name>` for a non-first branch is reported as an unknown context.
- The status is still set to success, which is why the GitHub status looks correct while name-keyed consumers (OpenShift CI) do not see it.

Conditions to reproduce: two presubmits with the same `context` but disjoint `branches`/`skip_branches`, and `/override <context>` on a PR whose base is a non-first branch. Confidence: high — the code path is unambiguous. Not reproduced end-to-end here (would require a ProwJob client), but existing tests exercise the same handler.

### Tests and docs

Partial. `pkg/plugins/override/override_test.go` has a large table test for `handle` (`TestHandle`, `override_test.go:433`) plus `TestAbortJobsOnOverride` (`override_test.go:2331`), but every test presubmit uses an empty `Brancher`, so branch selection is never exercised. The `fakeClient.presubmits` (`override_test.go:163-167`) ignores its arguments and returns all configured presubmits; `fakeClient.Create` (`override_test.go:341`) records only `pj.Spec.Context` into a set, not the created job name, so the current tests cannot assert which job was synthesized.

Note for test authors: `Brancher`'s compiled regex fields are unexported, so hand-built presubmits with `Branches`/`SkipBranches` must be passed through the exported `config.SetPresubmitRegexes` (`pkg/config/config.go:3377`) before calling `CouldRun`, otherwise `ShouldRun` dereferences a nil regex. Presubmits with empty branchers are safe (`RunsAgainstAllBranch` short-circuits).

### Proposed approach

**Recommended**: Filter the presubmit slice once, by branch, immediately after fetching — e.g. retain only `p` where `p.CouldRun(pr.Base.Ref)` (`override.go:535`). All downstream consumers (`presubmitForContext`, the `contexts` job-name mapping, the "already passing" set, synthetic ProwJob creation, and `abortActiveJob`) then operate on the branch-appropriate set.

- Trade-offs: `/override <job-name>` for a job that cannot run on the PR's base branch will now be reported as an unknown context instead of matching — this is the intended correction. If two presubmits on the *same* branch share a context, first-match still wins, but that collides already and is flagged by config validation (`pkg/config/config.go:2376-2381`).
- Backwards compatibility: Presubmits without a `Brancher` (empty = all branches) are unaffected, so repos without per-branch context collisions see no change. Status-only overrides are preserved: when no presubmit matches the base branch, `pre == nil`, so no synthetic job is created but the status is still set to success (`override.go:646-680`) — this directly answers the commenter's question.
- Testing needed: extend the fake to record synthesized ProwJob names; add a regression test with two same-context presubmits on different branches asserting the synthesized `Spec.Job` and abort target are the base-branch job; add a case asserting the non-matching job name is rejected as unknown.

**Alternative**: Thread `pr.Base.Ref` into `presubmitForContext` and into the `contexts` mapping loop instead of pre-filtering. More explicit at each site but easy to miss a call site and repeats the branch check; pre-filtering is DRY and covers every consumer in one place. (Passing `pr.Base.Ref` as `GetPresubmits`'s `baseBranch` does not solve it: that parameter only feeds in-repo config retargeting / `BranchesToRetarget`, not job selection, so filtering is still required.)

## Effort assessment

**Effort Level**: 2 - Moderate

The fix is conceptually a one-line filter, but it changes behavior across several interlocking parts of `handle` (context matching, job-name recognition, synthetic job, abort) and needs a regression test that compiles branchers and asserts a created job name the current fakes do not record.

- **Solution certainty**: clear — filter by `config.Presubmit.CouldRun(pr.Base.Ref)` once after fetching; the reporter's suggestion matches the code.
- **Blast radius**: localized — `pkg/plugins/override` only; no config/deployment migration. Behavior change is limited to per-branch context collisions and is a correctness fix.
- **Expertise**: familiarity with Prow job `Brancher`/`CouldRun` semantics and the `/override` control flow; choosing where to filter so all consumers are covered.
- **Scope estimate**: Small — one file (`override.go`, a few lines) plus test support in `override_test.go` (record created job names, prepare presubmits via `config.SetPresubmitRegexes`, add regression cases).

**Recommended labels**: `kind/bug` (incorrect synthetic job/abort target), `area/plugins` (override plugin), `help wanted` (good candidate for an external contributor; the reporter/commenter already proposed the right approach). Priority is the maintainer's call.

**Guidance for contributors**: Read `handle` (`pkg/plugins/override/override.go:441-690`) end to end before changing anything; the key insight is that filtering the fetched `presubmits` once fixes the context mapping, the synthetic ProwJob name, and `abortActiveJob` together. In tests, build presubmits with `Branches` and call `config.SetPresubmitRegexes` so `CouldRun` has compiled regexes, and extend `fakeClient.Create` to capture `pj.Spec.Job`. Keep the status-only override path intact when no presubmit matches the base branch.

## Findings

- [cause] `pkg/plugins/override/override.go:165-183,542-557,646-670` — presubmits are fetched without branch scoping; `presubmitForContext` and the context→job-name mapping pick the first context match, so per-branch jobs sharing a context synthesize/abort the wrong job name.
- [related-code] `pkg/config/jobs.go:611-613` — `Presubmit.CouldRun(baseRef)` → `Brancher.ShouldRun` (`jobs.go:502-515`); the intended filter.
- [related-code] `pkg/config/config.go:3377` — `SetPresubmitRegexes` compiles `Brancher` regexes; required for `CouldRun` on hand-built test presubmits.
- [related-code] `pkg/plugins/override/override.go:646-680` — `pre == nil` already preserves status-only override, answering the commenter's question.
- [related-issue] #824 — Deck PR status page shows stale contexts for renamed/removed presubmits. Different symptom/component; not a duplicate.
- [related-issue] #768 — closed; added `/override-sticky`. Related area, not a duplicate.
- [related-issue] #18 — closed question about default + in-repo config jobs. Not a duplicate.

## Checked

- Timeline cross-references for #1091: none (no PR/issue references it).
- Searched issues/PRs for "override presubmit context branch", "override prowjob job name": only #1091 itself plus unrelated #824/#768/#18.
- No open PR implementing this fix (comment from `hmhngx` proposes to work on it).
- `handleOverrideCancel` (`override.go:716+`) does not read presubmits and cancels by context/check-run, so it is unaffected by this bug.
- `GetPresubmits`'s `baseBranch` argument feeds in-repo config retargeting (`pkg/config/inrepoconfig.go:151-153`), not job selection — passing `pr.Base.Ref` there would not fix the bug.
- Baseline `go test ./pkg/plugins/override/` passes.

## Next steps

- Labels are applied by the maintainer (`kind/bug`, `area/plugins`, `triage/accepted`). `help wanted` remains optional if the maintainer wants to solicit an external contributor (`hmhngx` has offered).
- Implementation pending: filter the fetched `presubmits` by `CouldRun(pr.Base.Ref)` once, then add regression tests (shared context across branches → correct synthetic job name/abort; non-matching job name → unknown). Preserve the status-only override (maintainer confirmed); the `pre == nil` path already does so.
- Verify with `go test ./pkg/plugins/override/`.
- Track `hmhngx`'s offer and assign the issue if they proceed.

## Advice

_No change since triage (`triaged_at` 2026-11-30T19:05:54Z): the issue is still OPEN with no labels, assignees, or milestone; no new comments; no linked or cross-referenced PRs._

Ordered actions:

1. **Label the issue.** It currently carries no labels despite verdict `accepted`. `kind/bug`, `area/plugins`, and `help wanted` are well supported; `priority/important-soon` is optional, given overrides silently mis-target release-branch jobs.
2. **Answer `hmhngx`.** They volunteered and asked whether to preserve the status-only override when no presubmit matches the branch — confirm the `CouldRun(pr.Base.Ref)` approach and that the existing `pre == nil` path already preserves it.
3. **Optionally assign `hmhngx`** if they are assignable, to signal ownership. (May fail if they are not a collaborator.)
4. **No PR is in flight.** Nothing to review or link; leave milestone/project assignment to the maintainer.

```sh
# 1a. Core labels
gh issue edit 1091 --repo kubernetes-sigs/prow --add-label "kind/bug,area/plugins,help wanted"

# 1b. Optional priority
gh issue edit 1091 --repo kubernetes-sigs/prow --add-label "priority/important-soon"

# 2. Reply to hmhngx
gh issue comment 1091 --repo kubernetes-sigs/prow --body-file - <<'EOF'
> *This was generated by AI during triage.*

Thanks for offering to take this, @hmhngx — your proposed approach is right: filter the presubmits by `CouldRun(pr.Base.Ref)` before matching on context.

On your question: yes, keep the status-only override when no presubmit matches the target branch. The code already does this — after filtering, `presubmitForContext` returns nil, so the `pre == nil` path (`pkg/plugins/override/override.go:646`) skips synthetic-job creation but still sets the status to success. So the fix is additive.

Two implementation notes:
- Filter the fetched slice once right after `override.go:535`; that covers the context-to-job-name mapping (`override.go:542-557`), the synthetic ProwJob (`override.go:646-670`), and `abortActiveJob` together.
- In tests, run hand-built presubmits with `branches`/`skip_branches` through `config.SetPresubmitRegexes` so `CouldRun` has compiled regexes, and extend the fake to record `Spec.Job` so the synthesized name can be asserted.
EOF

# 3. Optional: assign hmhngx
gh issue edit 1091 --repo kubernetes-sigs/prow --add-assignee hmhngx
```

## Open questions

- Does the maintainer want `priority/*` applied (e.g. `priority/important-soon`), given overrides silently mis-target jobs on release branches?
- Should the docs for `/override` mention that job-name matching is now base-branch scoped? (Minor; likely no doc change needed.)

## Briefing summary

Walked the maintainer through issue #1091 in seven slides: the `/override` synthetic ProwJob is built from the first presubmit whose `context` matches, ignoring the PR base branch, so per-branch jobs sharing a context get the wrong `Spec.Job` name; the status still goes green, which masks the problem from name-keyed consumers like OpenShift CI, and `abortActiveJob` targets the wrong job. Research confirmed the fix is to filter the fetched presubmits once by `CouldRun(pr.Base.Ref)`; status-only override is preserved via the existing `pre == nil` path. Effort was assessed as Level 2 (Moderate), localized to `pkg/plugins/override`, with regression tests needing `config.SetPresubmitRegexes` and a fake that records `Spec.Job`.

Briefed maintainer on: 2026-11-30T19:06Z (interactive, one slide per message)

Key questions asked:
- Checkpoint navigation only (Next/Back/Skip); no substantive objections or follow-up questions raised.

Maintainer decision:
No explicit decision recorded — maintainer advanced through every slide without objection. Triage recommends keeping open, labeling `kind/bug`/`area/plugins`/`help wanted`, and proceeding with the `CouldRun(pr.Base.Ref)` filter.
