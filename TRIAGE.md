---
issue: kubernetes-sigs/prow#438
title: "Add regex support for branch matching in Tide status controller"
state: open
labels: kind/feature, triage/accepted, priority/backlog, area/tide
main_sha: b8e11f0643240639bdc942403f5d62697f68188d
triaged_at: 2026-12-15T23:55:44Z
verdict: accepted
refresh_log:
  - at: 2026-10-19T13:40:47Z
    since: 2026-06-02T09:01:39Z
    summary: "Issue remains open; stale lifecycle activity and four cross-referenced OpenShift release PRs were incorporated, including an unmerged regex-config attempt."
  - at: 2026-10-20T14:35:20Z
    since: 2026-10-19T13:40:47Z
    summary: "kaovilai removed the lifecycle/stale label; issue remains open with no new cross-references or main-branch changes."
  - at: 2026-12-15T23:19:00Z
    since: 2026-10-20T14:35:20Z
    summary: "No issue activity. Upstream main advanced 158 commits; #1083 split authored TideQuerySpec/TideQueryFragment from runtime TideQuery, so code anchors were re-anchored. No regex branch fields or implementation PRs."
  - at: 2026-12-15T23:55:44Z
    since: 2026-12-15T23:19:00Z
    summary: "petr-muller accepted the issue, applied triage/accepted and priority/backlog, and endorsed client-side post-query regex filtering over a branch-agnostic search, flagging status-controller, dedup, query-cost, and documentation interactions."
advice:
  advised_at: 2026-12-15T23:20:18Z
  based_on_triaged_at: 2026-12-15T23:19:00Z
---

## What the issue reports

The issue requests regular-expression matching for target branches in Tide status queries.

Since previous triage:
- The issue remains open. `lifecycle/stale` was added, and k8s-triage-robot posted the standard stale notice on 2026-10-19.
- Four OpenShift release PRs were cross-referenced: #83619 merged with branch-specific Tide config changes; #84020 merged as repository onboarding; #84118 closed unmerged after exact branch exclusions; #85777 closed unmerged after proposing `includedBranchesRe` for app-scoped branches.
- In #85777, a CodeRabbit review flagged `includedBranchesRe` as unsupported; upstream Prow main still has no corresponding Tide query fields.

Since previous triage (2026-10-19T13:40:47Z):
- On 2026-10-20 at 02:25:54Z, kaovilai commented `/remove-lifecycle stale`; the issue remains open and the stale label is gone.

Since previous triage (2026-10-20T14:35:20Z):
- No comments, state or label changes, or cross-references.
- Upstream main advanced from `6140261` to `b8e11f0` (158 commits). kubernetes-sigs/prow#1083 (merged 2026-12-07) split authored `TideQuerySpec`/`TideQueryFragment` from runtime `TideQuery`, but adds no regex branch fields; `constructQuery()` still emits exact `base:` qualifiers.

Since previous triage (2026-12-15T23:19:00Z):
- At 23:55:30Z, petr-muller commented `/triage accepted` and `/priority backlog`, endorsing the feature after recent Tide improvements (better search querying, dedicated query-spec data structure) while calling a good implementation "somewhat tricky".
- The maintainer's proposed approach is client-side post-query filtering: issue a broad query with no branch terms (positive or negative), then filter results with the regexes. Regexes may only narrow that result set, never broaden it.
- kubernetes-prow[bot] applied `triage/accepted` and `priority/backlog` at 23:55:32-33Z; the issue remains open.

## Findings

### [cause] GitHub Search API base: qualifier is exact-match only
- detail: Tide drives PR discovery via the GitHub Search API, translating `includedBranches`/`excludedBranches` entries into `base:"X"` / `-base:"X"` qualifiers. The GitHub Search API does not support regex for the `base:` qualifier, so patterns cannot be passed through directly.
- evidence: `pkg/config/tide.go:786-789`

### [cause] Branchprotector analogy is architecturally misleading
- detail: Branchprotector enumerates all branches via the GitHub Branches API and filters locally with compiled `*regexp.Regexp`. Tide has no equivalent enumeration step; it relies on GitHub to do the filtering server-side. The two components are not analogous.
- evidence: `cmd/branchprotector/protect.go:312-346`

### [related-code] TideQuery branch fields
- where: `pkg/config/tide.go:703-704, 718-719`
- excerpt: |
    ExcludedBranches []string `json:"excludedBranches,omitempty"`
    IncludedBranches []string `json:"includedBranches,omitempty"`

### [related-code] constructQuery branch qualifier generation
- where: `pkg/config/tide.go:786-789`
- excerpt: |
    for _, b := range tq.ExcludedBranches {
        queryString = append(queryString, fmt.Sprintf("-base:\"%s\"", b))
    }
    for _, b := range tq.IncludedBranches {
        queryString = append(queryString, fmt.Sprintf("base:\"%s\"", b))
    }

### [related-code] requirementDiff branch scoring (status only, not merge decisions)
- where: `pkg/tide/status.go:149-155`
- excerpt: |
    targetBranchDenied := slices.Contains(q.ExcludedBranches, string(pr.BaseRef.Name))
    targetBranchAllowed := len(q.IncludedBranches) == 0
    if slices.Contains(q.IncludedBranches, string(pr.BaseRef.Name)) {
        targetBranchAllowed = true
    }

### [related-code] branchprotector regex branch filtering
- where: `cmd/branchprotector/protect.go:312-346`
- excerpt: |
    var branchInclusions *regexp.Regexp
    if len(repo.Policy.Include) > 0 {
        branchInclusions, err = regexp.Compile(strings.Join(repo.Policy.Include, `|`))
    }
    // then filters against GetBranches() results locally

### [related-issue] GitHub Search API improvements
- ref: kubernetes-sigs/prow#482
- relevance: Explores GitHub's improved Search API; if GitHub adds regex support to base: qualifier the implementation becomes trivial.

### [related-pr] OpenShift config attempt to use regex branch matching
- ref: openshift/release#85777
- relevance: Proposed `includedBranchesRe` for app-scoped branch names, but closed unmerged on 2026-10-08; a CodeRabbit review flagged the selector as unsupported. This is a configuration attempt, not an implementation in Prow.

## Checked
- GitHub Search API `base:` qualifier is exact-match only — confirmed by reading `constructQuery()` and the GitHub Search API docs reference in the source comments (`pkg/config/tide.go:545`)
- `requirementDiff()` branch matching drives status display only, not merge decisions — a fix there alone would be insufficient
- No open PRs or issues in kubernetes-sigs/prow reference regex branch matching (searched 2026-12-15)
- branchprotector regex works via Branches API enumeration + local filtering — not applicable to Tide's search-based architecture
- Upstream main advanced to `b8e11f0643240639bdc942403f5d62697f68188d` (158 commits since triage); #1083 refactored Tide query types (`TideQuerySpec`, `TideQueryFragment`, `TideQuery`) and added named presets, but still has no regex branch fields. An implementation would have to extend `TideQueryFragment`/`TideQuery`, the preset union in `pkg/config/tide_query.go:153-154`, query validation, and `constructQuery()`
- petr-muller's 2026-12-15T23:55:30Z comment confirms the Search API constraint and selects client-side post-query filtering; main is unchanged since the re-anchor, so no implementation exists yet

## Next steps
- Do not post the earlier three-approach comment; petr-muller's 2026-12-15T23:55:30Z comment already chose the approach (client-side post-query regex filtering over a branch-agnostic search)
- Consider applying `help wanted` now that direction is set; keep `good first issue` off until the interaction risks are resolved
- When an implementation PR appears, check it against the maintainer's constraints: no positive or negative branch terms in the broad query, regexes only narrow results, existing `includedBranches`/`excludedBranches` remain exact-match, and status controller, query deduplication, broad-query cost, and documentation are addressed
- Require deployment testing for query cost and behavior, per petr-muller's 2025-05-05 comment on #439
- Monitor issue #482 for GitHub Search API improvements that could simplify the implementation

## Advice

The advice recorded at `2026-12-15T23:20:18Z` is superseded: petr-muller's 2026-12-15T23:55:30Z comment answered the approach question (client-side post-query filtering over a branch-agnostic search) and added `triage/accepted` / `priority/backlog`. Do not post the three-approach comment as drafted. Re-run `/triage:advise` for current maintainer actions.

## Open questions
- How should regex patterns be surfaced in config: new `includedBranchPatterns`/`excludedBranchPatterns` fields, or another shape, given existing exact-match fields must keep their semantics?
- Can a branch-agnostic query (all open PRs for a repo) stay affordable on large repositories, and how should query deduplication account for post-query filters?
- How should the status controller report PRs that the post-query filter excludes, given `requirementDiff()` currently only scores exact branch lists?
