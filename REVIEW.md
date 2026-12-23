---
pr: kubernetes-sigs/prow#1143
title: "clonerefs: retry transient promisor fetch failures during checkout and merge"
head_sha: cbcbb877d7ec75bc0fccd6da9655fc5d7c289849
base: main
reviewed_at: 2026-12-23T17:17:56Z
verdict: approve
---

# Review

## Verdict

Approve — the retry and recovery logic correctly handles the transient promisor fetch failures described in #1142, with only minor test-robustness suggestions.

The implementation limits retries to partial clones and to the promisor fatal line, excludes deterministic auth/404/`not our ref` failures, and restores repository state before each retry. Merge recovery resets to the recorded pre-merge SHA (covering early unlinked files, leftover merge state, and already-written merge commits), checkout recovery handles both existing and unborn HEAD, and `--no-stat` avoids the post-commit diffstat fetch. Non-partial clone command sequences are unchanged.

## What this PR does

- Adds a `promisorRetryCommand` wrapper for partial-clone `git checkout` and `git merge`, retrying only when output contains `fatal: could not fetch <oid> from promisor remote` and no deterministic failure markers.
- Restores repository state before each retry: merge resets to the pre-merge HEAD SHA and cleans; checkout resets/cleans when HEAD exists, or restores the unborn HEAD symref and empties the index/worktree.
- Passes `--no-stat` to partial-clone merges so the post-commit diffstat cannot trigger a lazy promisor fetch after HEAD advances.
- Factors partial-clone detection into `isPartialClone`.
- Adds unit tests for error classification and state recovery, plus end-to-end tests using a flaky `git-upload-pack` wrapper.

## Findings

### [should-fix] Exact upload-pack call counts make the end-to-end test version-sensitive
- where: `pkg/pod-utils/clone/clone_test.go:1717-1721`
- excerpt: |
    countBytes, err := os.ReadFile(countFile)
    check(err)
    if got := strings.TrimSpace(string(countBytes)); got != fmt.Sprintf("%d", tc.wantCalls) {
        t.Errorf("upload-pack call count = %s, want %d\n%s", got, tc.wantCalls, FormatRecord(record))
    }
- concern: `wantCalls` depends on exactly when git decides to lazy-fetch (for example, whether `merge-tree` needs blobs for a content merge, or how checkout batches fetches). A future git version could change that and fail the test without a real regression. Consider asserting that the targeted call failed and a retry succeeded, or documenting the expected call sequence.

### [nit] Existing-HEAD checkout recovery is not directly tested
- where: `pkg/pod-utils/clone/clone.go:551-559`
- excerpt: |
    case retryRecoveryCheckout:
        if hasPreHEAD {
            if _, out, err := c.git("reset", "--hard", preHEAD).run(); err != nil {
                return fmt.Errorf("git reset --hard %s: %w (output: %s)", preHEAD, err, out)
            }
            if _, out, err := c.git("clean", "-ffdx").run(); err != nil {
                return fmt.Errorf("git clean -ffdx: %w (output: %s)", err, out)
            }
            return nil
        }
- concern: The unit tests cover unborn-HEAD checkout recovery and both merge recovery paths, but not this `hasPreHEAD` branch (the reused-workspace/re-run case). A small test that pre-populates HEAD, simulates a partial checkout, and verifies reset/clean/retry would close the gap.

## Checked

- Retry classification against the real Kueue timeout output from #1142, plus 503, generic upload-pack, `not our ref`, 403, merge conflict, and bad-ref cases.
- Merge recovery semantics: `git reset --hard <preHEAD>` + `git clean -ffdx` clears `MERGE_HEAD`, `MERGE_MODE`, `MERGE_MSG`, and `AUTO_MERGE`, restores unlinked files, and rewinds an already-written merge commit.
- Unborn-HEAD checkout recovery (`symbolic-ref` + `read-tree --empty` + `clean -ffdx`), including that it preserves sparse-checkout behavior.
- `git reset --hard` does not lazy-fetch in blobless/sparse clones when the pre-merge blobs are already present, so recovery does not depend on the promisor remote being reachable.
- Non-partial clone command sequences are unchanged.
- The end-to-end test's flaky wrapper: in both merge cases call 4 is the failing `git merge` and call 5 is the successful retry.
- `go test ./pkg/pod-utils/clone/...`, `go test -race` on the new tests, `go vet ./pkg/pod-utils/clone/...`, `golangci-lint run ./pkg/pod-utils/clone/...` (0 issues), and `go test ./pkg/clonerefs/...`.
- Credential exposure through the new retry logging: the retry log (`clone.go:519-522`) records `err` and `cmd`, not the captured `out`, which is where lazy-fetch errors can contain the token-bearing promisor URL; recovery errors (`clone.go:516`) only wrap output from local `reset`/`clean`/`symbolic-ref`/`read-tree` commands. Checkout/merge commands carry no credentials (the token is only embedded in `repositoryURI` for fetch, `clone.go:179-190`), and both logrus output and `Record` entries are censored (`clone.go:69-73`, `clone.go:93-95`). No PR-introduced leak found.
- Pre-existing behavior, not introduced by this PR: `cloneCommand.String()` includes all env vars (`clone.go:644-645`), the censoring formatter is process-global and snapshots one token per `Run`, and partial clone persists the credentialed promisor URL in `.git/config`.

## Open questions

- Would you be open to a regression test that runs a retried checkout/merge with a token embedded in the clone URI and asserts the token appears as `CENSORED` in both log output and `FormatRecord`? The existing `censorToken` tests cover the helper, but not the new retry logging path.
