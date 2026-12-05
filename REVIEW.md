---
pr: kubernetes-sigs/prow#1117
title: "config: allow job configs with differing prow_ignored values"
head_sha: f0e7bf5b337f2dcc2032248a7ef2380e3ac8fe18
base: main
reviewed_at: 2026-12-05T00:44:24Z
verdict: approve
---

# Review

## Verdict
Approve with non-blocking suggestions. This is a correct, low-risk bug fix: it turns the #1059 `prow_ignored`
conflict error into a deterministic first-wins merge over an opaque field that no Prow controller reads.

The change replaces the three-way `prow_ignored` switch (and its `bytes.Equal` conflict error) in
`mergeJobConfigs` with "keep `a`, else take `b`". Because `mergeJobConfig` passes the main Prow config as `a`,
the main config wins over job configs; because `readFile` passes the accumulated config as `a`, earlier files
win over later ones. Tests cover both, under `Load` and `LoadStrict`, and `go test ./pkg/config/`, `go vet`,
and `gofmt` are clean. Deployment risk is LOW: this is a monotonic error-to-success relaxation with no schema
or struct-tag change. The only follow-ups are documentation and observability, flagged independently by
multiple reviewers, and none block merge.

## What this PR does
- Replaces `mergeJobConfigs`' three-way `prow_ignored` switch and conflict error with a nil-fallback that keeps `a`'s value when set.
- Establishes precedence: main Prow config beats job configs; among job config files, the first in path order wins.
- Migrates the two "conflict" tests to assert value preservation and adds a three-file differing-values case.
- Keeps #1059's single-file `prow_ignored`/`decorate_all_jobs` preservation and duplicate-preset rejection.
- Nets a small deletion; no config schema, struct tag, or generated-code changes.

## Findings

### [should-fix] Document the first-wins precedence on the exported field
- where: `pkg/config/config.go:141-143`
- concern: The exported `JobConfig.ProwIgnored` doc only explains unknown-field validation; the new merge precedence lives solely in an unexported helper. Add a line stating that when merging, the first non-nil value wins (main config beats job configs). Flagged by Code Quality and Maintainability.
- excerpt: |
    // ProwIgnored is a well known, unparsed field where non-Prow fields can
    // be defined without conflicting with unknown field validation.
    ProwIgnored *json.RawMessage `json:"prow_ignored,omitempty"`

### [should-fix] Make the helper comment name `a` and the reason
- where: `pkg/config/config.go:2078-2081`
- concern: "the first value is kept" doesn't say that "first" means argument `a`, so a future caller reversing arguments would silently change which block survives. State that `a` wins and briefly say why (per-file generator blocks; Prow doesn't interpret the field, so only one needs to survive). Flagged by Maintainability; the precedence ambiguity also noted by Code Quality.
- excerpt: |
    // mergeJobConfigs combines jobs and presets and rejects duplicate preset labels.
    // Any input can enable decoration by default for the combined config. Ignored
    // metadata is opaque and may differ between inputs, in which case the first
    // value is kept.
    func mergeJobConfigs(a, b JobConfig) (JobConfig, error) {

### [should-fix] Log when a differing `prow_ignored` is discarded
- where: `pkg/config/config.go:2117-2121`
- concern: When `a` and `b` both set `prow_ignored` to different values, `b`'s block is dropped with no trace. Harmless today since nothing reads the field, but a trace/debug log would make a future "my block disappeared" diagnosable at negligible cost. Flagged by Maintainability and Deployment Risk.
- excerpt: |
    c.DecorateAllJobs = a.DecorateAllJobs || b.DecorateAllJobs
    c.ProwIgnored = a.ProwIgnored
    if c.ProwIgnored == nil {
        c.ProwIgnored = b.ProwIgnored
    }

### [nit] Cover differing values with the `fileFirst` variant
- where: `pkg/config/config_test.go:3930,3995-3999`
- concern: The new "differing ignored metadata keeps the first value" case only exercises directory-first ordering. Pairing it with `fileFirst` would lock in that path order, not input kind, decides the winner. Minor coverage gap; the behavior itself is correct.

## Checked
- Traced precedence: `mergeJobConfig` passes the main config as `a`; `readFile` passes the accumulated config as `a`; `filepath.Walk` visits files in lexical order.
- `ProwIgnored` is an opaque `*json.RawMessage` escape hatch for `DisallowUnknownFields`; no Prow controller reads it (only merge/copy, deepcopy generation, tests).
- In-repo `.prow.yaml`: `ProwYAML.ProwIgnored` is a separate struct not routed through `mergeJobConfigs`; unchanged by this PR.
- `go test ./pkg/config/ -count=1` passes; `go vet ./pkg/config/` and `gofmt -l` are clean.
- `TestLoadJobConfigSettings` runs every case under both `Load` and `LoadStrict` (config_test.go:4210-4216).
- `bytes`/`errors` imports remain used elsewhere; no leftover references to the removed conflict error.
- Deployment: no breaking changes or migrations; rollback caveat is that reverting past this commit reintroduces #1059's conflict error.

## Open questions
- Should `checkconfig` surface differing `prow_ignored` values as a warning rather than silently keeping the first, for teams that want drift detection?
