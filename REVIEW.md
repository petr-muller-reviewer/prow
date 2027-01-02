---
pr: kubernetes-sigs/prow#1127
title: "chore(deps): bump k8s.io/code-generator from 0.37.2 to 0.38.0 in /hack/tools in the kubernetes group across 1 directory"
head_sha: 916aa5238b9a98e8908e0186483d5f66f959f2a1
base: main
reviewed_at: 2027-01-02T02:15:23Z
verdict: request-changes
refresh_log:
  - at: 2027-01-02T02:15:23Z
    old_sha: edf5b8e30c050df24c0b3540ae9049c99f8e5110
    new_sha: 916aa5238b9a98e8908e0186483d5f66f959f2a1
    summary: "Dependabot rebased onto newer main (picks up #1140, #1146, #1132, #801); PR diff still dep-only. verify-lint now fails at codegen with the forced-GOTOOLCHAIN error from the blocking finding; integration failure is an unrelated ImagePullBackOff flake."
---

# Review

## Verdict

Request changes: the bump itself is fine, but as-is it breaks `make update-codegen` (and `make verify`) because `hack/tools` now requires Go 1.27.0 while `codegen.sh` force-builds deepcopy-gen with the root module's Go 1.26.9 toolchain.

Dependency analysis (freshness, OSV, govulncheck, changelog) is clean: code-generator v0.38.0 is an 11-day-old tagged release with no advisories, the module is build-time-only tooling with no sensitive-path exposure, and no advisory is introduced by the bump. The blocker is purely the toolchain interaction: `hack/tools/go.mod` moves `go 1.26.3` → `go 1.27.0` (forced by code-generator v0.38.0's own go.mod), but root `go.mod` is still `go 1.26.9` and `hack/make-rules/update/codegen.sh:44-45` builds deepcopy-gen with `GOTOOLCHAIN=go1.26.9`. Verified locally: the build fails with `go: go.mod requires go >= 1.27.0 (running go 1.26.9; GOTOOLCHAIN=go1.26.9)`. Fix by bumping the root `go` directive to 1.27.0+ (Go 1.27 migration) or by building deepcopy-gen with a toolchain that satisfies `hack/tools` while keeping the forced minimum version only for the generation step at line 101. As of 2027-01-02 this is CI-confirmed: `pull-prow-verify-lint` fails at codegen with exactly this error.

## What this PR does

- Bumps `k8s.io/code-generator v0.37.2 → v0.38.0` in the isolated `hack/tools` module (client-gen, deepcopy-gen, informer-gen, lister-gen).
- Pulls the k8s 0.38.0 transitive set: `k8s.io/apimachinery v0.37.2 → v0.38.0`, `k8s.io/kube-openapi` to a newer pseudo-version, and `sigs.k8s.io/structured-merge-diff/v6 v6.4.2 → sigs.k8s.io/structured-merge-diff/v7 v7.0.1` (major module-path bump).
- Raises the `hack/tools` `go` directive `1.26.3 → 1.27.0`, and churns indirect deps (x/crypto, x/net, x/mod, x/sys, x/term, x/tools, go-openapi, cbor, yaml); drops `json-iterator/go` and `modern-go/*`.
- Touches only `hack/tools/go.mod` and `hack/tools/go.sum`; no project code and no regenerated output.

Since previous review:

- Dependabot force-pushed a rebase onto main `39da4b279` (now includes #1140 golang-x, #1146 klauspost, #1132 aws, #801); the PR's own diff against the current base is still only `hack/tools/go.mod` + `hack/tools/go.sum` (47 insertions, 49 deletions).
- The toolchain mismatch is unchanged: root `go.mod` still `go 1.26.9`, `hack/tools/go.mod` still `go 1.27.0`.
- CI confirms the blocker: `pull-prow-verify-lint` fails with `go: go.mod requires go >= 1.27.0 (running go 1.26.9; GOTOOLCHAIN=go1.26.9)` then `ERROR: codegen generation failed` then `FAILED: codegen` (job 2139029209777967104). `pull-prow-integration` failed separately on a Tekton webhook `ImagePullBackOff` — unrelated infra flake.

## Findings

### [blocking] deepcopy-gen build fails: hack/tools needs Go 1.27.0, codegen.sh forces Go 1.26.9
- where: `hack/make-rules/update/codegen.sh:44-45`
- excerpt: |
    deepcopy_go_version="$(awk '$1 == "go" { print "go" $2; exit }' "${REPO_ROOT}/go.mod")"
    GOTOOLCHAIN="${deepcopy_go_version}" go build -o "${deepcopygen}" k8s.io/code-generator/cmd/deepcopy-gen
- concern: Root `go.mod` is `go 1.26.9`, so line 44 sets `deepcopy_go_version=go1.26.9`, but this PR makes `hack/tools/go.mod` require `go 1.27.0`. Line 45 runs in `hack/tools` and fails: `go: go.mod requires go >= 1.27.0 (running go 1.26.9; GOTOOLCHAIN=go1.26.9)` (reproduced in this worktree). This breaks `make update-codegen` and `make verify` (`hack/make-rules/verify/all.sh` runs `verify/codegen.sh`, which runs `update/codegen.sh`). Either bump the root `go` directive to 1.27.0+ or drop the forced GOTOOLCHAIN on the build step (the run step at line 101 is what controls generated-output semantics and can keep it). Confirmed in CI: `pull-prow-verify-lint` job 2139029209777967104 fails with exactly this error (`FAILED: codegen`).

## Checked

- Freshness: v0.38.0 published 2026-12-16 (11 days old), real tag `refs/tags/v0.38.0` at `1f2fa72f`, not a pseudo-version.
- OSV across every changed module, old and new: no advisories for `k8s.io/code-generator`; nothing introduced. `golang.org/x/crypto v0.58.0` had GO-2026-5932 (openpgp) and v0.59.0 is clean, but the new `golang.org/x/crypto/openpgp v0.1.0-deprecated` module is permanently affected (no fixed version). Not a regression — the same package shipped inside x/crypto ≤0.58.0 at base — and it is absent from the tool binaries' package graph (`go list -deps`), so nothing built here reaches it.
- `golang.org/x/net v0.62.0` and `v0.63.0` both carry GO-2026-7051 (IDNA CPU DoS) and GO-2026-7052 (ReverseProxy trailer DoS), fixed only in v0.64.0. Open at head but not introduced: root `go.mod` is already on x/net v0.63.0. The tools are local codegen binaries that never process untrusted network input.
- `govulncheck -scan module`: base clean; head reports only stdlib advisories for the auto-selected go1.27.0 toolchain (fixed in 1.27.2–1.27.5). Artifact of this sandbox's go1.26.12 local toolchain — the repo pins `1.27.5` in `.go-version`, so real builds use a patched stdlib. The real `hack/tools` package cannot be loaded by govulncheck because `tools.go` imports `package main` packages (pre-existing on both sides), so the module delta was verified via the full OSV sweep instead; symbol-level scan is not feasible for this module.
- `go mod tidy -diff` in `hack/tools` at head: no changes — the new go.mod/go.sum are tidy.
- Changelog v0.37.2→v0.38.0 (168 commits in the staging mirror): relevant items are client-gen "don't overwrite NegotiatedSerializer" and "Add DeleteWithResult", informer-gen GVR pluralization/godoc fixes, and `wait.PollImmediateUntil` replacement in generated code. prow does not build validation-gen. No sensitive-path changes; the next codegen run will produce diffs in `pkg/client/**` and `pkg/pipeline/**` to commit.
- Usage: direct only in `hack/tools/tools.go:28-31` and `hack/make-rules/update/codegen.sh:40-49`; prow's main module does not import code-generator. The other three generator builds succeed with the setup-go 1.27.5 toolchain — only the forced-1.26.9 deepcopy-gen build breaks.

## Open questions

- Is the Go 1.27 migration (root `go.mod` `go 1.26.9` → `1.27.x`) planned? This PR cannot build codegen until the root directive moves, or until `codegen.sh:45` stops forcing `GOTOOLCHAIN=go1.26.9` for the build step. Happy to open the companion change if useful.
- After unblocking, expect regenerated diffs in `pkg/client/**` and `pkg/pipeline/**` from the client-gen/informer-gen fixes — should those be committed as part of this bump or as a separate regeneration PR?
