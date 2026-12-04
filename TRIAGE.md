---
issue: kubernetes-sigs/prow#1095
title: "tide: status controller cannot recover once the incremental search window starts timing out"
state: open
labels: ""
main_sha: 6e2a91d07ac0820857057ba2d3cf77243969e5c6
triaged_at: 2026-12-03T23:02:50Z
verdict: accepted
legitimacy: LEGITIMATE
effort: 3
recommended_labels: [kind/bug, area/tide, priority/important-longterm]
advice:
  advised_at: 2026-12-04T16:34:08Z
  based_on_triaged_at: 2026-12-03T23:02:50Z
---

# Triage

## Verdict

`accepted` — a real control-flow bug in Tide's status controller, partly mitigated on `main` but not fully closed.

The incremental per-org search leaves `LatestPR` unchanged whenever a shard returns zero results, including a total failure such as a 504 on page one. The next sync therefore retries a strictly larger window; once that window always times out, the controller cannot self-recover. A `--status-path` collision with `status-reconciler` silently unmarshalled an unrelated document as zero-valued state, which reset every cursor to zero and seeded the reporter's multi-day window. The Sep 30–Oct 7 page-shrink fixes (`26684132c..930bf73c8`) materially reduce the first-page-504 case, but the reported build (`v20260920-62485cd77`) predates them, so a retest on current `main` is the key missing data point. The residual ratchet needs a coverage-safe fix rather than a bare cursor reset, which is why effort is assessed at Level 3.

## What the issue reports

- On a large deployment (one org, 22 repos), the Tide status controller stopped posting `tide` statuses for that org for ~2.5 days.
- A failed search returns zero results, so the window start never advances; the query grows until it always exceeds GitHub's ~10s GraphQL budget.
- Stale status means new head SHAs have no `tide` context, so PRs with `tide` as a required check show `Expected` and are filtered out of the pool.
- The outage started after `--status-path` pointed at the same GCS object as `status-reconciler`; `load()` ignored the mismatch and reset all cursors.
- Four `pingcap/tidb` PRs were stranded, one fully green and approved for ~4.5h, until the cursor was reset manually.

## Findings

### [reproducibility] Reported only on a pre-fix fork build; not reproduced locally

- detail: The reporter measured timeouts at 3h windows, but their build predates the Sep 30–Oct 7 page-shrink and retry fixes, so current-`main` behavior is unverified.
- evidence: `v20260920-62485cd77` predates `26684132c`, `e7e19680f`, `7cd8b4253`, `1cf0a9f75`, `930bf73c8`.

### [cause] Zero-result shard never advances the cursor

- detail: A shard that returns no results, including a total failure, returns without updating `LatestPR`, so the next period searches a larger window.
- evidence: `pkg/tide/status.go:711-716`

```go
if len(result) == 0 {
    log.Debug("no new results")
    return
}
```

### [cause] Total shard failure abandons the entire sync

- detail: If the aggregate error is non-nil and no PRs were collected, the status sync returns nil and retries the same, now larger, window next period.
- evidence: `pkg/tide/status.go:745-751`

```go
if len(prs) == 0 {
    log.Error("Search failed")
    return nil
}
```

### [cause] Silent state collision resets every cursor

- detail: `load()` unmarshals the configured object into `map[string]storedState` with unknown fields ignored, so a `status-reconciler` document parses as zero-valued entries with no warning.
- evidence: `pkg/tide/status.go:523-555`

```go
var stored map[string]storedState
if err := yaml.Unmarshal(buf, &stored); err != nil {
    var singleStored storedState
    if singleStoredErr := yaml.Unmarshal(buf, &singleStored); singleStoredErr == nil {
        stored = map[string]storedState{"": singleStored}
    } else {
        entry.WithError(err).Warn("Cannot unmarshal stored state")
        return
    }
}
```

### [related-code] Incremental status search control flow

- where: `pkg/tide/status.go:640-752`
- excerpt: |
    latestPR := sc.storedState[org].LatestPR
    result, err := sc.ghProvider.search(sc.ghc.QueryWithGitHubAppsSupport, sc.logger, query, latestPR.Time, now, org)
    ...
    if len(result) == 0 {
        log.Debug("no new results")
        return
    }
    latest := result[len(result)-1].UpdatedAt
    sc.storedState[org] = storedState{LatestPR: metav1.Time{Time: latest.Add(-30 * time.Second)}, PreviousQuery: sc.storedState[org].PreviousQuery}

### [related-code] Search pagination with page-size shrink

- where: `pkg/tide/github.go:262-270`, `pkg/tide/github.go:286-350`
- excerpt: |
    maxSearchPageSize = 37
    minSearchPageSize = 5
    ...
    if (isGatewayTimeout(err) || isSearchResourceLimit(err)) && pageSize > minSearchPageSize && ctx.Err() == nil {
        pageSize = max(pageSize/2, minSearchPageSize)
        vars["searchPageSize"] = githubql.Int(pageSize)
        continue
    }

### [related-code] queryResult classifies zero-result errors

- where: `pkg/tide/github.go:207-216`
- excerpt: |
    func queryResult(err error, resultCount int) string {
        if err == nil {
            return "success"
        }
        if resultCount == 0 {
            return "error"
        }
        return "partial"
    }

### [related-issue] PR silently drops out of the pool with no status

- ref: kubernetes-sigs/prow#777
- relevance: Same family: a PR is excluded from the pool and receives no status update, with no recovery path.

### [related-issue] PR excluded for unfetchable changed files gets no status

- ref: kubernetes-sigs/prow#937
- relevance: Same family: Tide drops a PR and never reports the reason via a status context.

## Checked

- Cross-references timeline for #1095: none; no linked PRs or issues.
- Similar-issue searches: `tide status timeout`, `status controller search`, `tide search` — no duplicate. #841 and #848 are `status-reconciler` issues (different component) and are closed.
- Confirmed no open PR references #1095.
- Confirmed `main` still has the zero-result/no-advance branch and the `load()` fallback (`6e2a91d07ac0820857057ba2d3cf77243969e5c6`).
- Confirmed `TestStatusControllerSearch` (`pkg/tide/status_test.go:2333`) covers only sharding/concurrency and returned PRs; no cursor-ratchet, window-bound, or `load()`-validation tests.
- Confirmed page-shrink behavior has tests (`pkg/tide/github_test.go` around lines 941-1105).

## Next steps

- Ask @wuhuizuo to retest on a build including `26684132c..930bf73c8` (current `main`) and report whether the affected org recovers, with query page-size/timeout logs.
- Decide whether the `--status-path` collision should become a separate hardening issue: strict `load()` validation plus a collision-proof default object name.
- If the residual ratchet is confirmed, implement bounded/sharded catch-up with cursor advance only after full window coverage, and add regression tests for cursor-not-advanced-on-failure.
- Apply labels: `kind/bug`, `area/tide`, `priority/important-longterm`.
- No maintainer decision recorded yet; the briefing ran 2026-12-04 with no technical questions.

## Advice

No change since triage: issue still `OPEN`, no labels/assignees/milestone, no comments after
`triaged_at`, and no cross-referenced or connected PRs. The menu below mirrors `## Next steps`
with concrete commands; none has been executed.

### 1. Apply labels (discoverability)

Accepted bug in Tide; effort is Level 3, so no `good first issue`. None of these are applied yet.

```bash
gh issue edit 1095 --repo kubernetes-sigs/prow \
  --add-label "kind/bug" --add-label "area/tide" --add-label "priority/important-longterm"
```

### 2. Ask the reporter to retest on current `main`

The reported build predates the Sep 30–Oct 7 fixes; a retest is the single missing data point.
Builds on @petr-muller's existing comment rather than repeating it.

```bash
gh issue comment 1095 --repo kubernetes-sigs/prow --body "> *This was generated by AI during triage.*

Thanks for the detailed writeup. A series of fixes targeting this class of problem landed between Sep 30 and Oct 7 (\`26684132c..930bf73c8\`), and your build \`v20260920-62485cd77\` predates them.

Could you retest on a build that includes those fixes and let us know:
1. Does the affected org recover on its own, with the page-size-shrink / timeout log lines?
2. Is \`--status-path\` still shared with \`status-reconciler\` in your deployment?
3. Are you using GitHub Apps auth (per-org cursors) or a single combined query?
4. Roughly how many PRs fall in the 2.5-day window?

If the window still ratchets, we will look at bounding/sharding the catch-up so the cursor cannot get stuck."
```

### 3. Optional: separate hardening issue for the state collision

The `--status-path` collision that reset every cursor is a distinct, cheap fix (strict `load()`
validation + collision-proof default object name) and need not block this issue.

```bash
gh issue create --repo kubernetes-sigs/prow \
  --title "tide: validate --status-path state and avoid status-reconciler collision" \
  --body "> *This was generated by AI during triage.*

\`statusController.load()\` (\`pkg/tide/status.go:523-555\`) unmarshals the configured object into \`map[string]storedState\` with unknown fields ignored, so pointing \`--status-path\` at a document written by \`status-reconciler\` silently resets every cursor to zero. Reject documents that do not look like stored Tide state and give the status state a default object name that cannot collide.

Split out from #1095."
```

## Open questions

- Could you retest on a build that includes the Sep 30–Oct 7 fixes (anything after `930bf73c8`) and tell us whether the org recovers on its own, with the page-size/timeout log lines?
- Is `--status-path` still shared with `status-reconciler` in your deployment, which would confirm the cursor-reset trigger?
- Are you using GitHub Apps auth (per-org cursors) or a single combined query (no per-org isolation)?
- Roughly how many PRs fall in the 2.5-day window, so we can judge whether page size 5 alone is sufficient?
- Would you accept Tide posting a `pending` context for pool PRs that lack one, to break the deadlock at its source?
