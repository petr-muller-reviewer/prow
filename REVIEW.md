---
pr: kubernetes-sigs/prow#1112
title: "chore(deps): bump github.com/GoogleCloudPlatform/testgrid from 0.0.178 to 0.0.179"
head_sha: b12a5cf71b543fb4072463b0c48becaa17f330df
base: main
reviewed_at: 2026-12-05T17:57:11Z
verdict: approve
---

# Review

## Verdict
Approve. Dep-only bump of a direct dependency to a 16-day-old tagged release with no advisories and no behavior change we exercise.

This PR raises `github.com/GoogleCloudPlatform/testgrid` from v0.0.178 to v0.0.179 in `go.mod`/`go.sum` only. The release is a real tag published 2026-11-19 (~16 days old), OSV reports no advisories at either version, and `govulncheck` shows no new testgrid-reachable vulns (the only module-level finding, `GO-2023-1901` in `tektoncd/pipeline`, is pre-existing and identical at base and head). The one library-level behavior change in the release is a ~1GiB config size cap in `testgrid/config`, which sits orders of magnitude above any Spyglass testgrid config we load, so it does not affect us.

## What this PR does
- Bumps `github.com/GoogleCloudPlatform/testgrid` `v0.0.178` → `v0.0.179` (direct dep, `go.mod` only).
- Updates the two `go.sum` hashes; no other modules are touched.
- Pulls in upstream changes: gsutil→gcloud storage migration in cluster scripts, a Bazel coalesce_test fix, and a config size limit (~1GiB) in `testgrid/config`.
- No project source, config, or test changes.

## Findings

### [nit] 1GiB config cap is inert for us, but relevant packages changed
- where: `pkg/spyglass/testgrid.go:100`
- concern: We call `tgconf.Unmarshal(r)` to load the TestGrid config; the new release makes `Unmarshal` reject input over `MaxConfigSize` (1<<30 bytes) with `ConfigTooLargeError`. Our config is far below that, so this is not a practical behavior change — noting it only so it is on record as the one library change we touch.
- excerpt: |
    c, err := tgconf.Unmarshal(r)
    if err != nil {
        return err
    }
    tg.setConfig(c)

## Checked
- Classification: dep-only (`git diff --stat` = `go.mod`, `go.sum` only).
- Freshness: v0.0.179 tag time 2026-11-19T03:28:25Z from proxy.golang.org Origin (`refs/tags/v0.0.179`, real tag, not a pseudo-version); ~16 days old.
- OSV: no advisories for the module at v0.0.178 or v0.0.179.
- govulncheck `-scan module` at base (716a0c39) and head: both report only `GO-2023-1901` (`github.com/tektoncd/pipeline`), unrelated to testgrid and unchanged by this bump.
- Upstream compare v0.0.178...v0.0.179: `metadata`, `util/gcs`, and `pb/config` packages are unchanged; changes are cluster scripts, `config/{config,cache}.go`, and tests.
- Usage: direct dep; ~18 files / ~12 packages import it (metadata, util/gcs, config, pb/config). `go mod why` chain: `pkg/spyglass → testgrid/config`.
- Build: `go build ./pkg/spyglass/... ./pkg/crier/reporters/gcs/...` compiles clean.

## Open questions

## Dependency followups

No followup opportunities identified.

- Examined: `github.com/GoogleCloudPlatform/testgrid` v0.0.178 → v0.0.179 (the only version change in the PR; no transitive bumps).
- Reason: the release's substantive changes are a ~1GiB config-size cap in `config/{config,cache}.go` (applied transparently inside `Unmarshal`, which we call once at `pkg/spyglass/testgrid.go:100`), a gsutil→gcloud storage migration in upstream cluster scripts, and a Bazel test fix. No API we use (`tgconf.Unmarshal`, `tgconfpb.Configuration`, `metadata.Finished`) is deprecated or superseded, and the new `MaxConfigSize`/`ConfigTooLargeError` provide no concrete simplification for our call site.
