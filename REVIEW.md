---
pr: kubernetes-sigs/prow#1084
title: "checkconfig: include supplemental config in strict reload"
head_sha: 343c8ae3c1212556bba3ddefe0ad2fbf5b892e2d
base: main
reviewed_at: 2026-11-20T12:59:26Z
verdict: approve
gate:
  decision: merge
  gated_at: 2026-11-20T12:59:58Z
  gated_head_sha: 343c8ae3c1212556bba3ddefe0ad2fbf5b892e2d
  reviewed_head_sha: 343c8ae3c1212556bba3ddefe0ad2fbf5b892e2d
refresh_log:
  - at: 2026-11-20T12:59:26Z
    old_sha: 37837cf2444c7549ab58b9cf9a4bedcf0785beb2
    new_sha: 343c8ae3c1212556bba3ddefe0ad2fbf5b892e2d
    summary: "Amended commit (force-push, same message subject): dropped the dead `strict: true` from the new test and the unsupported 'Tide preset' claim from the commit body. No other code change."
---

# Review

## Gate

**merge** — prior findings are resolved or explicitly deferred to focused follow-ups, nothing changed since the review, and the change can only turn previous false rejections of `checkconfig --warnings=unknown-fields-all` into passes.

Rationale: the reviewed head `343c8ae` is the current PR head, with no commits, reviews, or comments since the review, and the only local findings were two nits (fixed in the amend) plus three explicitly deferred follow-ups. The diff touches one line in `checkconfig` plus a regression test, and `config.LoadStrict` has no other production caller. Because the strict re-load now uses exactly the same inputs as the initial `ConfigAgent()` load, any semantic error the strict pass could raise would already have failed the initial load earlier in `validate()` — so no config that previously passed can start failing.

Gating list:
- None. The deferred items (shard-internal unknown fields, plugin config shards, strict-load helper) are pre-existing gaps, not regressions, and do not affect this PR's correctness.

Merge risk (Area 2):
- No API changes: no exported surface touched; `config.LoadStrict` already accepted both supplemental parameters, they were just passed empty.
- No configuration or flag changes: no new/removed/renamed flags, no default changes, no schema change.
- Behavioral change is one-directional: stricter check now validates the same merged config as the initial load, eliminating false `invalid job queue name` rejections. Blast radius is limited to CI/dev usage of `checkconfig --warnings=unknown-fields-all`; no Prow runtime component behavior changes.
- Worth a release note only if the project tracks checkconfig warning fixes; no migration needed.

## Verdict

Approve. The one-line fix restores parity between the initial load and the `unknown-fields-all` strict re-validation, and the new test is a real regression test. The two nits from the previous review were addressed in the amended commit; the adjacent gaps are explicitly deferred to targeted follow-ups.

## What this PR does

- `validate()`'s `unknown-fields-all` branch called `config.LoadStrict` with `nil` supplemental dirs and an empty suffix, while the initial `o.config.ConfigAgent()` load passed `SupplementalProwConfigDirs` and `SupplementalProwConfigsFileNameSuffix`.
- That made the strict re-load validate a *different* (smaller) merged config, so a job in the main config referencing `plank.job_queue_capacities` defined in a shard failed with `invalid job queue name`.
- The fix forwards the same two supplemental inputs, making the strict check operate on the same merged view as the initial load.
- Adds `TestValidateUnknownFieldsAllSupplementalConfig`, parameterized over the default (`_prowconfig.yaml`) and a custom shard suffix.
- No schema, docs, or behavior changes outside `checkconfig --warnings=unknown-fields-all`.

Since previous review:
- Force-pushed amend `37837cf` → `343c8ae`: removed the no-op `strict: true` from the new test and dropped the unsupported "cross-file Tide preset references" clause from the commit message.
- No other code changes; the regression test still passes at the new head.

## Findings

None. All previous findings are either resolved by the amended commit or explicitly deferred to follow-ups (see Resolved).

## Resolved

### [nit] Commit message claimed cross-file "Tide preset references"
- where: commit message of `37837cf`
- resolution: The amended commit `343c8ae` removes that clause; the body now states only the queue-reference motivation, which matches the code.

### [nit] `strict: true` in the new test was a no-op
- where: `cmd/checkconfig/main_test.go:793-800`
- resolution: Removed in `343c8ae`. The test still exercises `LoadStrict` via `warnings: unknownFieldsAllWarning`, and passes.

### [question] Unknown fields inside shards are still not detected by `unknown-fields-all`
- where: `pkg/config/config.go:1888`
- resolution: Deferred. Not a regression and out of scope for this PR; author will fix it in a targeted follow-up (forward `yamlOpts` to shard files in `loadConfig`). Existing behavior verified: `tide.bogus_knob` in a shard yields `nil` from both `Load` and `LoadStrict`.

### [question] Same gap for supplemental plugin config shards
- where: `cmd/checkconfig/main.go:381-384`
- resolution: Deferred. Author will address in a targeted follow-up (unknown-field check currently reads only `o.pluginsConfig.PluginConfigPath`; `pkg/plugins` has no strict loader).

### [nit] Optional: keep the two load-input lists from drifting again
- where: `cmd/checkconfig/main.go:373`
- resolution: Deferred. Author will add a strict-load helper on `configflagutil.ConfigOptions` in a targeted follow-up, so the initial load and the strict re-load cannot diverge again.

## Checked

- Fix mirrors the initial load exactly: `configflagutil.ConfigOptions.ConfigAgent()` calls `ca.Start(ConfigPath, JobConfigPaths.Strings(), SupplementalProwConfigDirs.Strings(), SupplementalProwConfigsFileNameSuffix)`, so the strict re-validation now sees the same merged config.
- Regression test genuinely fails on the parent commit (`invalid periodic job supplemental-queue: invalid job queue name supplemental`) for both suffixes, and passes at the reviewed head.
- `go test ./cmd/checkconfig/...`, `go vet ./cmd/checkconfig/`, and `gofmt -l cmd/checkconfig/` are all clean at the reviewed head.
- No new failure modes from passing shard dirs: missing dirs or malformed shards already fail the initial `ConfigAgent()` load before the strict branch runs, and `loadConfig` still parses shard contents non-strictly, so this cannot newly reject a config over shard content.
- `config.LoadStrict` has no production callers other than this one, so the change is confined to `checkconfig --warnings=unknown-fields-all`.
- Default and custom suffix subtests are meaningful (both flags bind to the same `ConfigOptions` field, so there is no separate flag path to cover).

## Open questions

- None blocking. The three deferred items above are tracked to be fixed in targeted follow-ups.
