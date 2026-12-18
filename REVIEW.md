---
pr: kubernetes-sigs/prow#754
title: "Fix pagination prefix duplication on GHE with redirect"
head_sha: 55cf6c6a64cb5f32d03ae849685a83076f5db4a3
base: main
reviewed_at: 2026-10-19T12:36:49Z
verdict: approve
refresh_log:
  - previous_head_sha: 55cf6c6a64cb5f32d03ae849685a83076f5db4a3
    new_head_sha: 55cf6c6a64cb5f32d03ae849685a83076f5db4a3
    summary: "No code changes; recorded new discussion linking this fix to a deferred review finding on PR #748."
gate:
  decision: hold
  gated_at: 2026-10-19T12:39:27Z
  gated_head_sha: 55cf6c6a64cb5f32d03ae849685a83076f5db4a3
  reviewed_head_sha: 55cf6c6a64cb5f32d03ae849685a83076f5db4a3
---

## Gate

**Decision: hold**

The code head is unchanged from the approved local review, and the change is narrowly scoped to internal pagination URL construction. Prucek's June 24 comment explicitly put the PR on hold for @jmguzik or until the author was ready. On October 19, the author explained that this PR addresses a review finding deferred from PR #748, but the discussion does not clearly confirm that the hold is lifted. Ask Prucek or @jmguzik to confirm this follow-up satisfies the concern and clear the hold before merging.

### Gating list

- **Borderline — @Prucek, issue comment (2026-06-24):** `/hold for @jmguzik or whenever you are ready`. The author has since explained the relationship to the deferred PR #748 finding, but no explicit confirmation that the hold is lifted appears in the discussion. Recommended disposition: confirm with Prucek or @jmguzik that this change closes the follow-up and the hold can be removed.

### Independent merge risk

- No notable API or configuration risk: exported interfaces and endpoint configuration are unchanged. The behavior change is limited to pagination URL assembly for all callers of `readPaginatedResults`; the existing and added tests cover ordinary pagination, a GHE base path, redirects, and GHE with redirects. The local review noted a theoretical host/port normalization mismatch, but judged it impractical; it remains a low-probability residual risk for GHES deployments whose `Link` host spelling differs from the configured endpoint.

## What this PR does

Fixes pagination prefix duplication for GitHub Enterprise requests that redirect.

Since previous review:

- No code changes: the PR head remains `55cf6c6a64cb5f32d03ae849685a83076f5db4a3`.
- On 2026-10-18, k8s-triage-robot posted its standard inactivity and lifecycle guidance.
- On 2026-10-19, jmguzik asked whether the issue had affected Prow; petr-muller replied that this change addresses a review finding on PR #748 that had been deferred to follow-up, and tagged the original PR author.

## Findings

None.

## Checked

- Host matching correctness: `url.Parse` on `c.bases` entries yields expected `Host`/`Path`. Empty path for github.com, `/api/v3` for GHE. `TrimPrefix` behaves correctly in both cases.
- Fallback when no base matches: prefix stays empty, `TrimPrefix` is no-op, full `RequestURI` used. Not a regression from old code.
- `url.Parse` failures on bases silently skipped via `err == nil` guard. Appropriate since invalid bases fail at request construction.
- First-match semantics correct: `c.bases` entries are distinct hosts for failover, not same-host-different-path.
- Test matrix complete: non-GHE+redirect (existing), GHE without redirect (existing), GHE+redirect (new test).
- No caller impact: function signature unchanged, change internal to pagination loop.
- Port normalization mismatch theoretically possible but practically impossible.

## Open questions

None.
