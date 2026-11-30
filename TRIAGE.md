---
issue: kubernetes-sigs/prow#914
title: "`trigger` cannot evaluate file-dependent test selection on diffs too large"
state: open
labels: kind/bug, area/plugins, area/tide, lifecycle/stale
main_sha: 6dceccd023bddef7f0d2afe6b8302d749132ef84
triaged_at: 2026-11-30T12:53:19Z
verdict: accepted
effort: 3
recommended_labels: [kind/bug, area/plugins, area/tide]
---

# Triage

## Verdict

accepted — a legitimate Prow bug in the `trigger` presubmit-selection path, sized Level 3 (Large). The code change is moderate, but it alters core selection semantics shared by `trigger` and the Gerrit adapter and needs a maintainer decision on fallback policy and user-facing feedback. Recommended direction is a layered improved changed-files fetch (API `/files` → per-commit union → local git merge-base diff) falling back to conservative "run conditionals" plus a deduplicated notice only if every exact method fails.

## What the issue reports

- On a PR whose diff GitHub cannot generate (`422 Unprocessable Entity`, `field: diff`, `code: not_available`), `trigger` aborts all presubmit selection and posts nothing to the PR.
- Observed on openshift/origin#31581: 2 changed files but ~529k additions / ~535k deletions, for `/retest-required` and `/test ?`; every path needing the changed-file list is affected (PR push, `/test`, `/test all`, `/ok-to-test`).
- The shared deferred changed-files provider fetches via `GET .../pulls/{n}/files`; `FilterPresubmits` treats the resulting `ShouldRun` error as fatal for the whole list, not just the conditional job.
- Impact: CI cannot be triggered at all on such PRs, and manual retriggers fail silently.
- Requested behavior: do not be silent, and conservatively assume conditionally triggered jobs should run when selection cannot be evaluated.

## Findings

### [reproducibility] GitHub 422 diff not_available on a real PR

- detail: openshift/origin#31581 has 2 files but ~1.06M changed lines; GitHub returns 422 with `field: diff`, `code: not_available`, and both `/retest-required` and `/test ?` fail with `error getting pull request changes: return code not 2XX: 422 Unprocessable Entity`.
- evidence: hook log excerpts and the GitHub JSON response quoted in #914.

### [cause] FilterPresubmits aborts the whole selection on the first ShouldRun error

- detail: `pjutil.FilterPresubmits` returns `nil, fmt.Errorf("%s: should run: %w", ...)` on the first `Presubmit.ShouldRun` error, discarding presubmits already selected; the error propagates to hook and nothing is posted to the PR.
- evidence: `pkg/pjutil/filter.go:210-223`

### [cause] changed-files fetch is a hard dependency GitHub cannot satisfy for huge diffs

- detail: `NewGitHubDeferredChangedFilesProvider` → `GetPullRequestChanges` → `GET /repos/{o}/{r}/pulls/{n}/files`; the 422 is deterministic and recurs on every retrigger/sync until the diff shrinks, so it is not a transient failure to retry.
- evidence: `pkg/config/jobs.go:664-682`, `pkg/github/client.go:2685-2706`

### [related-code] trigger call sites and the /test ? path

- where: `pkg/plugins/trigger/generic-comment.go:161,265-284`, `pkg/plugins/trigger/pull-request.go:396-425`, `pkg/pjutil/filter.go:50`
- excerpt: |
    toTest, err := FilterPresubmits(HonorOkToTest(trigger), c.GitHubClient, gc.Body, pr, presubmits, c.Logger)
    if err != nil {
        return err
    }
- detail: `/test ?` runs selection before `addHelpComment`, so the help message is never produced; `buildAll` (PR push / ok-to-test) fails the same way.

### [related-code] local-git fallback primitives already exist

- where: `pkg/plugins/trigger/trigger.go:206` (`GitClient git.ClientFactory`), `cmd/hook/main.go:155` (hook wires a factory backed by the persistent in-repoconfig cache), `pkg/git/v2/interactor.go:575` (`Diff` runs `git diff head sha --name-only`), `pkg/config/inrepoconfig.go:145-186` (fetches base/head commits and merges into a cached clone)
- detail: a local-git fallback needs no new plumbing. Caveats: `Diff` is two-dot while GitHub `/files` is three-dot (merge base), so a merge-base-aware helper is required; rename handling (`-M` + old paths) must match GitHub/Gerrit; and clone/fetch cost lands on hook's request path (acceptable only as a rare, bounded fallback).

### [related-code] per-commit file list is an exact, cheap fallback before local git

- where: `pkg/github/client.go:5057` (`ListPullRequestCommits`), `:2949` (`GetSingleCommit`), `pkg/github/types.go:1412` (`RepositoryCommit.Files`)
- detail: unioning per-commit `Files` lists filenames without rendering the PR-level diff; for the 2-file reported PR this yields 2 names cheaply. This is the layered strategy proposed in #707.

### [related-code] error classification hook already exists

- where: `pkg/github/client.go:1031` (`IsUnprocessableEntity`), `pkg/github/types.go:99-110` (`ClientError` with `errors[].resource/field/code`)
- detail: the sub-error fields are parsed but unexported, so a precise `IsDiffNotAvailable` (422 + `field=diff`, `code=not_available`) is a small addition and lets the fallback trigger only on the deterministic case, not on transient errors.

### [related-pr] #930 fixed only the Tide blast radius

- ref: kubernetes-sigs/prow#930
- relevance: merged 2026-09-13; excludes only the affected PR from a subpool instead of dropping the whole subpool, and explicitly left the `trigger`/`approve` behavior as follow-up.

### [related-issue] #937 / #938 track the Tide status gap

- ref: kubernetes-sigs/prow#937 (issue), kubernetes-sigs/prow#938 (open PR)
- relevance: an excluded PR's `tide` status is wrong/silent and retried forever; any fix must keep `Presubmit.ShouldRun` returning the error so Tide can still detect and report it.

### [related-pr] #707 is the approve/file-list cousin

- ref: kubernetes-sigs/prow#707
- relevance: handles the GitHub file-list truncation limit for `approve` (silent approval bypass); same "changed files unavailable" family and a directly reusable per-commit-union strategy. The issue comment notes `approve` hits the same 422.

## Checked

- Cross-references via issue timeline: #930 (merged), #937/#938 (Tide status), #707 (approve); no open PR addresses the `trigger` side, so #914 is not a duplicate.
- Searches run: "diff too large", "GetPullRequestChanges 422", "should_run changed files error", "pull request changes 422", "changed files", "run_if_changed trigger" — only #914/#937 and the Tide PRs surfaced.
- Current abort-on-error is intentional and tested: `pkg/pjutil/filter_test.go:286` has `error detecting if something should run` cases that assert `changesError => expectErr=true`; the fix must deliberately update that contract and add fallback cases.
- Tide after #930 excludes only the affected PR (`pkg/tide/tide.go:1783-1796`); the "blocks the whole subpool" part of the issue is already fixed.
- Gerrit adapter shares `pjutil.FilterPresubmits` (`pkg/gerrit/adapter/adapter.go:736,750`) but already has an exact `ChangedFilesProvider` from the Gerrit API (`pkg/gerrit/client/client.go:814`), so it should be unaffected in practice.
- GitHub Enterprise / deployment-specific config ruled out: the failure is GitHub.com's diff generation, independent of Prow config.

## Next steps

- Remove `lifecycle/stale` (the bot applied it 2026-11-30; this is an active, valid bug).
- Implement the layered fallback instead of aborting or blanket conservative-run:
  1. `GET .../files` (current behavior).
  2. On 422 `diff`/`not_available`, union per-commit `Files` via `ListPullRequestCommits` + `GetSingleCommit`; exact and cheap for huge-line / small-file-count PRs.
  3. If still unavailable, compute `git diff $(git merge-base base head)..head --name-only` from the cached trigger `ClientFactory` clone; bounded, fallback-only. Add a merge-base-aware helper (do not reuse two-dot `RepoClient.Diff` as-is) and handle renames (`-M`, include old paths).
  4. If both exact methods fail, conservatively run all conditionally-triggered presubmits and post a deduplicated notice (comment and/or status).
- Add `github.IsDiffNotAvailable(err)` (422 + `field=diff`, `code=not_available`) so the fallback fires only on the deterministic case; other errors keep aborting/retrying.
- Do the fallback in the selection layer but keep `Presubmit.ShouldRun` returning the error, so Tide (#937/#938) can still report the exclusion.
- Tests: `pkg/github` classifier; `pjutil.FilterPresubmits` fallback plus updates to the two existing "expectErr" cases; `trigger` comment path and `buildAll`; per-commit union; merge-base diff.
- Bound the rescue path: per-repo singleflight around clones/`merge-base`, and only invoke it after the API paths fail.
- Coordinate with #937/#938 so `trigger` and Tide describe the same root cause.

## Open questions

- Fallback breadth: trigger only on 422 `diff`/`not_available`, or on any changed-files fetch error? (Recommend the former to avoid CI floods on transient failures.)
- Ordering: is the per-commit union acceptable as the primary exact fallback with local git as the second resort, or should local git come first after `/files`?
- On total failure, what user-facing signal: PR comment, status context, or both, and how deduplicated across repeated `/retest`?
- Should `/test ?` still render the help listing when classification is approximate, and how should it be annotated?
- Does `approve` (same 422, see issue comment/#707) get this treatment here or in a separate issue?
