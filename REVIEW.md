---
pr: kubernetes-sigs/prow#782
title: "owners-label: add ignore_prs_with_merge_commits config option"
head_sha: 5356fa4aa986754a613d3b2300c776b91594bbf5
base: main
reviewed_at: 2026-11-30T19:16:10Z
verdict: approve
gate:
  decision: merge
  gated_at: 2026-11-30T17:39:55Z
  gated_head_sha: 5356fa4aa986754a613d3b2300c776b91594bbf5
  reviewed_head_sha: 6a29c95931c3a76f016723bca5ee84eac2377bb6
refresh_log:
  - from_sha: f864b330e8bae580e7a1e177ed6c1b69259a279a
    to_sha: f864b330e8bae580e7a1e177ed6c1b69259a279a
    summary: No code changes. Prucek left an inline comment on config.go:258 reinforcing the existing config-granularity question.
  - from_sha: f864b330e8bae580e7a1e177ed6c1b69259a279a
    to_sha: ddde196fedea6f58c0fd75fa102433444b989d21
    summary: IgnoreMergeCommits converted from a global bool to a []string of org/org-repo entries with an IgnoreMergeCommitsFor(org, repo) helper, mirroring the existing SkipCollaborators pattern. Resolves the config-granularity question raised by all three review perspectives and by Prucek's inline comment.
  - from_sha: ddde196fedea6f58c0fd75fa102433444b989d21
    to_sha: ddde196fedea6f58c0fd75fa102433444b989d21
    summary: No code changes. Prucek flagged (1) generated docs are stale — plugin-config-documented.yaml doesn't reflect the new field, needs `make verify-codegen`; (2) the org/full membership-check loop is now duplicated a third time (MDYAMLRepos-style, SkipCollaborators, IgnoreMergeCommitsFor) and asked for it to be factored out.
  - from_sha: ddde196fedea6f58c0fd75fa102433444b989d21
    to_sha: 6a29c95931c3a76f016723bca5ee84eac2377bb6
    summary: Rebased onto current main and incorporated prior feedback: regenerated plugin config docs, extracted the common org/repo-list lookup, and added direct coverage for all three lookup accessors.
  - from_sha: 6a29c95931c3a76f016723bca5ee84eac2377bb6
    to_sha: 6a29c95931c3a76f016723bca5ee84eac2377bb6
    summary: No code changes. The author told Prucek on 2026-09-30 that the org/repo config scope and shared list lookup were addressed, and requested another look.
  - from_sha: 6a29c95931c3a76f016723bca5ee84eac2377bb6
    to_sha: 6a29c95931c3a76f016723bca5ee84eac2377bb6
    summary: No code changes. Prucek approved on 2026-10-01; the approval notifier reported that a pkg/plugins approver is still required.
  - from_sha: 6a29c95931c3a76f016723bca5ee84eac2377bb6
    to_sha: 6a29c95931c3a76f016723bca5ee84eac2377bb6
    summary: No code changes. petr-muller reviewed on 2026-10-10 (after the gate) with two inline comments — the config field name is misleading (suggests `ignore_prs_with_merge_commits`), and the merge-commit check should move below the no-labels early return, reinforcing the existing API-ordering should-fix.
  - from_sha: 6a29c95931c3a76f016723bca5ee84eac2377bb6
    to_sha: 5356fa4aa986754a613d3b2300c776b91594bbf5
    summary: Rewrote the patch (+75/-44 across five files) to address both 2026-10-10 review comments — renamed the config key/field/accessor to ignore_prs_with_merge_commits and moved ListPullRequestCommits below the no-labels return, with a call-counting test. petr-muller approved on 2026-11-30 and the PR merged the same day.
---

## Gate

**Decision: merge.** Re-gated on 2026-11-30 against `5356fa4a`, which replaces the reviewed head `6a29c9593` with one rewritten commit (+75/-44 across five files). Both of petr-muller's 2026-10-10 inline findings are addressed in the current head: the config field and JSON key were renamed to `ignore_prs_with_merge_commits`, and `ListPullRequestCommits` now runs only after the `neededLabels.Len() == 0` early return, with a test asserting it is not called when no labels are needed. Prucek's earlier concerns (org/repo scoping, shared `orgRepoListed` lookup, regenerated docs) remain resolved. The remaining local nits are non-gating.

### Gating list

- **Addressed — petr-muller, `pkg/plugins/config.go:289-292`:** `IgnoreMergeCommits`/`ignore_merge_commits` renamed to `IgnorePRsWithMergeCommits`/`ignore_prs_with_merge_commits`, and the godoc now says the whole PR is skipped. No stale references remain in the tree.
- **Addressed — petr-muller, `pkg/plugins/owners-label/owners-label.go:86-102`:** `ListPullRequestCommits` moved below the no-labels early return; `owners-label_test.go` adds a `commitCountingClient` and asserts commit listing happens only when labels are needed (labels-added, merge-commit-skipped, no-labels-needed cases).
- **Non-gating nits still open — `REVIEW.md`:** the missing comment explaining the `mergecommitblocker` relationship and the missing `ListPullRequestCommits` error-path test. Neither affects behavior or compatibility.

### Independent merge risk

- **Configuration:** `owners.ignore_prs_with_merge_commits` is a new optional list key (`omitempty`, empty default); deployments that do not set it keep current behavior exactly. No key has shipped under the old name, so the rename needs no migration or release note. `plugin-config-documented.yaml` was regenerated in the same commit.
- **Go API:** additive only (`IgnorePRsWithMergeCommits` field, `IgnorePRsWithMergeCommitsFor` method); no existing exported symbol is removed or changed, and no CRD/proto surface is touched.
- **Behavior:** opt-in per org or org/repo; configured repositories skip label sync on PRs containing a merge commit. The reorder saves the paginated commit listing on no-label PRs and adds `GetPullRequestChanges` (already on the common path) before the listing for merge-commit PRs. No functional change beyond the intended skip.

## Summary

Adds opt-in `ignore_prs_with_merge_commits` config to `Owners`. When enabled for a repo, `owners-label` checks whether the PR would receive any OWNERS labels, then calls `ListPullRequestCommits` and bails out if any commit has >1 parent. Prevents spurious label pollution when users accidentally push merge commits. Off by default, zero impact on existing deployments.

Since previous review:
- `IgnoreMergeCommits` changed from a global `bool` to a `[]string` of `org` / `org/repo` entries (`pkg/plugins/config.go:256-259`), following the same shape as `SkipCollaborators`.
- Added `Configuration.IgnoreMergeCommitsFor(org, repo)` (`pkg/plugins/config.go:305-313`), byte-for-byte the same lookup pattern as `SkipCollaborators`.
- `handlePullRequest` now calls `pc.PluginConfig.IgnoreMergeCommitsFor(pre.Repo.Owner.Login, pre.Repo.Name)` instead of reading the bool directly (`pkg/plugins/owners-label/owners-label.go:69`).
- The branch was force-pushed/rebased from `ddde196fe` to `6a29c9593` on 2026-09-18. Its functional patch now changes five plugin paths (+185/-11): regenerated config documentation, a shared `orgRepoListed` helper, and table-driven coverage for all three org/repo-list accessors.
- This resolves Prucek's two 2026-08-10 comments: `plugin-config-documented.yaml` now includes `ignore_merge_commits`, and the previously triplicated membership check is shared.
- No code changes since the 2026-09-22 review. On 2026-09-30, carterpewpew told Prucek that the config scope and shared lookup concerns were addressed and requested another look; no new inline comments or reviews followed as of this refresh.
- No code changes since the 2026-09-30 refresh. Prucek approved on 2026-10-01 at 12:38 UTC. The approval notifier commented at 12:38 UTC that approval from a `pkg/plugins` approver is still needed; no new inline feedback was posted. The previously recorded gate concern about API call ordering remains unchanged.
- No code changes since the 2026-10-10 gate; head remains `6a29c9593`. petr-muller reviewed on 2026-10-10 at 18:41 UTC (after the gate) with two inline comments: the config field name is misleading because whole PRs are skipped, not individual commits (`ignore_prs_with_merge_commits` proposed), and the merge-commit check should move below the no-labels early return, reinforcing the existing API-ordering should-fix.
- Code changed from `6a29c9593` to `5356fa4a` (one rewritten commit, +75/-44 across five files): `IgnoreMergeCommits`/`ignore_merge_commits` renamed to `IgnorePRsWithMergeCommits`/`ignore_prs_with_merge_commits` (`pkg/plugins/config.go:289-292`, accessor at `:326-329`), and `ListPullRequestCommits` moved below the `neededLabels.Len() == 0` return (`pkg/plugins/owners-label/owners-label.go:86-102`).
- `TestHandleIgnorePRsWithMergeCommits` now wraps the fake client in a `commitCountingClient` and asserts commit listing happens only when labels are needed; `plugin-config-documented.yaml` was regenerated for the new key.
- carterpewpew replied to both inline threads on 2026-11-18 and requested another look; petr-muller approved on 2026-11-30 at 18:22 UTC, and the PR merged at 18:41 UTC (`5356fa4a`).

## Findings

### [nit] Add comment noting relationship with mergecommitblocker
- where: `pkg/plugins/owners-label/owners-label.go:77`
- concern: The feature exists specifically because of how `owners-label` and `mergecommitblocker` interact. A brief comment would save future maintainers from reconstructing this from the PR description. Also worth noting why this uses GitHub API rather than git (because `owners-label` does not clone the repo, unlike `mergecommitblocker`).

### [nit] Add error-path test for ListPullRequestCommits failure
- where: `pkg/plugins/owners-label/owners-label_test.go`
- concern: Happy paths are well-covered but no test verifies that a `ListPullRequestCommits` error is propagated rather than swallowed.

## Resolved

### [should-fix] Merge commit API call runs before label-need check — resolved in 5356fa4a
- where: `pkg/plugins/owners-label/owners-label.go:86-102`
- original concern: `ListPullRequestCommits` executed before the `neededLabels.Len() == 0` early return, wasting the paginated commit listing for PRs that would get no labels. petr-muller (2026-10-10, PR #782 inline at `owners-label.go:88`) explicitly requested the reorder.
- resolution: `ListPullRequestCommits` now runs after the no-labels return, with the comment "Only list commits once we know the PR would get labels". `TestHandleIgnorePRsWithMergeCommits` asserts zero commit-listing calls for the no-labels case.

### [nit] Config field name `ignore_merge_commits` is misleading — resolved in 5356fa4a
- where: `pkg/plugins/config.go:289-292`
- original concern: The implementation skips the entire PR when any commit is a merge commit, but the name read as per-commit filtering. petr-muller (2026-10-10, PR #782 inline at `config.go:292`) suggested `ignore_prs_with_merge_commits`.
- resolution: Field, JSON key, accessor, tests, and generated docs renamed to `IgnorePRsWithMergeCommits` / `ignore_prs_with_merge_commits`; the godoc now says the whole PR is skipped.

### [should-fix] Generated plugin-config-documented.yaml not regenerated — resolved in 6a29c9593
- where: `pkg/plugins/plugin-config-documented.yaml:503-508`
- original concern: The generated plugin configuration documentation did not include `ignore_merge_commits`, and `make verify-codegen` would fail.
- resolution: The regenerated documentation now includes the field and its org/org-repo semantics.

### [nit] Org/repo membership-check loop duplicated three times — resolved in 6a29c9593
- where: `pkg/plugins/config.go:317-340`
- original concern: `MDYAMLEnabled`, `SkipCollaborators`, and `IgnoreMergeCommitsFor` each implemented the same org/full-repository membership loop.
- resolution: All three delegate to the new shared `orgRepoListed` helper.

### [nit] No direct coverage for IgnoreMergeCommitsFor — resolved in 6a29c9593
- where: `pkg/plugins/config_test.go:154-222`
- original concern: The config accessor was only indirectly exercised through the lower-level owners-label handler.
- resolution: `TestOwnersOrgRepoLists` exercises `MDYAMLEnabled`, `SkipCollaborators`, and `IgnoreMergeCommitsFor` against empty, org, org/repo, and non-matching lists.

### [nit] Add comment on config field noting global scope — superseded in ddde196fe
- where: `pkg/plugins/config.go:256-259`
- original concern: A note like "This is a global setting; per-repo configuration is not currently supported" would set expectations for future contributors without having to trace the code.
- resolution: Moot — the field is no longer global-only (see below). The doc comment on `IgnoreMergeCommits` was updated to describe the org/org-repo list format instead.

### [question] Config granularity: global bool vs per-org/repo — resolved in ddde196fe
- where: `pkg/plugins/config.go:256-259`
- original concern: `MDYAMLRepos`, `SkipCollaborators`, and `Filenames` in the same `Owners` struct support per-org or per-repo configuration. `IgnoreMergeCommits` was a single bool for the entire prow instance. Multi-tenant deployments could not enable selectively. Flagged by three independent reviewers; reviewer Prucek also raised this as an inline PR comment on 2026-07-02.
- resolution: `IgnoreMergeCommits` is now `[]string` of `org` / `org/repo` entries, with `IgnoreMergeCommitsFor(org, repo)` resolving it the same way `SkipCollaborators` does. `handlePullRequest` was updated to call the new helper.

## Checked

- Merge commit detection logic (`len(commit.Parents) > 1`) is correct
- Error from `ListPullRequestCommits` is properly propagated with `%w` wrapping
- `githubClient` interface: real client and fake client both already implement `ListPullRequestCommits`
- `RepositoryCommit.Parents` exists as `[]GitCommit` in `pkg/github/types.go`
- Existing `TestHandle` passes `false` for new param, preserving prior behavior
- `TestHandleIgnoreMergeCommits` covers both paths (merge commit present / absent)
- No callers of `handle()` besides `handlePullRequest` and tests
- `handlePullRequest` gates on PR action before reaching new code
- No invariants lost; old behavior preserved when `ignoreMergeCommits=false`
- Checked reuse with `mergecommitblocker` (git-based, different approach) and `dco` (same expression but different purpose: filter vs gate). Neither warrants extraction.
- The shared `orgRepoListed` helper preserves the prior exact-match behavior for all three `Owners` config accessors.
- Config field uses `omitempty`, defaults to `false`, existing configs parse identically
- No new permissions required; `ListPullRequestCommits` uses same GitHub token scope
- Upgrade and rollback both safe, no ordering dependencies

## Open questions

- None. The prior question — whether reordering so the label-need check runs before merge-commit detection is acceptable — was answered by petr-muller on 2026-10-10 (`owners-label.go:88`) and resolved in `5356fa4a` (see Resolved).

## Followups

### [probe] tests: error-path coverage for `ListPullRequestCommits` in owners-label
- category: tests
- necessity: could
- mode: probe
- where: `pkg/plugins/owners-label/owners-label_test.go`
- note: the one review nit that merged unfixed (see Findings) — accepted as a probe rather than a deliverable test, since the error path is two lines and the value is in hunting for ordering/label-leak bugs.

```text
Work in a checkout of the `kubernetes-sigs/prow` repository on the merged default branch. This is a throwaway probe: write tests only to exercise the `owners-label` merge-commit path, run them, triage every failure, and delete the probe tests before finishing.

Context: PR #782 ("owners-label: add ignore_prs_with_merge_commits config option", merged as d4b241491bf8b10c5d489e34811e1dd77e1b23d1) added the opt-in key. In `pkg/plugins/owners-label/owners-label.go`, `handle()` now (1) calls `GetPullRequestChanges`, (2) returns early when `neededLabels.Len() == 0`, (3) only then, when `ignorePRsWithMergeCommits` is true, calls `ghc.ListPullRequestCommits` and returns nil if any commit has more than one parent. `TestHandleIgnorePRsWithMergeCommits` covers the happy paths and asserts the no-labels case makes zero commit-listing calls, but nothing exercises an error from `ListPullRequestCommits`.

Task: write tests that exercise these behaviours:
- `ListPullRequestCommits` returns an error: `handle` returns a non-nil error that wraps it, and no labels are added (no `AddLabel` calls, no partial label work).
- `ListPullRequestCommits` returns an empty commit list: labels are still added (empty list must not be mistaken for a merge).
- The merge commit is the last entry in a multi-commit list: `handle` returns nil and adds no labels.
- No labels are needed, `ignorePRsWithMergeCommits` is true, and the fake client would error on `ListPullRequestCommits`: `handle` returns nil and `ListPullRequestCommits` is never called. This pins the ordering invariant.
- With `ignorePRsWithMergeCommits` false, a PR containing a merge commit still gets labels (the behaviour is opt-in).

Run the focused tests (`go test ./pkg/plugins/owners-label/...`). For each failure decide whether it is a real implementation bug or a wrong expectation / test mistake, and record the evidence.

Acceptance criteria: every listed behaviour is exercised; every failure is classified with evidence (input, expected, actual). If a real bug is found, apply only the minimal fix needed and nothing else. If no real bug is found, leave the tree unchanged. Delete all probe tests before finishing. Report each failing case that revealed a bug so it can be kept as a regression test if wanted.

Scope guard: do not refactor `handle` or `handlePullRequest`; do not keep any probe tests; do not change `pkg/plugins/config.go`, `pkg/plugins/plugin-config-documented.yaml`, or other plugins; no style-only edits and no unrelated fixes.
```
