---
pr: kubernetes-sigs/prow#1107
title: "config: accept SHA-256 base SHAs in context descriptions"
head_sha: 8fd41c946af1a23beefc7b678eefe6c703aae1a3
base: main
reviewed_at: 2026-12-05T23:38:45Z
verdict: approve
---

# Review

## Verdict

Approve. The change does exactly what it claims: `BaseSHAFromContextDescription` now accepts a 64-character (SHA-256) object name as well as a 40-character (SHA-1) one, in both the current and deprecated delimiter forms, so Tide can recover the base SHA from a status description on a SHA-256 repository. It is a minimal, well-scoped fix with a round-trip test that exercises the new and rejected lengths.

## What this PR does

- Replaces the hard-coded `len(...) == 40` checks in `BaseSHAFromContextDescription` with an `isFullSHA` helper that accepts 40 or 64 characters.
- Applies the new check to both the `" BaseSHA:"` delimiter and the deprecated `" Basesha:"` fallback.
- Adds a 64-character round-trip test case and a 63-character negative case to `TestContextDescriptionWithBaseShaRoundTripping`.
- Leaves `ContextDescriptionWithBaseSha` unchanged; it already preserves the full suffix, so a 64-character SHA survives the 140-character description limit (the human-readable part is what gets truncated).

## Findings

### [nit] Negative test only covers a length below 64, not above it

- where: `pkg/config/config_test.go:9215`
- concern: The negative case pins a 63-character value, which proves lengths between 40 and 64 are rejected, but not that lengths just above 64 are. Since `isFullSHA` is a two-value whitelist this is low risk, but a 65-character case would pin the upper boundary the same way.
- excerpt: |
    {
        name:        "sha of another length is not returned",
        shaIn:       "0f9c2e5b8a7d6c4b3a291807f6e5d4c3b2a1908f7e6d5c4b3a2918070f6e5d4",
        expectedSha: "",
    },

## Checked

- `ContextDescriptionWithBaseSha` always keeps the suffix intact (`truncate` only shortens `humanReadable`), so the full 64-character SHA round-trips within the 140-character limit; the test also asserts the total length.
- `BaseSHAFromContextDescription` is the only SHA-tail-length-sensitive parser; the other `== 40` occurrences (`cmd/deck/pr_history.go`) are display/sorting code and unaffected.
- Tide's consumer (`pkg/tide/tide.go:1125`) compares the parsed value by full-string equality against the pool's base SHA, so a 64-character result now matches where it previously fell through to a retest; a non-hex tail cannot false-match a real OID.
- `go test ./pkg/config -count=1` passes, as does the targeted round-trip test; `gofmt` and `git diff --check` are clean.
- PR CI is green except the `tide` gate, and `Prucek` had already approved.

## Open questions

- `isFullSHA` is length-only, not a hex check. That mirrors the previous 40-character behavior and cannot cause a false match in Tide, but if the intent is "valid SHA" rather than "length of a full object name", a hex check would tighten it. Intentional to keep it length-only?

## Followups

### 1. tests: Harden the `BaseSHAFromContextDescription` test table
- category: tests
- necessity: should
- mode: probe
- where: `pkg/config/config_test.go:9192`, `pkg/config/config.go:3562`
- why: The deprecated-delimiter branch changed by #1107 is never exercised with a 64-char SHA (the round-trip helper only writes `BaseSHA:`), and the invalid-length case only pins 63.
- handoff prompt:

```text
In kubernetes-sigs/prow, following PR #1107 ("config: accept SHA-256 base SHAs in context descriptions", head 8fd41c9, merging to main), write throwaway probe tests for BaseSHAFromContextDescription in pkg/config/config_test.go.

Context: #1107 replaced the 40-char-only check with isFullSHA (accepts 40 or 64 chars) on both the current " BaseSHA:" branch and the deprecated " Basesha:" fallback (pkg/config/config.go:3558-3573). The existing round-trip test only produces the current delimiter, and the invalid-length case only covers 63 chars. There is an end-to-end Tide test for the deprecated delimiter, but it uses a 40-char value (pkg/tide/tide_test.go:4080 with the const at :3818).

Task: add table cases (or a direct parser test) that exercise:
- a 64-char SHA through the deprecated " Basesha:" delimiter: BaseSHAFromContextDescription("Job succeeded. Basesha:" + <64 hex chars>) must return that SHA;
- acceptance at exactly 40 and 64 chars;
- rejection at 39, 41, 63, and 65 chars.

Run: go test ./pkg/config -run 'TestContextDescriptionWithBaseShaRoundTripping|TestBaseSHA' -count=1
For each failure, decide whether it is a real implementation bug in isFullSHA/BaseSHAFromContextDescription or a wrong expectation.

Acceptance criteria: every named case is exercised; each failure is classified with evidence. If a real bug is found, apply the minimal fix only; if none, no files changed.
Scope guard: delete the probe tests before finishing; do not change style, unrelated code, or add non-probe tests. Report each failing case (input, expected, actual) and any minimal fix so it can be kept as a regression test if wanted.
```

### 2. tests: Tide-level regression test for a 64-char base SHA
- category: tests
- necessity: should
- mode: probe
- where: `pkg/tide/tide_test.go:3817`, case near `:4080`
- why: The bug is a Tide symptom (a 64-char stored base SHA treated as missing), but every Tide case uses the single 40-char baseSHA const at `:3818`; only the parser is covered, not prowJobsFromContexts reusing the result.
- handoff prompt:

```text
In kubernetes-sigs/prow, following PR #1107 ("config: accept SHA-256 base SHAs in context descriptions", head 8fd41c9, merging to main), write throwaway probe tests at the Tide layer.

Context: the bug is that Tide treated a stored 64-char SHA-256 base SHA as missing. pkg/tide/tide.go prowJobsFromContexts parses the description via config.BaseSHAFromContextDescription and includes the context only when baseSHAForContext == baseSHA. TestAccumulateReturnsCorrectMissingTests (pkg/tide/tide_test.go:3817) exercises this but hard-codes one 40-char const baseSHA (:3818) for all cases, so no case covers a 64-char base.

Task: parameterize the table with a per-case base SHA (defaulting to the existing 40-char const) or add a dedicated test, then exercise:
- matching 64-char base SHA: a success context whose description is "Job succeeded. BaseSHA:" + <same 64 hex chars> must NOT be reported missing;
- mismatched 64-char base SHA: the same description with a different pool base SHA must be reported missing;
- optionally the deprecated " Basesha:" form with a 64-char value.

Run: go test ./pkg/tide -run TestAccumulateReturnsCorrectMissingTests -count=1
Triage each failure as a real implementation bug vs a wrong expectation.

Acceptance criteria: every named behaviour is exercised; failures classified with evidence; minimal fix only if a real bug is found; otherwise no files changed.
Scope guard: delete the probe changes before finishing; do not fix unrelated test or style issues. Report each failing case (input, expected, actual) and any minimal fix.
```

### 3. cleanup: Make `isFullSHA`'s length-only contract explicit
- category: cleanup
- necessity: could
- mode: deliver
- where: `pkg/config/config.go:3570-3573`, `:3555-3557`
- why: The helper's name implies validation but it only checks length, and the doc comment still says "no valid sha"; all three reviewers flagged the ambiguity. Harmless because Tide exact-matches the real OID, so it was non-blocking.
- handoff prompt:

```text
In kubernetes-sigs/prow, following PR #1107 ("config: accept SHA-256 base SHAs in context descriptions", head 8fd41c9, merging to main), make the length-only nature of the SHA check explicit in pkg/config/config.go.

Current code post-#1107:
- isFullSHA (pkg/config/config.go:3570-3573) returns len(s)==40 || len(s)==64, but its name implies full validation; it does not verify hex.
- BaseSHAFromContextDescription's doc comment (:3555-3557) says "no valid sha" without stating the accepted lengths.
- 40 and 64 are bare literals.

Task:
1. Rename isFullSHA to hasFullSHALength (or keep the name and add a doc comment making length-only semantics explicit), keeping call sites consistent.
2. Introduce named constants for the accepted lengths (e.g. sha1HexLen = 40, sha256HexLen = 64) in the existing const block near :3575 and use them.
3. Update the BaseSHAFromContextDescription doc comment to state that it accepts 40- or 64-character tails and that the check is length-only.

Do not add hex validation or change parsing behavior.

Acceptance criteria: go test ./pkg/config -count=1 passes; gofmt -l on the changed files is empty; rg 'isFullSHA' returns nothing; the comment states the accepted lengths and length-only validation.
Scope guard: only pkg/config/config.go (and test references if the rename requires them); no behavioral change.
```

### 4. tech-debt: Centralize the SHA-1/SHA-256 object-ID notion
- category: tech-debt
- necessity: could
- mode: deliver
- where: `pkg/config/config.go:3572`, `pkg/gangway/gangway.go:606`, `cmd/deck/pr_history.go:41`
- why: This PR adds a local definition of a full object ID just as SHA-256 support starts landing, while gangway (`^[0-9a-f]{40}$`) and deck (40-char parsing/sorting) still assume SHA-1; #1106 lists both. A shared primitive prevents drift.
- handoff prompt:

```text
In kubernetes-sigs/prow, following PR #1107 ("config: accept SHA-256 base SHAs in context descriptions", head 8fd41c9, merging to main), introduce a shared definition of full git object-ID lengths and use it from pkg/config.

Context: #1107 added isFullSHA accepting 40 or 64 chars locally in pkg/config (possibly renamed/named-constant by a prior followup). Other components still assume SHA-1: pkg/gangway/gangway.go:606 uses ^[0-9a-f]{40}$, and cmd/deck/pr_history.go parses/sorts only 40-char hashes. Issue #1106 tracks the broader SHA-256 work.

Task: add a small internal helper (choose the existing package that best fits, e.g. pkg/git) exposing the accepted object-ID lengths (40 for SHA-1, 64 for SHA-256) and a predicate for "has a full object-ID length". Adopt it in pkg/config/config.go in place of local constants/literals. Do NOT change gangway or deck behavior in this change; just make the shared primitive available and note them as future consumers.

Acceptance criteria: constants/predicate are documented and appropriately visible; pkg/config uses them; go test ./pkg/config ./pkg/git -count=1 passes; no behavior change; gofmt clean.
Scope guard: declaration plus pkg/config adoption only. No gangway/deck migration, no hex-validation change, no parser behavior change.
```

### 5. tech-debt: Make `truncate` rune-safe
- category: tech-debt
- necessity: could
- mode: deliver
- where: `pkg/config/config.go:3593-3600`
- why: With a 64-char SHA the human-readable budget drops from ~91 to ~67 bytes, so the byte-slicing truncate is more likely to split a multi-byte rune and emit invalid UTF-8 in a status description. Pre-existing and cosmetic, so it did not block.
- handoff prompt:

```text
In kubernetes-sigs/prow, following PR #1107 ("config: accept SHA-256 base SHAs in context descriptions", head 8fd41c9, merging to main), make truncate in pkg/config/config.go rune-boundary safe.

Context: ContextDescriptionWithBaseSha truncates the human-readable part to fit the 140-byte status description (pkg/config/config.go:3537-3552). truncate (:3593-3600) slices bytes (in[:half]), which can split a multi-byte UTF-8 rune. #1107's 64-char SHA suffix shrinks the human-readable budget from ~91 to ~67 bytes, making this more likely.

Task: change truncate to cut on rune boundaries while preserving the elide marker and the existing maximum-length behavior. Add a test in pkg/config/config_test.go covering multi-byte input (e.g. emoji/CJK) with a 64-char base SHA: the result must be valid UTF-8 and within contextDescriptionMaxLen.

Acceptance criteria: go test ./pkg/config -count=1 passes; the new test asserts utf8.ValidString(result) and len(result) <= contextDescriptionMaxLen; existing TestTruncate still passes; gofmt clean.
Scope guard: only truncate and its tests; no change to the delimiter/parser behavior or the 140-byte limit.
```
