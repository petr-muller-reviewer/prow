---
pr: kubernetes-sigs/prow#785
title: "spyglass/junit: deduplicate test detail row rendering"
head_sha: 4c035954f2d5d59720778ff3ae91fff96310696d
base: main
reviewed_at: 2026-10-29T15:22:12Z
verdict: approve
refresh_log:
  - at: 2026-10-29T15:22:12Z
    old_sha: 88ef2524d460e6ae9ee700246be31c3c3a8735bf
    new_sha: 4c035954f2d5d59720778ff3ae91fff96310696d
    summary: >-
      PR was rebased onto current main (new merge-base c06373a3e). The four-file
      PR patch is byte-identical to the reviewed one (same patch-id 43cce96d) —
      no code changes. Only PR-level activity: stale/rotten lifecycle labels and
      the rebase itself.
---

## Summary

- Extracts a shared `{{define "test-detail-rows"}}` sub-template replacing four near-identical inline copies of expandable test result row markup (top-level failed, top-level flaky, group failed, group flaky).
- Unifies CSS class namespace: `failure-*`/`flaky-*`/`group-*` collapsed to `detail-*`.
- Updates TypeScript selector in `lens.ts` and test expectation in `lens_test.go` to match.
- Net -243/+85 lines, pure mechanical deduplication.

Since previous review:
- 2026-10-29: force-pushed a rebase onto current `main` (merge-base `ae8e2d879` → `c06373a3e`); the PR's own diff is unchanged (identical patch-id, same 4 files, -243/+85).
- 2026-10-19: `k8s-triage-robot` applied `lifecycle/stale`; 2026-10-28 `petr-muller` removed it with `/remove-lifecycle stale`.
- No inline review comments and no reviews since `2026-06-30T17:32:00Z`.

## Findings

No findings.

## Checked

- The unified template introduces `{{if eq $numTest 1}}` to flaky code paths that previously lacked it. Verified in `lens.go:303-321` that flaky classification requires >= 2 test runs (mixed pass/fail), so the single-run branch is unreachable for `.Flaky` data. No behavioral change.
- Grepped entire repo for old CSS class names (`failed-layout`, `flaky-layout`, `group-layout`, `failure-name`, `flaky-name`, `group-name`, `failure-text`, `flaky-text`, `group-text`). No dangling references remain.
- `lens_test.go` expectation updated from `group-layout` to `detail-layout`, consistent with the rename.
- TypeScript selector in `lens.ts` updated from `.failure-name,.group-name,.flaky-name` to `.detail-name`.
- Section-level identifiers (`failed-tbody`, `flaky-tbody`, `group-tbody`, `group-header`) intentionally unchanged — they serve a different purpose (section organization, not row rendering).
- Re-verified after the 2026-10-29 rebase: upstream's intervening `lens_test.go` edits (`ptr.To` → `new()`) do not touch the `group-layout` → `detail-layout` assertion the PR changes, and upstream's `cmd/deck/static/style.css` growth adds no `detail-*`/`failure-*`/`flaky-*` rules that could collide with the renamed classes.

## Open questions

- None.
