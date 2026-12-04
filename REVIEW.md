---
pr: kubernetes-sigs/prow#792
title: "tide: batch independent GitHub searches"
head_sha: 5869c89e25eab68a5eb99025ceba86b6ea7c5e79
base: main
reviewed_at: 2026-12-04T11:42:17Z
verdict: request-changes
gate:
  decision: hold
  gated_at: 2026-12-04T13:57:41Z
  gated_head_sha: 014b2e606669ada764ff80c859b1a21bd0fc1848
  reviewed_head_sha: 5869c89e25eab68a5eb99025ceba86b6ea7c5e79
refresh_log:
  - at: 2026-12-04T11:42:17Z
    from: 5efc0360c1d67f91ef4864760e445c346adf8fca
    to: 5869c89e25eab68a5eb99025ceba86b6ea7c5e79
    summary: "Batches now send plain ISSUE searches with each rule's original query text; ISSUE_ADVANCED, AdvancedQuery and AdvancedOrgQueries were deleted, resolving the advanced-search dependency and memoization questions."
---

# Review

## Gate

**Hold.** Gated at `014b2e606`, whose tree is identical to the reviewed `5869c89e2` (a force-pushed squash with no content change), and GitHub still carries no human reviews or inline feedback. The unaddressed fallback should-fix is unchanged, so the decision stands.

Gating list:

- **Fallback gating and deadline — not addressed** (`REVIEW.md` [should-fix], `pkg/tide/query.go:95-121`, `pkg/tide/github.go:241`). Every batch error still retries all originals, and each retry opens a fresh five-minute context; rate-limit or auth failures multiply requests fivefold and a batch can hold its slot for roughly 30 minutes. Unblocks by retrying only batch-specific errors (missing or partial alias responses, >1,000 matches, resource limits) and sharing one deadline, or by justifying the amplification.
- **Advanced-search dependency — resolved.** Batches issue `search(type: ISSUE, ...)` with each rule's original query text; `ISSUE_ADVANCED` no longer appears in the codebase.
- **Page-budget serialization — can't-tell** (`REVIEW.md` [question], `pkg/tide/query_batch.go:79`). The shared 37-PR budget gives each active alias 7 PRs, so a batch of result-heavy rules pages sequentially with roughly five times the round trips of the same searches run in parallel. The PR measures only groups matching 0 and 7 PRs. Unblocks with a live check of a result-heavy group or an explicit "acceptable" call.
- **`query_id` label format — nit disposition** (`pkg/tide/query.go:56-63`). Sync series move from per-query indices to `1,2,3`; documented in `config.md` but not release-noted.

Merge risk:

- No exported Go API or config-schema breakage: the only exported additions are tests, `constructQuery` is unexported, and there are no new or removed JSON config fields versus `26152b225`.
- Behavioral risk spans every Tide sync deployment: batching is unconditional with no config toggle, and any systematic batch failure (secondary rate limits, timeouts) expands each batch into up to five sequential searches, reducing effective `max_query_concurrency`.
- Observability risk: the sync `query_id` metric label changes format, so dashboards and alerts keyed on per-query indices lose those series.
- Result correctness: independent aliases preserve per-rule semantics, and a test asserts each batched query's tokens equal its original `Query()`/`OrgQueries()` output, so no silent-omission risk was found.

## Verdict

Request changes. Batching independent searches as GraphQL aliases is the right shape and is well tested, but the batch fallback still fires on every error and re-runs all originals sequentially, each with a fresh five-minute deadline — so quota exhaustion multiplies requests fivefold and one slow batch can hold its concurrency slot for roughly half an hour.

## What this PR does

- Groups Tide queries by authentication scope (per org under GitHub Apps auth, one shared scope for personal tokens) and sends up to five of them as independent aliased `search` fields in a single GraphQL request, with `@include(if: $activeN)` skipping finished or unused aliases.
- Keeps every rule an isolated search: its original query text, cursor, and pagination state; results are simply concatenated, replacing the previous Boolean-union approach.
- Shares a 37-PR page budget across active aliases, shrinks pages on gateway timeouts and resource-limit errors, and caps a batch at 4,096 bytes of query text.
- Discards a failing batch's partial data and falls back to the original per-query searches inside the same `max_query_concurrency` slot; single queries, status updates, and blocker searches keep their existing request path on the same `ISSUE` type.

Since previous review:

- Batches now send `search(type: ISSUE, ...)` with each rule's untranslated query text (`pkg/tide/query_batch.go`, `pkg/tide/query.go`), dropping the `$searchType` variable and both query variants.
- `AdvancedQuery`/`AdvancedOrgQueries`, the `advanced` branch of `constructQuery`, and their tests were deleted (`pkg/config/tide.go` −56, `pkg/config/tide_test.go` −75); a new grouping test asserts batched text equals `Query()`/`OrgQueries()` output.
- Docs now describe batches as independent `ISSUE` searches.

## Findings

### [should-fix] Gate and bound the batch fallback
- where: `pkg/tide/query.go:95-121`
- concern: Any `searchBatch` error — rate limit, auth, connection, context deadline, a single alias's failure, or missing alias data — discards the batch and re-runs every original sequentially, and each `search` call opens its own fresh five-minute context (`pkg/tide/github.go:241`). During quota exhaustion one rejected request becomes five more, and the worst case holds a slot for about half an hour. The batch also shares one five-minute deadline across up to five aliases and all their pages (`pkg/tide/query_batch.go:61`), so a single slow rule can time out the whole batch and then trigger that fallback, where previously the deadline was per query. Retry only when the batch is the likely cause (missing or partial alias responses, >1,000 matches, resource limits) and share one deadline across batch and fallback.
- excerpt: |
    prs, err := gi.searchBatch(query, group, end)
    if err == nil {
        return prs, nil
    }
    ...
    for _, original := range group.queries {
        results, err := gi.search(query, gi.logger, original.text, time.Time{}, end, group.org)

### [question] Page budget may serialize result-heavy batches
- where: `pkg/tide/query_batch.go:79`
- concern: Because the 37-PR budget is shared, five active aliases request 7 PRs each. For a group where several rules return more than a page, the batch needs roughly as many round trips as five parallel searches but performs them strictly sequentially — potentially ~5x the latency for that group. The live checks cover only sparse groups (0 and 7 matches); was a group where most rules are result-heavy measured, and is that serialization acceptable?
- excerpt: |
    pageSize := pageBudget / active

### [nit] `query_id` label format changes
- where: `pkg/tide/query.go:56-63`
- concern: The sync `query_id` label changes from a single index to comma-separated batch indices, so dashboards and alerts keyed on per-query series silently lose their data. The config docs mention the new format; a line in the PR description or release notes would help operators notice.
- excerpt: |
    func (g searchQueryGroup) id() string {
        var indices []string
        for _, query := range g.queries {
            indices = append(indices, strconv.Itoa(query.index))
        }
        return strings.Join(indices, ",")
    }

### [nit] Document what "unsupported" means now
- where: `site/content/en/docs/components/core/tide/config.md:84`
- concern: The fallback paragraph still lists "unsupported by the GitHub server" as a trigger, but the batch no longer depends on a server-version-specific search type. Either drop the clause or say what would make a batch unsupported (e.g. a server that rejects aliased searches with `@include`).
- excerpt: |
    If a batch fails, is unsupported by the GitHub server, or any field matches more
    than GitHub's 1,000-result limit, Tide retries the original queries separately.

## Resolved

- [blocking] Use the supported GraphQL search type — resolved: every Tide search, including batches, now uses `ISSUE`; `ISSUE_ADVANCED` is gone.
- [should-fix] Keep same-org repository alternatives disjunctive — moot: batches send each rule's original legacy text, where spaces between repository qualifiers are OR, so no rewriting is needed.
- [should-fix] Preserve repository OR in dashboard fallback queries — moot: the dashboard query stays on legacy search, where spaces between repository qualifiers are OR.
- [question] Latency tradeoff is always on — docs describe batches as reducing HTTP requests and state that point savings depend on results; no sync-speed claim remains.
- [question] Do batched aliases still need `ISSUE_ADVANCED`? — resolved in `5869c89e2`, which switches batches to `ISSUE` with the original query text and deletes `AdvancedQuery`/`AdvancedOrgQueries`.
- [question] Cache an unsupported advanced-search result — moot: advanced search is no longer used.
- [nit] Strengthen `TestQueryCombinesSearches` — `TestSearchBatchGraphQLRoundTrip` serializes through a real client and asserts aliases, per-alias query variables, and inactive fields.

## Checked

- Aliases and `@include` render correctly through the vendored client: `shurcooL/graphql` writes struct tags verbatim, and the round-trip test runs the real `githubv4` client against an httptest server and inspects the generated query and variables.
- Response decoding maps `search0`–`search4` back to fields via the tag alias; a missing active alias is treated as an error, not an empty result.
- Per-field cursors, skipping completed aliases, the non-advancing-cursor guard, resource-limit page shrinking, the per-alias 1,000-result limit, and partial-batch discard all have tests.
- Page-budget arithmetic (`37/active`, floor of 5 per alias), the five-query and 4,096-byte caps, auth-scope grouping, and the single-query path.
- Query text is untouched: `TestGroupSearchQueries` compares each batched query's token multiset against `Query()`/`OrgQueries()`, so no advanced-vs-legacy semantic drift remains.
- `go test ./pkg/tide/... ./pkg/config/...` passes in a checkout of `5869c89e2`.
- No live GitHub API calls were made; the PR's live-check table is taken at face value.

## Open questions

- What does the shared page budget do to a batch where most rules return more than one page?
- Can the fallback be limited to batch-specific failures and share one deadline across the batch and its retries?
