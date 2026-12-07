---
pr: kubernetes-sigs/prow#1059
title: "config: preserve single-file job configuration settings"
head_sha: 9630c8eb126bd1b49bca0bf0380d88e2356a626e
base: main
reviewed_at: 2026-12-04T13:57:47Z
verdict: approve
refresh_log:
  - at: 2026-12-04T13:57:47Z
    old_sha: 6052db28fe8167c7617ba2c82a4defa18bb948e3
    new_sha: 9630c8eb126bd1b49bca0bf0380d88e2356a626e
    note: "Reviewed the force-pushed replacement commit; both prior findings resolved; no activity after the re-review."
---

# Review

## Verdict

Approve. The reworked patch fixes both prior findings and is covered by full-load tests; the remaining points are a backward-compatibility question about the new `prow_ignored` conflict error and a stale PR description.

`readFile` now merges every file, so `decorate_all_jobs`/`prow_ignored` survive multi-file loads and duplicate presets are validated again. `mergeJobConfigs` makes the merge rule explicit: decoration is enabled if any input enables it, identical `prow_ignored` values are accepted, and disagreement fails the load. That last rule is the only change that can make a previously-loading config fail, so it should be confirmed and release-noted.

## What this PR does

- Makes `jobConfigReader.readFile` always merge each parsed file into the accumulated `JobConfig` instead of assigning the first file directly.
- Teaches `mergeJobConfigs` to OR `DecorateAllJobs` and to carry `ProwIgnored` when one side is unset or both are byte-identical, returning an error when they differ.
- Extends `mergeJobConfig` so both fields reach the final `Config` after the prow-config/job-config merge.
- Adds `TestLoadJobConfigSettings`, which drives `Load`/`LoadStrict` end to end and asserts actual `Decorate`/`DecorationConfig` results, plus `ReadJobConfigs` ordering and conflict cases.

Since previous review:

- The PR was force-pushed from `6052db2` to `9630c8e`, replacing the conditional merge with a rule that always merges and combines the two global fields.
- Both prior findings are resolved; see `Resolved`.
- No commits, comments, or reviews were added after the re-review at `9630c8e`.

## Findings

### [question] Conflicting `prow_ignored` values now fail the whole load
- where: `pkg/config/config.go:2116-2126`
- concern: Before this change a job config's `prow_ignored` was dropped, so a deployment with one value in the main Prow config and a different one in a job config file (or different values across job config paths) loaded fine. It will now fail every reload. The behavior is deliberate and tested, and erroring is safer than silently picking one, but it is a new hard failure at an extension point meant for downstream tooling; please confirm it and include it in the release note. If per-source metadata is a real pattern, consider whether the conflict should be limited to values actually consumed, or surfaced as a warning.
- excerpt: |
    switch {
    case a.ProwIgnored == nil:
        c.ProwIgnored = b.ProwIgnored
    case b.ProwIgnored == nil:
        c.ProwIgnored = a.ProwIgnored
    case bytes.Equal(*a.ProwIgnored, *b.ProwIgnored):
        c.ProwIgnored = a.ProwIgnored
    default:
        return JobConfig{}, errors.New("conflicting prow_ignored values in job configs")
    }

### [nit] Conflict error says "job configs" when the main config can be one side
- where: `pkg/config/config.go:2125`
- concern: `mergeJobConfig` passes the main Prow config as one input, so "conflicting prow_ignored values in job configs" is misleading when the conflict is between the main config and a job config file. Naming the two sources would make the failure easier to act on.
- excerpt: |
    return JobConfig{}, errors.New("conflicting prow_ignored values in job configs")

## Resolved

- [should-fix] Duplicate-preset validation skipped for single-file configs — resolved by always calling `mergeJobConfigs` from `readFile` (`pkg/config/config.go:1841`). Tests cover duplicates within one file and across files.
- [question] Multi-file configs silently dropped `decorate_all_jobs`/`prow_ignored` — resolved by the OR/byte-equal merge in `mergeJobConfigs` (`pkg/config/config.go:2116-2126`) and propagation in `mergeJobConfig` (`pkg/config/config.go:2057-2075`). Tests cover first/later file and directory ordering.

## Checked

- `mergeJobConfigs` has only two callers (`readFile`, `mergeJobConfig`); in-repo `ProwYAML` handling is separate and unaffected.
- `ProwIgnored` values parsed from YAML are canonicalized, so byte comparison tolerates key reordering and numeric formatting. Probes confirmed nested key reordering and `1` vs `1.0` do not conflict, while `1` vs `"1"` does.
- Duplicate-preset detection works again for a bare file and for a directory containing one file.
- `TestLoadJobConfigSettings` asserts real decoration outcomes (`Decorate`, `DecorationConfig`) for every periodic, including an opted-out job, and runs in strict mode too.
- `mergeJobConfig` leaves the runtime-only fields (`AllRepos`, `ProwYAMLGetter`, `ProwYAMLGetterWithDefaults`) intact; the new test asserts this.
- `go test ./pkg/config -count=1` passes; `gofmt` and `git diff --check` are clean; no exported API, flag, or config-schema changes.

## Open questions

- The PR body still says "Preserve the first parsed config and merge only subsequent files", which describes the previous revision. Please update it to the new rule (decoration ORs across inputs; `prow_ignored` must agree) and mention the new conflict error.
- `decorate_all_jobs` is OR-merged, so one `true` anywhere enables decoration for all jobs and `false` cannot override it. That is documented in the function comment; worth stating in the PR body now that it applies across multiple job config paths.

## Followups

### tech-debt: Remove the hand-copied `JobConfig` field list and guard future drops
- Mode: deliver
- Necessity: should
- Where: `pkg/config/config.go:2058-2075`, `pkg/config/config.go:2083-2131`, `pkg/config/config_test.go`
- Why: The dropped-settings bug fixed by #1059 came from `mergeJobConfig` rebuilding a `JobConfig` from a hand-picked field list. The fix added two fields by hand in two places; a future JSON-visible field would be dropped the same way.
- Context: PR #1117 (`b3f1f71ed`, merged after #1059) changed differing `prow_ignored` values from an error to first-wins; keep that policy.

```text
In kubernetes-sigs/prow, following PR #1059 ("config: preserve single-file job configuration settings", merged as c761606b485c87f80bfe96823e4231223e616f57), harden the job config merge so a future JobConfig field cannot be silently dropped.

Background: `(*Config).mergeJobConfig` in `pkg/config/config.go` currently builds a `JobConfig` literal containing only Presets, PresubmitsStatic, PostsubmitsStatic, Periodics, DecorateAllJobs, and ProwIgnored before calling `mergeJobConfigs`. That hand-copied list is the root cause of #1059 (file-level settings were lost), and it will drop any field added later. Note that PR #1117 (merged as b3f1f71ed) later changed `mergeJobConfigs` to keep the first non-nil `ProwIgnored` instead of erroring; preserve that behavior.

Do this:

1. In `mergeJobConfig`, replace the hand-built `JobConfig{...}` literal with `c.JobConfig` so the call is `m, err := mergeJobConfigs(c.JobConfig, jc)`. Keep assigning the merged fields back onto `c`, and keep leaving the runtime-only fields (`AllRepos`, `ProwYAMLGetter`, `ProwYAMLGetterWithDefaults`) untouched — they are initialized separately during load.
2. Add a regression guard test in `pkg/config/config_test.go` that enumerates `JobConfig`'s fields with `reflect` and fails when an exported, JSON-backed field (JSON tag not `-`) is not in an explicit handled set. The handled set should be the fields `mergeJobConfigs` deliberately merges (Presets, PresubmitsStatic, PostsubmitsStatic, Periodics, DecorateAllJobs, ProwIgnored); runtime-only fields are skipped via `json:"-"`. The failure message should tell the next author to add a merge rule and update the guard.

Acceptance criteria:

- `go test ./pkg/config -count=1` passes, including TestReadJobConfigsFileAndDirectory, TestReadJobConfigsMultiplePaths, and TestLoadJobConfigSettings.
- Behavior is unchanged: duplicate presets are rejected, DecorateAllJobs is OR-merged, the first non-nil ProwIgnored wins, and Load/LoadStrict still initialize AllRepos and the ProwYAML getters.
- The guard test fails if a new JSON-backed field is added to JobConfig without updating the handled set (verify with a temporary local edit, then revert it and leave the suite green).
- `gofmt` is clean; no changes outside `pkg/config`.

Scope guard:

- Do not change the merge policy or add configuration fields.
- Do not touch in-repo ProwYAML handling, site docs, or unrelated tests.
- Do not reorder or rename JobConfig fields.
```
