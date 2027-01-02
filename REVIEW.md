---
pr: kubernetes-sigs/prow#1159
title: "chore(deps): bump github.com/go-git/go-git/v5 from 5.19.3 to 5.19.5"
head_sha: 08eda63d91f3ec13902236a88759c1ee6182fe34
base: main
reviewed_at: 2027-01-02T02:18:21Z
verdict: approve
---

# Review

## Verdict

Approve — safe maintenance bump with no security urgency and no reachable behavior change for prow.

Dep-only PR (go.mod + go.sum). go-git v5.19.5 has been out 17 days, just past the two-week caution window. OSV is clean at both 5.19.3 and 5.19.5, so the bump fixes no known advisory (the 2026 go-git advisory wave was fully fixed by 5.19.2, already in the base). Full symbol-level govulncheck scans at base and head are identical, and `go build` of the affected packages passes at head. Prow's only production use of go-git is an unauthenticated `Remote.List` ref listing in the testfreeze plugin; the packfile fixes that make up this release don't land in any code path prow exercises.

## What this PR does

- Bumps `github.com/go-git/go-git/v5` v5.19.3 → v5.19.5 (direct dependency).
- Bumps `github.com/pjbgf/sha1cd` v0.7.0 → v0.8.0 (indirect, via go-git's `plumbing/hash`).
- Drops `github.com/elazarl/goproxy` v1.7.2 from go.sum — a go-git test-only dependency removed upstream in this range.
- Changes no project source, config, or tests; go.mod/go.sum only (+6/−8).

## Findings

No code findings — dep-only PR, no project code changed.

## Checked

- Freshness: go-git v5.19.5 released 2026-12-16 (17 days old, tagged release, clean proxy provenance); v5.19.4 (2026-12-02) is in range; sha1cd v0.8.0 released 2026-11-30 (33 days). No pseudo-versions.
- OSV: no advisories for go-git at 5.19.3, 5.19.4, or 5.19.5 (query validated against 5.19.0, which returns 10). Notable fixes already in the base: GO-2026-5105 credential leak via cross-host redirect (fixed 5.18.0), GO-2026-5336/5496/5693 (fixed 5.19.1), GO-2026-6213/6214 worktree symlink and ref path traversal (fixed 5.19.2).
- govulncheck: `-scan module` mode is broken in this environment (govulncheck v1.11.0 + go1.26 toolchain errors "no Go files"), so full symbol-level scans were run at base and head. Findings identical on both sides: only GO-2023-1901 (CVE-2023-37264, tektoncd/pipeline child UID validation), pre-existing and unrelated. No go-git, go-billy, or sha1cd findings at either revision.
- Build: `go build ./pkg/plugins/testfreeze/... ./test/integration/internal/fakegitserver/...` passes at head.
- Usage/exposure: direct dep, `go mod why` resolves via `pkg/plugins/testfreeze/checker`. Production surface is one package (`checker.go:30-33,146,298` — `git.NewRemote` + `Remote.List` against `https://github.com/kubernetes/kubernetes`, unauthenticated, no packfile parsing, no SSH/credentials); test-only surface is `test/integration/internal/fakegitserver/fakegitserver.go:34-35`. sha1cd has no direct imports.
- Changelog: v5.19.4/v5.19.5 substantive changes are packfile fixes (ReaderFromDelta rewind base-position reset #2703; REF-delta-before-base resolution #2719), sha1cd 0.8.0 (step-58 collision-detection fix, 40–63% faster collision-detecting SHA-1), and go-git's own x/net v0.64.0 / x/crypto v0.60.0 security bumps — no effect on prow, which pins newer x/net v0.65.0 / x/crypto v0.61.0 via MVS.

## Open questions

None.

## Dependency followups

No opportunities identified. Modules and version ranges examined:

- `github.com/go-git/go-git/v5` v5.19.3 → v5.19.5 — exported API is byte-identical between versions for every package prow imports (root, `config`, `plumbing`, `storage/memory`, `plumbing/object`) and for the changed `plumbing/format/packfile` and `plumbing/transport/http` packages. The changelog is internal packfile bug fixes, a test-only proxy rewrite, and go.mod/CI churn: no deprecations, no new APIs, no changed defaults. The only `Deprecated:` markers in the tree (`plumbing/format/commitgraph`) pre-date this bump and prow does not import that package.
- `github.com/pjbgf/sha1cd` v0.7.0 → v0.8.0 — exported API identical; prow has no direct imports, so the collision-detection fix and SIMD speedups are invisible to our code.
- Transitive `golang.org/x/net` v0.64.0 / `golang.org/x/crypto` v0.60.0 (go-git's own go.mod) — no version change in prow's build; prow already pins newer versions.
- `github.com/elazarl/goproxy` removal — go-git test-only dependency; prow never used it.

No handoff prompts emitted. This section was recorded at save time (REVIEW.md did not exist when the followup analysis ran).
