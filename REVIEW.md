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

## Followups

_Recorded by `/review:followup` on 2026-12-07, after PR #1117 merged as `b3f1f71`._

### 1. tech-debt: Preserve `prow_ignored` in the `.prow/` directory merge — Mode: deliver
- where: `pkg/config/inrepoconfig.go:205-212`
- necessity: should
- why: Same class of bug #1059/#1117 fixed for job configs, but the in-repo `.prow/` merge builds a fresh `ProwYAML` copying only Presets/Presubmits/Postsubmits, so `ProwIgnored` is dropped (even single-file) while the `.prow.yaml` path preserves it.

```text
In kubernetes-sigs/prow, following the merge of PR #1117 ("config: allow job configs with differing prow_ignored values", merge commit b3f1f71) into main, fix the in-repo `.prow/` directory merge so it preserves `prow_ignored`.

Context: `ReadProwYAML` in `pkg/config/inrepoconfig.go` has two paths. The single-file `.prow.yaml` path unmarshals directly into `prowYAML` and keeps `ProwIgnored`, but the `.prow/` directory path uses `mergeProwYAML` (lines ~205-212), which builds `c := &ProwYAML{}` and copies only `Presets`, `Presubmits`, and `Postsubmits`, so `ProwIgnored` from every file is discarded — even when there is a single file.

Task: Change `mergeProwYAML` (or the surrounding walk) so the merged `ProwYAML` keeps a `ProwIgnored` value, using the same precedence PR #1117 established for `mergeJobConfigs`: keep the first non-nil value (`a` wins over `b`). Document the rule in a comment. Add tests in `pkg/config/inrepoconfig_test.go` covering: a `.prow/` directory with one file carrying `prow_ignored`; multiple files where only one carries it; and multiple files with differing values (assert the first in walk order wins). Reuse/extend the existing `TestDefaultProwYAMLGetterV2` table or add a focused `ReadProwYAML` test.

Acceptance criteria: `.prow/` directory configs preserve `prow_ignored` identically to `.prow.yaml`; new tests fail before the change and pass after; `go test ./pkg/config/ -count=1` and `go vet ./pkg/config/` pass.

Scope guard: Do not change Prow's treatment of `prow_ignored` content (it stays opaque/unconsumed). Do not alter the single-file `.prow.yaml` behavior except if needed for consistency. No unrelated refactors or formatting churn.
```

### 2. docs: Document the first-wins precedence where it is discoverable — Mode: deliver
- where: `pkg/config/config.go:141-143`, `pkg/config/config.go:2078-2081`
- necessity: should
- why: Two converging `should-fix` findings that merged unaddressed; precedence lives only in an unexported helper and the helper comment does not name `a`.

```text
In kubernetes-sigs/prow, following the merge of PR #1117 (merge commit b3f1f71) into main, document the `prow_ignored` merge precedence where it is discoverable.

Context: `mergeJobConfigs` in `pkg/config/config.go` keeps the first non-nil `ProwIgnored` value (argument `a`), which yields main-Prow-config-over-job-configs precedence and earlier-file-over-later-file order. The exported `JobConfig.ProwIgnored` doc (config.go:141-143) only explains unknown-field validation, and the helper comment (config.go:2078-2081) says "the first value is kept" without naming `a`.

Task: Update the `JobConfig.ProwIgnored` field comment to state that when configs are merged the first non-nil value wins (main Prow config beats job configs). Reword the `mergeJobConfigs` comment to say explicitly that `a`'s value is kept and why (per-file generator metadata; Prow does not interpret the field, so only one needs to survive). Keep comments concise and in the existing style.

Acceptance criteria: both comments state the precedence and name `a`; no code behavior changes; `gofmt -l pkg/config/config.go` clean; `go build ./pkg/config/` passes.

Scope guard: Comments only. Do not restructure the function or alter tests.
```

### 3. tests: Differing-values coverage with the `fileFirst` variant — Mode: probe
- where: `pkg/config/config_test.go:3930`, `pkg/config/config_test.go:3995-3999`
- necessity: could
- why: The `nit` finding from this review, merged unaddressed; differing values are only exercised directory-first, not file-first.

```text
In kubernetes-sigs/prow, following the merge of PR #1117 (merge commit b3f1f71) into main, run a throwaway probe over the new `prow_ignored` merge semantics to hunt for ordering/nil bugs.

Context: `mergeJobConfigs` in `pkg/config/config.go` now keeps `a.ProwIgnored` unless nil, else `b.ProwIgnored`. `mergeJobConfig` passes the main config as `a`; `jobConfigReader.readFile` passes the accumulated config as `a`. Existing tests cover directory-first differing values and a three-file job-config case, but not the `fileFirst` variant with differing values.

Task: Write uncommitted tests (in `pkg/config/`) that exercise: differing values with the `fileFirst` variant of `TestReadJobConfigsFileAndDirectory`; `a` nil / `b` set; both nil; equal values; differing values in both argument orders (through `ReadJobConfigs`/`Load` if the helper is unexported); and main-config-over-job-config precedence. Run them and triage each failure: real implementation bug vs. wrong expectation.

Acceptance criteria: every listed behaviour exercised; each failure classified with evidence. If a real bug is found, apply the minimal fix. If none, leave no files changed.

Scope guard: Delete all probe tests before finishing — the deliverable is any bug fix, never the tests. Do not fix test-only problems, style, or unrelated code. Report any failing case so the maintainer can decide whether to keep it as a regression test.
```

### 4. tooling: Warn on differing `prow_ignored` in `checkconfig` — Mode: deliver
- where: `pkg/config/config.go` merge path, surfaced by `cmd/checkconfig`
- necessity: could
- why: The open question from this review; #1117 removes the hard error, so a `Warning` keeps drift visible without blocking loads.

```text
In kubernetes-sigs/prow, following the merge of PR #1117 (merge commit b3f1f71) into main, make differing `prow_ignored` values visible as a warning through `checkconfig`.

Context: #1117 removed the hard "conflicting prow_ignored values" error; `mergeJobConfigs` in `pkg/config/config.go` now silently keeps the first non-nil value. `cmd/checkconfig` loads configs via `Load`/`LoadStrict`; it has no dedicated warning collection, but warnings are emitted with `logrus.Warning` (see the deprecation warnings in `pkg/config/config.go`).

Task: Emit a `logrus.Warning` when the main Prow config and/or two job config files define differing `prow_ignored` values, including enough context to locate the configs (path where available). Ensure the warning never fails config loading and does not change the first-wins result.

Acceptance criteria: loading configs with differing `prow_ignored` logs the warning(s) and succeeds; identical values or a single value produce no warning; existing tests pass; add a test that asserts the load succeeds and the first value is kept (assert a log line only if the repo already has a pattern for it).

Scope guard: Warning only — do not reintroduce an error or change merge precedence. Do not add a new warning framework.
```
