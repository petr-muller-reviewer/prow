---
pr: kubernetes-sigs/prow#1077
title: "Process cherry-pick commands in PR reviews"
head_sha: e065fe36e4ed8f54ca8881a622c05d7e34a83f48
base: main
reviewed_at: 2026-12-03T17:48:29Z
verdict: approve
gate:
  decision: merge
  gated_at: 2026-12-03T17:48:29Z
  gated_head_sha: e065fe36e4ed8f54ca8881a622c05d7e34a83f48
  reviewed_head_sha: e065fe36e4ed8f54ca8881a622c05d7e34a83f48
refresh_log:
  - at: 2026-11-29T23:27:18Z
    old_sha: 32418fa5ac8feb3d592ca4f8084cf10cf3bff98c
    new_sha: e065fe36e4ed8f54ca8881a622c05d7e34a83f48
    summary: "Incorporate e065fe36e (live handler simplification + pending-review fixture) and the follow-up discussion on the kueue plugins.yaml step."
  - at: 2026-12-03T17:48:29Z
    old_sha: e065fe36e4ed8f54ca8881a622c05d7e34a83f48
    new_sha: e065fe36e4ed8f54ca8881a622c05d7e34a83f48
    summary: "No code change; only a /cc @mimowo bringing the Kueue maintainer into the deployment follow-up discussion."
---

# Review

## Gate

**merge** — all prior gating items are resolved or explicitly dispositioned; no unacceptable merge risk.

Re-gated at `e065fe36e` after walking the findings with the maintainer on 2026-12-03. The `ListReviews` hard failure matches the existing one-shot replay contract (`ListIssueComments` and `GetIssueLabels` already behave this way) and is recorded as a robustness follow-up, not a gate. The docs snippet is illustrative, not a deployment reference, so it is dropped. The dismissed-review policy is confirmed intentional: review bodies are treated as comment content, and dismissal concerns the code findings/approval, not the command.

Gating list: none.

Merge risk: no exported Go API (the plugin is `package main`), no CRD/proto, no config-schema or flag changes; existing `plugins.yaml` parses and older binaries debug-skip `pull_request_review`, so rollback is safe. Behavioral: merge-time review replay activates on the image bump alone for every repo already subscribed to `pull_request`; worth calling out in the release note. Cost: one extra paginated `ListReviews` call per merged PR. The kueue subscription lives in kubernetes/test-infra, outside this diff; a follow-up issue is promised.

## Verdict

Solid, well-tested implementation; merge. The dismissed-review policy is confirmed intentional, and the remaining items are follow-up cleanups.

The live path reuses `handleIssueComment` end to end, so authorization, acknowledgement, base-branch rejection, closed-unmerged rejection and immediate processing on merged PRs all match conversation comments. Merge replay folds review bodies into the existing comment pipeline and sorts the combined stream by timestamp, which is the right shape. The remaining items are follow-up cleanups: replay robustness, single-pass replay, test rigor, the synthetic-event contract, the parser guard, and the live/replay race.

## What this PR does

- Handles `pull_request_review` `submitted` events by converting the review body into a synthetic issue comment and delegating to the existing handler; `pending` reviews and `edited`/`dismissed` actions are ignored live.
- At merge, appends the bodies of submitted reviews (including dismissed ones) to the issue-comment list, sorts all sources by timestamp, and reuses the requester→branch dedup so the latest request supplies the response permalink and assignee.
- Moves chained-branch collection after the membership filter, so only an authorized requester's chain can influence a cherry-pick.
- Documents review bodies as a command source, the review-state policy, and the optional `pull_request_review` subscription needed for live handling.
- Extends the cherry-picker tests with live review states, merged-PR review handling, comment/review chronology, and review-listing failure coverage.

Since previous review:

- `e065fe36e` simplified the live handler to check only `ReviewActionSubmitted` and removed the dead pending/dismissed state cases from `TestReviewRequests`.
- `TestCherryPickPRV2` now creates the `pending` branch in its fixture, so bypassing the replay filter fails with 10 PRs instead of passing silently.
- @ivnovakov gave `/lgtm` (2026-11-24) and noted the kueue `plugins.yaml` step needs a follow-up issue after #1076 closes; @vladikkuzn agreed it should be filed separately.
- No code change since then; @vladikkuzn `/cc`ed @mimowo (2026-12-03) on the same deployment follow-up. The findings were dispositioned with the maintainer on 2026-12-03; see Gate.

## Findings

### [nit] `ListReviews` failure drops the entire merge replay
- where: `cmd/external-plugins/cherrypicker/server.go:483-486`
- concern: a 403/secondary rate limit or transient 5xx now aborts replay for that merged PR, so comment- and label-initiated cherry-picks that worked before are lost with no retry (hook has already acked the delivery). Make review listing best-effort: log a warning and continue with the comments and labels already fetched; update `TestReviewListingError` accordingly.
- disposition: follow-up, not gating — consistent with the existing one-shot replay contract (`ListIssueComments`, `GetIssueLabels`); make the at-close handler tolerant of listing failures and surface them in a separate change.
- excerpt: |
    reviews, err := s.ghc.ListReviews(org, repo, num)
    if err != nil {
        return log, fmt.Errorf("failed to list reviews: %w", err)
    }

### [nit] Replay parses every body twice, and the authorization rule lives only in the second pass
- where: `cmd/external-plugins/cherrypicker/server.go:506-558`
- concern: the first pass builds `requesterToComments` before membership filtering; the second pass re-parses every body and uses requester presence as the authorization check. Any future eligibility rule ("ignore bot users", dedup by comment ID) must be duplicated in both loops or the maps silently diverge. Reusing the parsed commands or collapsing to one post-authorization pass would make the invariant structural.
- disposition: follow-up.
- excerpt: |
    // first look for our special comments
    for _, comment := range comments {
        commands := parseComment(comment)
    ...
    for _, comment := range comments {
        if _, allowed := requesterToComments[comment.User.Login]; !allowed {
            continue
        }
        for target, chain := range parseComment(comment) {

### [nit] The review-permalink assertion passes for the wrong reason
- where: `cmd/external-plugins/cherrypicker/server_test.go:817` (setup at `:661`)
- concern: the added `cherrypick/release-1.14` label can take over that branch's requester, so the response link for `release-1.14` is nondeterministic; the joined-comment check still passes because `release-1.16`'s response contains the review URL. Assert the response per branch instead of searching the concatenated blob.
- disposition: follow-up at best — test rigor, not a product risk.
- excerpt: |
    if !strings.Contains(strings.Join(ghc.comments, "\n"), "https://example.com/review/1") {
        t.Error("merge replay response missing review permalink")
    }

### [nit] Synthetic comment event has an undocumented coupling contract
- where: `cmd/external-plugins/cherrypicker/server.go:214-220`
- concern: `handleReview` fabricates an `IssueCommentEvent` with `PullRequest: &struct{}{}`, `Action: created`, and a comment with no ID, silently depending on `handleIssueComment`'s exact early validation and on `FormatICResponse` using only `Body`/`HTMLURL`/`User`. A short comment naming the synthetic fields would prevent drift (e.g. future comment-ID-based dedup would collapse every review to ID 0).
- disposition: follow-up.
- excerpt: |
    return s.handleIssueComment(log, github.IssueCommentEvent{
        Action:  github.IssueCommentActionCreated,
        Repo:    event.Repo,
        Issue:   github.Issue{Number: event.PullRequest.Number, State: event.PullRequest.State, PullRequest: &struct{}{}},
        Comment: reviewComment(event.Review),
    })

### [nit] Pre-existing panic in `parseComment`, now reachable from reviews
- where: `cmd/external-plugins/cherrypicker/server.go:355-363`
- concern: a body ending in `/cherrypick   ` matches the regex with `match[1] == " "`, so `strings.Fields` returns an empty slice and `targetBranches[0]` panics; the handler runs in a goroutine with no recover, so it takes the process down. This is pre-existing for comments, but the PR adds review bodies as another way in; a `if len(targetBranches) == 0 { continue }` guard is a cheap follow-up.
- disposition: follow-up — pre-existing, out of this diff's scope.
- excerpt: |
    for _, match := range cherryPickRe.FindAllStringSubmatch(comment.Body, -1) {
        targetBranches := strings.Fields(match[1])
        targetBranch := targetBranches[0]

### [question] Live handling can race merge replay
- where: `cmd/external-plugins/cherrypicker/server.go:211-221`
- concern: if a submitted review is processed after the PR has merged (approval immediately followed by an auto-merge), `handleIssueComment` sees a merged PR and creates the cherry-pick, then replay re-attempts the same review/branch and posts a redundant "already cherry picked" or "pull request could not be created" response. The per-target lock prevents a duplicate PR, and issue comments share the race, but approvals are the typical merge trigger. Consider letting replay own pre-merge requests (would need `merged_at`, not currently parsed) or accept the duplicate response.
- disposition: follow-up (known race; the per-target lock and branch-exists check keep it to a redundant response).
- excerpt: |
    func (s *Server) handleReview(log logrus.FieldLogger, event github.ReviewEvent) (logrus.FieldLogger, error) {
        if event.Action != github.ReviewActionSubmitted || !submittedReview(event.Review) || strings.EqualFold(string(event.Review.State), string(github.ReviewStateDismissed)) {
            return log, nil
        }

## Resolved

### [should-fix] Docs example targets a nonexistent plugin service
- where: `site/content/en/docs/components/external-plugins/cherrypicker.md:34-43`
- concern: the snippet used `name: cherrypick` / `endpoint: http://cherrypick`, unlike the real deployments.
- disposition: dropped after discussion — the snippet is illustrative, the page does not document a concrete deployment, and the repo's plugin index uses `cherrypick` too.

### [question] Should dismissed reviews still supply commands at merge?
- where: `cmd/external-plugins/cherrypicker/server.go:198-205`, `:487-491`
- concern: dismissed reviews keep their commands at merge, unlike deleted issue comments.
- disposition: confirmed intentional on 2026-12-03 — review bodies are treated as comment content; dismissal concerns the code findings/approval, not the command. The docs already state this.

### [nit] One helper encoded two eligibility policies
- where: `cmd/external-plugins/cherrypicker/server.go:198-213`
- concern: `submittedReview` accepted `DISMISSED` while its only live caller immediately excluded it again, so the live-vs-replay split lived in two places.
- disposition: addressed in `e065fe36e` — `handleReview` now checks only `event.Action == github.ReviewActionSubmitted`, and the synthetic pending/dismissed state loop was removed from `TestReviewRequests`.

## Checked

- Live review commands go through `handleIssueComment`, so membership checks, open-PR acknowledgement, base-branch rejection, closed-unmerged rejection and immediate processing on merged PRs are the same code path as comments (`TestReviewRequests`, `TestReviewOnMergedPR`).
- `ListReviews` paginates in the prow client (`pkg/github/client.go:2747`), so merge replay does not silently lose older reviews on busy PRs.
- Hook already demuxes `pull_request_review` to external plugins listed under `events` (`pkg/hook/server.go:125`, `pkg/hook/server.go:185-221`), so the documented deployment step takes effect; entries with `events: []` already receive it.
- Chronological replay across comments and reviews works: the sort plus per-requester target map makes the newest request supply the permalink, and a later empty review or empty chain does not cancel an earlier command (`TestMergeReviewCommentChronology`, `testCherryPickPR`).
- Unauthorized targets and chains are dropped: the `fan` review/comment in `testCherryPickPR` contributes neither `unauthorized`, `unwanted` nor a chain.
- Pending reviews are excluded from replay; dismissed reviews are excluded live.
- No config schema, flag, CRD/proto or exported Go API changes; older binaries debug-skip `pull_request_review`, so rollback is safe.
- `gofmt` clean, `go vet` clean, `go test -p 1 ./cmd/external-plugins/cherrypicker/...` passes at `32418fa5a`.

## Open questions

- Chained branches are still keyed globally by target branch (`server.go:549-558`), not by requester, so a later authorized user's chain can attach to someone else's request for the same branch. Pre-existing and arguably what the chain means, but the PR is reworking this block.
- `ListReviews` adds one paginated API call to every merged PR, even in repos that never put commands in reviews. Probably fine through ghproxy, but worth a deliberate yes.
- The kueue `pull_request_review` subscription lives in kubernetes/test-infra and is untracked once #1076 closes; @ivnovakov agreed to file a follow-up issue — make sure that lands, for every existing cherrypicker entry and not just kueue.

## Followups

Tally: 5 accepted (4 deliver, 1 probe), 2 skipped (test-infra subscription config, synthetic-event comment).

### deferred-review: Make merge replay tolerant of listing failures
- mode: deliver
- necessity: should
- where: `cmd/external-plugins/cherrypicker/server.go:478-529`

```text
In kubernetes-sigs/prow, as post-merge followup to PR #1077 "Process cherry-pick commands in PR reviews" (head e065fe36e; apply against main once merged).

Task: make the merge-time replay in cmd/external-plugins/cherrypicker/server.go (handlePullRequestClosed) tolerant of partial listing failures. ListReviews and GetIssueLabels failures should be logged as warnings and replay should continue with the comments/PR body already fetched; ListIssueComments may stay fatal (or degrade explicitly to labels-only) - document the choice. Ensure the returned/logged error names the source that failed.

Acceptance criteria: a test where ListReviews fails still creates cherry-picks requested by comments/PR body; TestReviewListingError is updated to match the new contract; go test -p 1 ./cmd/external-plugins/cherrypicker/... and go vet pass; gofmt is clean.

Scope guard: no retries, backoff, metrics, or config flags; don't change which requests are eligible or the response format.
```

### safety: Guard parseComment against empty target lists
- mode: deliver
- necessity: should
- where: `cmd/external-plugins/cherrypicker/server.go:351-365`

```text
In kubernetes-sigs/prow, as post-merge followup to PR #1077 "Process cherry-pick commands in PR reviews" (head e065fe36e; apply against main once merged).

Task: harden parseComment in cmd/external-plugins/cherrypicker/server.go. Add an empty-slice guard after strings.Fields (if len(targetBranches) == 0 { continue }). Tighten cherryPickRe so the whitespace run cannot cross a newline (use [ \t]+ instead of \s+), so a bare /cherrypick line cannot consume the next line as its branch list.

Acceptance criteria: regression tests for (a) a body ending in "/cherrypick   " - no panic and no command; (b) "/cherrypick" alone followed by a blank line and text - no command parsed from the text; valid "/cherrypick release-1" parsing unchanged; full package tests pass.

Scope guard: don't redesign command parsing or add new syntax; no behavior change for well-formed commands.
```

### tech-debt: Collapse replay into one authorization-aware pass, key chains per requester
- mode: deliver
- necessity: could
- where: `cmd/external-plugins/cherrypicker/server.go:506-558`

```text
In kubernetes-sigs/prow, as post-merge followup to PR #1077 "Process cherry-pick commands in PR reviews" (head e065fe36e; apply against main once merged).

Task: rework the merge replay in handlePullRequestClosed to parse each body once, store requester -> commands, apply the membership filter, then build requesterToComments and the chain map from that filtered set. Key chains by (requester, target) so one user's chain cannot attach to another user's request for the same branch; when a branch is handled by a requester, use that requester's latest non-empty chain. Preserve: the latest request per user supplies the response permalink; a later empty review/chain does not cancel an earlier command.

Acceptance criteria: existing replay tests pass unchanged; add a test where two authorized users request the same target with different chains - the cherry-pick uses the chain of the requester whose request supplied the permalink; keep the unauthorized-chain test green.

Scope guard: don't change which reviews/comments are eligible, authorization rules, dispatch order, or the response/PR body formats.
```

### race: Guard live review processing against merge replay
- mode: deliver
- necessity: could
- where: `cmd/external-plugins/cherrypicker/server.go:211-221`

```text
In kubernetes-sigs/prow, as post-merge followup to PR #1077 "Process cherry-pick commands in PR reviews" (head e065fe36e; apply against main once merged).

Task: stop a submitted review from being processed twice when its webhook lands after the merge. Add merged_at to github.PullRequest (pkg/github/types.go, JSON merged_at) or fetch it, and in handleReview skip live processing when the PR is already merged and review.SubmittedAt <= merge time, letting handlePullRequestClosed replay own it. Keep live processing when the review was submitted after the merge.

Acceptance criteria: tests for (a) merged PR + review submitted before merge - no live cherry-pick, replay handles it; (b) merged PR + review submitted after merge - live cherry-pick; (c) open PR unchanged. Package tests pass.

Scope guard: don't build a general webhook-idempotency layer; don't change comment handling. If replay visibility cannot be guaranteed, report that and prefer the current behavior over silently dropping commands.
```

### tests: Probe merge-replay response attribution
- mode: probe
- necessity: could
- where: `cmd/external-plugins/cherrypicker/server_test.go:661`, `:817`

```text
In kubernetes-sigs/prow, as post-merge followup to PR #1077 "Process cherry-pick commands in PR reviews" (head e065fe36e; apply against main once merged).

Task: write throwaway tests around merge-replay response attribution in cmd/external-plugins/cherrypicker/server_test.go: same target branch requested by (i) a label and a review from different users, (ii) a comment and a review from the same user, (iii) two authorized users with different chains. Assert which requester and which permalink win in each case. Run them and classify each failure as a real implementation bug or a wrong expectation.

Acceptance criteria: all three cases exercised; every failure classified with evidence; if a real bug exists, apply only the minimal fix and report the failing case; if none, make no file changes. Delete the probe tests before finishing.

Scope guard: no style, test-harness, or unrelated fixes; the deliverable is a bug fix, never the tests.
```
