---
pr: kubernetes-sigs/prow#1119
title: "fakegitserver: create repositories with a chosen object format"
head_sha: 55f6ad5dd9d4be5b35f31d8b055623b4f202eb9c
base: main
reviewed_at: 2026-12-07T15:44:15Z
verdict: approve
gate:
  decision: merge
  gated_at: 2026-12-14T18:46:07Z
  gated_head_sha: 55f6ad5dd9d4be5b35f31d8b055623b4f202eb9c
  reviewed_head_sha: 55f6ad5dd9d4be5b35f31d8b055623b4f202eb9c
---

# Review

## Gate

**Decision: merge** - no gating findings and no backward-incompatibility risk; the diff is confined to the integration-test harness.

The PR head is unchanged from the reviewed head (`55f6ad5`), and there are no reviews, inline comments, or non-bot issue comments to cross-reference. The local review's five `nit` findings and one `question` remain open because the head has not moved, but none of them touch correctness, deployment, or a public contract: they concern test assertion strength, a stale comment, a hardcoded git binary, an untested (but verified) empty-repo path, and whether to validate `object_format`. No reviewer has requested changes.

**Gating items:** none.

**Merge risk:** none notable. `RepoSetup` and every changed function live in `test/integration/internal/fakegitserver`, importable only under `test/integration/...`; the new `json:"object_format,omitempty"` field is additive and optional, defaulting to `sha1` on `master`. The behavioral changes (empty-repo 200, `git log --all` ordering, host-config isolation) affect only the fake server used by integration tests; the sole response-body consumer, `Client.SetupRepo`, checks status only. The harness now requires git 2.28+ (2.29+ with SHA-256 enabled for the new case), which the pinned `.ko.yaml` image satisfies.

**Caveats for follow-up:** document the git-version floor and consider threading the configured `-git-binary` into setup. Neither blocks merge.

## Verdict

Approve - correct, well-scoped, and the SHA-256 path works end to end; only nits remain.

The change removes fakegitserver's dependence on go-git's build-time hash choice and makes repo creation deterministic by passing explicit `--object-format`, `--initial-branch=master`, and `--template=`. I reproduced the reported behavior locally: clone, fetch by tip and non-tip commit ID, and push through `GitCGIHandler` all succeed for a SHA-256 repo, and a setup that leaves no commit returns 200. CI is green at 55f6ad5, including `pull-prow-unit-test`, `pull-prow-integration`, `pull-prow-verify-lint`, and the race lanes.

## What this PR does

- Replaces go-git (`git.PlainInit`, `git.PlainOpen`, `repo.Log`) in the fakegitserver with the git CLI, avoiding go-git's build-time fixed hash and its `unknown extension: objectformat` failure on SHA-256 repos.
- Adds optional `RepoSetup.ObjectFormat`; the server always passes `--object-format` (default `sha1`), plus `--initial-branch=master` and `--template=`, so repos are deterministic regardless of host config.
- Rewrites `getLog` as `git log --all`, which also changes "setup script made no commit" from a 500 to a 200 with an empty body.
- Adds a handler-level test for the default, SHA-256, and unknown formats, and for `GIT_DIR` not leaking into the new repo; documents `object_format` in the integration-test docs.

## Findings

### [nit] Test's environment isolation does not reach the handler's git
- where: `test/integration/internal/fakegitserver/fakegitserver_test.go:30-37`
- concern: `t.Setenv("GIT_DEFAULT_HASH", "sha256")` and the `GIT_CONFIG_*` values only affect the test process; `runGit` starts git with an empty environment (`fakegitserver.go:230`), so they never reach the server's git. The "default object format" case would still pass if `--object-format=sha1` were dropped, because it proves git's compiled-in default rather than the explicit flag.
- excerpt: |
    // fakegitserver.go:230
    cmd.Env = []string{}

    // fakegitserver_test.go:33-37
    // Local defaults must not change the repos that the server creates.
    t.Setenv("GIT_DEFAULT_HASH", "sha256")
    t.Setenv("GIT_CONFIG_COUNT", "1")
    t.Setenv("GIT_CONFIG_KEY_0", "init.defaultBranch")
    t.Setenv("GIT_CONFIG_VALUE_0", "main")

### [nit] `wantBody` defaults to "" so the Contains assertion is vacuous on success
- where: `test/integration/internal/fakegitserver/fakegitserver_test.go:46,78`
- concern: `strings.Contains(s, "")` is always true, so the two success cases skip the body check entirely. The later HEAD check covers the important part, but the assertion reads as if it validates the body. Guard it with `if testCase.wantBody != ""`.
- excerpt: |
    if !strings.Contains(rec.Body.String(), testCase.wantBody) {

### [nit] Mutex rationale is stale; config is now repo-local
- where: `test/integration/internal/fakegitserver/fakegitserver.go:145-149`
- concern: `git config` without `--global` only writes `.git/config`, so concurrent setups no longer contend for `/root/.gitconfig`; that was a consequence of the go-git API. The lock and the comment can likely be dropped. Setup scripts were already serialized by the same lock, so this is cleanup, not a behavior change.
- excerpt: |
    // setupRepo might need to access global git config, concurrent
    // modifications of which could result in error like "exit status 255
    // error: could not lock config file /root/.gitconfig". Use a mux to
    // avoid this

### [nit] `runGit` ignores the server's configured git binary
- where: `test/integration/internal/fakegitserver/fakegitserver.go:226-236`
- concern: The CGI handler uses the `-git-binary` flag (`test/integration/cmd/fakegitserver/main.go:55,81`), but setup always invokes `git` from `PATH`. If those ever differ, repo creation and serving use different git builds. Threading the configured binary through would keep them consistent; a comment would also do.
- excerpt: |
    func runGit(dir string, args ...string) (string, error) {
        cmd := exec.Command("git", args...)

### [nit] The empty-repo behavior change is untested and undocumented
- where: `test/integration/internal/fakegitserver/fakegitserver_test.go:42-71`
- concern: The PR body calls out that a setup leaving no commit now returns 200 with an empty log, but the test table only covers repos with a commit, and `site/content/en/docs/test/integration/fakegitserver.md:57-58` does not mention it. A subtest posting a no-op script would lock the behavior in.
- excerpt: |
    // fakegitserver.go:222-224
    func getLog(repoPath string) (string, error) {
        return runGit(repoPath, "log", "--all")
    }

### [question] Should `object_format` be validated or passed through?
- where: `test/integration/internal/fakegitserver/fakegitserver.go:52-54`
- concern: The comment says the field is "sha1" or "sha256", but any value is forwarded to `git init`; an unknown one returns 500 with raw git stderr (as the test asserts for `sha3`). That is acceptable for a test helper, but is the doc comment meant to be the contract, and would a 4xx with a validation error be more useful to test authors?
- excerpt: |
    // Object format (hash algorithm) of the repo, "sha1" (the default) or
    // "sha256".
    ObjectFormat string `json:"object_format,omitempty"`

## Checked

- `go test ./test/integration/internal/fakegitserver/` passes; `gofmt -l` and `go vet` are clean.
- End-to-end SHA-256 through `GitCGIHandler`: clone, fetch by tip and non-tip commit ID, and push all succeed (client repo created with `--object-format=sha256`; a SHA-1 client cannot consume SHA-256, as expected).
- Empty `git log --all` exits 0 (verified on git 2.56; git's "no commits yet" fatal is gated on having no revision input, which `--all` supplies).
- `--template=`, `--initial-branch=master`, and explicit `--object-format` produce the expected bare repo, branch, and config values asserted by the new test.
- No caller changes needed: `ObjectFormat` is optional, `setupRepo` and `getLog` are unexported, and `Client.SetupRepo` is unchanged. go-git remains in `go.mod` for other packages, so no dependency cleanup is expected.
- PR state at review time: open, no human review yet; the approval notifier asks for an assignee once `lgtm` exists.

## Open questions

- The new test runs in the hermetic unit lane (it lives under `test/integration`, which `make unit` covers via `./...`) and requires git with SHA-256 support (`--object-format=sha256`, `rev-parse --show-object-format`). Is that minimum git version acceptable for `make unit` on developer machines, or should the SHA-256 case skip when unsupported?
- Do you want the no-commit setup to keep returning 200, or would surfacing "repo has no commits" as an error be more useful when debugging a broken setup script?
