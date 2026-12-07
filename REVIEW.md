---
pr: kubernetes-sigs/prow#1109
title: "deck: handle SHA-256 hashes in PR history"
head_sha: 7586e6d2601b23fd4a8f5206dafc9382633732a0
base: main
reviewed_at: 2026-12-05T23:33:51Z
verdict: approve
---

# Review

## Verdict
Approve, with non-blocking suggestions. The change correctly extends Deck's PR-history hash handling from 40 to 40-or-64 characters across parsing, linking, and sorting, fixing all three SHA-256 symptoms called out for deck in #1106. Code Quality approves and Deployment Risk is LOW with no breaking changes; the recurring comparator note is pre-existing and not introduced here, so it should not block the merge.

## What this PR does
- Widens `pullCommitRe` so `getPullCommitHash` accepts 40- or 64-character hashes for both the base-ref hash and the captured head hash in `started.Pull`.
- Adds `isFullHash` (40 or 64) and uses it in `updateCommitData` so SHA-256 commits get a 7-character display prefix and a GitHub commit link instead of the full unlinked hash.
- Uses `isFullHash` in `latestCommit.Less` so SHA-256 commits sort by latest build time instead of being grouped with unknown hashes, giving columns a stable order.
- Adds tests for 64-character parsing, prefix/link generation, sorting, and rejection of a 63-character hash.

## Findings

### [should-fix] `latestCommit.Less` is not a total ordering for multiple non-full hashes
- where: `cmd/deck/pr_history.go:73-81`
- concern: When both entries are non-full hashes, `Less(i, j)` returns `true` and `Less(j, i)` also returns `true`, which `sort.Sort` documents as undefined behavior. The map is keyed by hash string, so a literal `Unknown` plus a malformed `finished.DeprecatedRevision` can produce two non-full buckets. This is pre-existing and not regressed by the PR, but the comparator is being touched and the PR's goal is deterministic ordering, so it is cheap to finish now (branch on `isFullHash`, then `latest`, tie-break on `Hash`).
- excerpt: |
    func (a latestCommit) Less(i, j int) bool {
    	if !isFullHash(a[i].Hash) {
    		return true
    	}
    	if !isFullHash(a[j].Hash) {
    		return false
    	}
    	return a[i].latest.Before(a[j].latest)
    }

### [should-fix] Hash-length rule duplicated across the regex and the helper
- where: `cmd/deck/pr_history.go:41` and `cmd/deck/pr_history.go:89-92`
- concern: "40 or 64" now appears in three places: the base-hash regex fragment, the head-hash regex fragment, and `isFullHash`. A future object format would require lockstep edits with nothing linking them. A shared `sha1Len`/`sha256Len` constant or a single source of truth would prevent drift.
- excerpt: |
    var pullCommitRe = regexp.MustCompile(`^[-\.\w]+:\w{40}(?:\w{24})?,\d+:(\w{40}(?:\w{24})?)$`)
    ...
    return len(hash) == 40 || len(hash) == 64

### [nit] Sort test omits the mixed 40/64 case and labels hashes by first character
- where: `cmd/deck/pr_history_test.go:188-203`
- concern: `TestLatestCommitSortsSHA256` exercises only 64-character hashes plus `Unknown`; adding a 40-character entry would lock in that both formats sort together, which is the cross-format behavior this change introduces. Using `c.Hash[:1]` as labels also silently assumes the first characters are unique.
- excerpt: |
    commits := []commitData{
    	{Hash: strings.Repeat("a", 64), latest: time.Unix(1, 0)},
    	{Hash: "Unknown", latest: time.Unix(4, 0)},
    	...
    }
    ...
    got = append(got, c.Hash[:1])

### [nit] Regex form and `isFullHash` contract could be spelled out
- where: `cmd/deck/pr_history.go:41` and `cmd/deck/pr_history.go:89-92`
- concern: `\w{40}(?:\w{24})?` is correct but non-obvious; `(?:\w{40}|\w{64})` reads more directly, and a comment should warn against "simplifying" it to `\w{40,64}`, which would wrongly accept 41–63. Also note in the doc comment that `isFullHash` checks length only, not hex validity.
- excerpt: |
    var pullCommitRe = regexp.MustCompile(`^[-\.\w]+:\w{40}(?:\w{24})?,\d+:(\w{40}(?:\w{24})?)$`)

### [question] Does a custom `githubHost` serve 64-character commit URLs?
- where: `cmd/deck/pr_history.go:98-99`
- concern: `githubCommitLink` builds `<host>/<org>/<repo>/commit/<sha>` for any configured host. On a GitHub Enterprise or custom host that does not support SHA-256 object IDs, a 64-character link would 404. This is cosmetic (the page still renders), but worth confirming if non-github.com hosts are in scope.
- excerpt: |
    func githubCommitLink(githubHost, org, repo, commitHash string) string {
    	return fmt.Sprintf("https://%s/%s/%s/commit/%s", githubHost, org, repo, commitHash)
    }

## Checked
- Existing SHA-1 (40-character) behavior is unchanged; the 40-character code path is byte-for-byte equivalent.
- The regex accepts exactly 40 or 64 characters and rejects 63 (covered by the new negative test).
- Pending-build path is fixed: `getBuildData` derives `commitHash` from `getPullCommitHash(started.Pull)`, so running SHA-256 jobs no longer fall back to `Unknown`.
- Finished-build path is covered too: `finished.DeprecatedRevision` is validated by `isFullHash`, so 64-character revisions also get links and sort correctly.
- The template (`cmd/deck/template/pr-history.html`) only consumes `HashPrefix` and `Link`, with no remaining length assumption.
- The shared `getPullCommitHash` consumer in `cmd/deck/job_history.go` only displays the hash, so widening the regex does not require changes there.
- No config, API, CLI, flag, or template surface is touched; deployment risk is LOW and rollback is a plain Deck redeploy.
- `go test ./cmd/deck/` passes (including the targeted tests); `gofmt -l` reports no formatting issues.
- Refuted during verification: the claim that the new sort test relies on undefined comparator behavior and passes by accident. The test contains exactly one non-full entry, so the comparator is a valid strict weak ordering there and the resulting order is deterministic.

## Open questions
- Is tightening the hash pattern from `\w` to `[0-9a-f]` in scope now, or intentionally deferred? `\w` also matches underscores and non-hex letters, and at 64 characters it can mint a bogus `/commit/` link. The PR body says hex validation is deliberately unchanged.
- Should a hard-coded 40/64 split be replaced with an explicit object-format signal if Git object formats diverge further, or is length-based inference acceptable for this display-only path?

## Followups

Recorded by `/review:followup` for PR #1109, merged 2026-12-05T23:55:13Z as `d5698bd1b52f63d090efee2068df6bd0a01770a8`; followups target `main`. 5 accepted, 0 skipped.

### 1. Make `latestCommit.Less` a total ordering
- **Category**: deferred-review
- **Necessity**: should
- **Mode**: deliver
- **Where**: `cmd/deck/pr_history.go:73-81`

```text
In `kubernetes-sigs/prow`, following PR #1109 ("deck: handle SHA-256 hashes in PR history"), make `latestCommit.Less` in `cmd/deck/pr_history.go` a valid strict weak ordering. It currently returns `true` for both `Less(i,j)` and `Less(j,i)` when both entries are non-full hashes. Branch on `isFullHash` first, then compare `latest`, then tie-break on `Hash`, so non-full entries sort last deterministically. Add regression tests in `cmd/deck/pr_history_test.go` covering two distinct non-full hashes and a mixed 40/64 slice. Acceptance: `go test ./cmd/deck/ -run TestLatestCommit -count=1` passes and the comparator never returns true in both directions. Scope guard: do not change unrelated hash parsing or the page template.
```

### 2. Validate `finished.DeprecatedRevision` before using it as the commit hash
- **Category**: tech-debt
- **Necessity**: could
- **Mode**: deliver
- **Where**: `cmd/deck/job_history.go:382-391`

```text
In `kubernetes-sigs/prow`, following PR #1109 ("deck: handle SHA-256 hashes in PR history"), harden commit-hash derivation in `getBuildData` (`cmd/deck/job_history.go:382-391`). It currently overwrites the regex-parsed `started.Pull` hash with any non-empty `finished.DeprecatedRevision`. Only accept `finished.DeprecatedRevision` when `isFullHash` reports it is a 40- or 64-character object name; otherwise keep the parsed hash or the existing `Unknown`. Add a case to `Test_getJobHistory` in `cmd/deck/job_history_test.go` with a finished build whose revision is not a full hash, asserting the commit hash does not become a bogus bucket. Acceptance: `go test ./cmd/deck/ -run Test_getJobHistory -count=1` passes. Scope guard: preserve precedence for valid full hashes and do not change Testgrid deprecation handling or the page template.
```

### 3. Consolidate the hash-format definition and clarify the regex
- **Category**: tech-debt
- **Necessity**: could
- **Mode**: deliver
- **Where**: `cmd/deck/pr_history.go:41` and `cmd/deck/pr_history.go:89-92`

```text
In `kubernetes-sigs/prow`, following PR #1109 ("deck: handle SHA-256 hashes in PR history"), remove duplicated hash-length knowledge in `cmd/deck/pr_history.go`. Define named constants (or a single shared pattern source) used by both `pullCommitRe` and `isFullHash` so a future object format is a one-place change. Spell the regex alternatives explicitly as `(?:\w{40}|\w{64})` and add a comment warning that `\w{40,64}` would wrongly accept 41-63 characters. Document in `isFullHash` that it checks length only, not hex validity. Acceptance: `go test ./cmd/deck/ -run 'TestGetPullCommitHash|TestUpdateCommitData' -count=1` passes and accepted inputs are unchanged. Scope guard: do not add hex validation or change behavior; this is a readability/DRY refactor only.
```

### 4. Broaden sort, `isFullHash`, and regex test coverage (probe)
- **Category**: tests
- **Necessity**: could
- **Mode**: probe
- **Where**: `cmd/deck/pr_history_test.go:188-203`
- **Probe targets**: mixed 40/64 sorting; two distinct non-full hashes through `sort.Reverse`; `isFullHash` at 39/40/41/63/64/65; regex mixed base/head lengths and 63/65 rejection.

```text
In `kubernetes-sigs/prow`, following PR #1109 ("deck: handle SHA-256 hashes in PR history"), write throwaway tests in `cmd/deck` to probe hash handling: mixed 40/64 sorting; two distinct non-full hashes through `sort.Sort(sort.Reverse(latestCommit(...)))`, asserting the comparator is a strict weak ordering (never `Less(i,j)` and `Less(j,i)` both true); `isFullHash` at 39/40/41/63/64/65; and `pullCommitRe` with mixed base/head lengths plus 63/65 rejection. Run them and triage each failure as a real implementation bug or a wrong test expectation. If a real bug is found, apply only the minimal production fix; otherwise change no files. Acceptance: every named behavior exercised and each failure classified with evidence. Scope guard: delete the probe tests before finishing and report any failing case so it can be kept as a regression test.
```

### 5. Promote the full-hash predicate to a shared helper for the other SHA-256 sites
- **Category**: tech-debt
- **Necessity**: could
- **Mode**: deliver
- **Where**: `cmd/deck/pr_history.go` -> `pkg/config/config.go:3561`, `pkg/gangway/gangway.go:605`

```text
In `kubernetes-sigs/prow`, following PR #1109 ("deck: handle SHA-256 hashes in PR history") and alongside the separate #1106 fixes, establish one shared definition of a full Git object name. Add a small exported helper (proposed home: a new `pkg/.../sha` package or an existing shared util package) exposing 40/64 length constants and an `IsFullSHA`/pattern predicate, with boundary tests (39/40/41/63/64/65). Preserve each caller's existing acceptance semantics; deck's current check is length-only and must not become stricter. Refactor `cmd/deck`'s `isFullHash`/`pullCommitRe` to use it, and use it from `pkg/config.BaseSHAFromContextDescription` and gangway's `(*Pull).Validate` when those gain SHA-256 support. Acceptance: `go test ./cmd/deck/ ./pkg/config/ ./pkg/gangway/` passes and the 40/64 rule is defined in exactly one place. Scope guard: do not change clonerefs object-format detection or add validation stricter than each caller already enforces; coordinate with the #1106 PRs rather than duplicating their work.
```
