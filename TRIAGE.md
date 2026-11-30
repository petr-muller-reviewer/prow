---
issue: kubernetes-sigs/prow#913
title: "Expose a public API for Tide status and blocking checks per PR"
state: open
labels: lifecycle/stale
main_sha: 88f56c0e89c868ec4e6bf0305fe23c7efa984ae7
triaged_at: 2026-11-30T14:57:15Z
verdict: accepted
advice:
  advised_at: 2026-11-30T15:04:32Z
  based_on_triaged_at: 2026-11-30T14:57:15Z
refresh_log:
  - at: 2026-11-30T14:57:15Z
    since: 2026-08-31T17:41:26Z
    summary: "k8s-triage-robot applied lifecycle/stale on 2026-11-29; no new human comments, no cross-references, no linked PRs, state still open. Upstream main advanced 268 commits (88f56c0..6dceccd) with tide/deck changes but still no per-PR status API."
---

# Triage

## Since previous triage (2026-08-31)

- 2026-11-29T09:19:04Z: `k8s-triage-robot` commented with the standard 90-day-inactivity notice and applied `lifecycle/stale` (`kubernetes-prow[bot]`, 09:19:06Z). First label ever on the issue; frontmatter `labels:` was empty before.
- No human comments, no `cross-referenced`/`connected` timeline events, no linked or closing PRs, issue still `open`.
- Upstream `main` moved from `88f56c0e89c868ec4e6bf0305fe23c7efa984ae7` to `6dceccd023bddef7f0d2afe6b8302d749132ef84` (268 commits, including ~14 touching `cmd/deck`/`pkg/tide`). Re-checked the surface: `cmd/deck/main.go:554-555` still registers only `/tide.js` and `/tide-history.js`, and `pkg/tide/status.go` still produces only free-text commit-status descriptions (`statusNotInPool` at `pkg/tide/status.go:52-55`, `expectedStatus` at `:277`). The `[cause]` finding and all open questions stand; only line numbers moved slightly (`Controller.ServeHTTP` is now `pkg/tide/tide.go:442`, and `syncController.ServeHTTP` from the `[related-code]` finding no longer exists in main, folded into `statusController`).

## Findings

### [cause] No per-PR structured status API exists
- detail: Tide exposes pool-shaped JSON (`/tide.js`) and a free-text GitHub commit-status description, but nothing answers "for org/repo#N, what's Tide's verdict and structured blocking reason(s)" in one call.
- evidence: `cmd/deck/main.go:553-554` (route registration), `pkg/tide/status.go:277` (`expectedStatus`, free-text only).

### [related-code] Existing pool JSON endpoints
- where: `cmd/deck/main.go:1334-1362` (`handleTidePools`), `cmd/deck/main.go:1365-1382` (`handleTideHistory`)
- excerpt: |
    mux.Handle("/tide.js", gziphandler.GzipHandler(handleTidePools(cfg, ta, logrus.WithField("handler", "/tide.js"))))
    mux.Handle("/tide-history.js", gziphandler.GzipHandler(handleTideHistory(ta, logrus.WithField("handler", "/tide-history.js"))))
- relevance: Dumps all pools (`tide.PoolForDeck`: SuccessPRs/PendingPRs/MissingPRs/BatchPending/Action/Blockers) across every org/repo/branch Tide manages. A client must fetch the whole payload and scan for one PR; no reason field is included.

### [related-code] Source of pool data
- where: `pkg/tide/tide.go:372` (`Controller.ServeHTTP`), `pkg/tide/tide.go:625` (`syncController.ServeHTTP`)
- relevance: Backing data source for `/tide.js`; a per-PR endpoint would look up the same in-memory `pools` rather than inventing new state.

### [related-code] Only existing per-PR "reason" text
- where: `pkg/tide/status.go:277-395` (`expectedStatus`)
- excerpt: |
    // statusNotInPool is a format string used when a PR is not in a tide pool.
    statusNotInPool = "Not mergeable.%s"
    ...
    return github.StatusError, fmt.Sprintf(statusNotInPool, fmt.Sprintf(" Merging is blocked by issue%s %s.", s, strings.Join(numbers, ", "))), nil
- relevance: This is the text posted as the GitHub `tide` commit-status description — the only place a per-PR "why" currently exists. It's unstructured, unversioned prose, not a stable API (this is exactly what the author calls error-prone to parse).

## Checked

- Confirmed `/tide.js` and `/tide-history.js` already exist as public, undocumented JSON endpoints — ruled out "no API exists at all"; gap is specifically per-PR + structured reason.
- Confirmed the GitHub `tide` status context description (`pkg/tide/status.go`) is the only existing per-PR reason text, and it is free text.
- Casual scan for duplicate open issues by title/body found none; not exhaustively searched against closed issues.
- 2026-11-30 refresh: re-verified against `upstream/main` @ `6dceccd` that no tide per-PR/status endpoint was added since the original triage (see "Since previous triage").

## Next steps

- Decide on the `lifecycle/stale` label before it escalates (times out to `lifecycle/rotten` after ~30 more days, then auto-close): either `/remove-lifecycle stale` with a design comment if the feature is still wanted, or `/close` if not. This is now the most time-sensitive action.
- Ask author to confirm whether `/tide.js`/`/tide-history.js` were already considered and found insufficient (sharpens issue scope).
- Apply labels: `kind/feature`, `area/tide`, `area/deck`.
- If a maintainer wants to pursue this, next concrete step is a design comment proposing the response schema/reason taxonomy before any PR is opened.

## Advice

Live state check (2026-11-30): still `open`, only label is `lifecycle/stale`, no assignee, no milestone, no linked or cross-referenced PRs, no comments since `triaged_at`. Nothing in flight — the triage's `## Next steps` are still the right actions, but the stale label makes two of them time-sensitive (~2026-12-29 it becomes `lifecycle/rotten`, then auto-closes ~30 days later).

**1. Label it properly and clear the stale label (one edit).**
Rationale: `Findings` establish this is a real feature gap, not a bug, and neither `kind/*` nor `area/*` was ever applied; `kind/api-change` exists in the repo and fits an "expose a public API" request. `lifecycle/stale` is the only label right now, and removing it is what buys the issue time.

```
gh issue edit 913 --repo kubernetes-sigs/prow \
  --add-label "kind/feature,area/tide,area/deck,kind/api-change" \
  --remove-label "lifecycle/stale"
```

Add `help wanted` to the same command only if a maintainer is willing to shepherd outside contributions (the issue is otherwise well-scoped enough for that).

**2. Ask the author the scope questions from `## Open questions`.**
Rationale: the `[cause]` finding says `/tide.js` already exposes pool-shaped data, so the first thing to settle is whether the author knows about it and why scanning it is insufficient; the schema/route questions drive most of the implementation effort.

```
gh issue comment 913 --repo kubernetes-sigs/prow --body "$(cat <<'EOF'
> *This was generated by AI during triage.*

Thanks for the write-up. Two things before this can be scoped into an implementable design:

- Deck already serves `/tide.js` and `/tide-history.js` (`cmd/deck/main.go:554-555`), which dump all Tide pools including per-PR `Action` and `Blockers`, plus the `tide` commit status, whose description carries a free-text blocking reason (`pkg/tide/status.go`, `expectedStatus`). Were those considered and found insufficient? If so, what specifically is missing — the per-PR lookup (avoiding a full-pool fetch), a structured/stable reason taxonomy instead of prose, or both?
- What response shape do you have in mind? In particular: should blocking reasons be fixed reason codes (e.g. `missing-required-context`, `needs-rebase`, `blocked-by-issue`) or a free enumeration of human-readable strings? And should the route follow the existing `*.js` JSON-dump convention or a REST-ish `/tide/status?org=&repo=&pr=`?

One constraint worth stating up front: `/tide.js` serves Tide's in-memory state, so a per-PR endpoint would inherit the same staleness (up to one sync interval). If you need fresh evaluation per request, say so — that is a materially different design.
EOF
)"
```

**3. Milestone/project.** Rationale: nothing is scheduled and the repo has no milestone on the issue; skip unless a maintainer wants this on a release-tracking board. No command — this is a judgment call.

**4. No PR to review.** Rationale: timeline has no `cross-referenced`/`connected` events and no closing PR references, so there is no duplicate effort to avoid.

## Open questions

- Should the new API report live/in-memory state only (matches `/tide.js` staleness) or trigger a fresh evaluation for the requested PR?
- What response shape/taxonomy for "blocking reasons" is desired — free enumeration vs. fixed reason codes? This drives most of the implementation effort.
- Should this be REST-ish (`/tide/status?org=&repo=&pr=`) or follow the existing `*.js` JSON-dump naming convention?
- Any concern about making Tide's per-PR status easily scriptable/pollable from a load/abuse perspective, even though it's cheap in-memory data?
