---
pr: kubernetes-sigs/prow#1108
title: "gangway: accept SHA-256 pull SHAs"
head_sha: 2ece46cf6f44297e7798b27d393a56f8ec6ede23
base: main
reviewed_at: 2026-12-05T23:53:46Z
verdict: approve
---

# Review

## Verdict
Approve — the change is correct, minimal, and backed by a regression test that fails on `main`.

`Pull.Validate` previously rejected any SHA that was not exactly 40 lowercase hex characters, so gangway could not create jobs against SHA-256 repositories (issue #1106). Widening the pattern to admit 40 or 64 characters is the right fix at this layer, and `BaseSha` already only requires non-empty. The residual clonerefs inability to clone SHA-256 repositories is a separate component and is correctly left out of scope, with the caveat noted in the PR body.

## What this PR does
- Changes gangway's `(*Pull).Validate` regex from `^[0-9a-f]{40}$` to `^[0-9a-f]{40}([0-9a-f]{24})?$`, accepting SHA-1 and SHA-256 pull SHAs.
- Leaves the `BaseSha` non-empty-only check alone, which already admits 64-character values.
- Adds `pkg/gangway/gangway_test.go`, the package's first test, with a table covering valid 40/64-char SHAs and invalid empty, short, 48, 63, 65 and uppercase values.
- Documents in the PR body that clonerefs still cannot clone SHA-256 repositories (#1106).

## Findings

### [nit] Regex is recompiled on every call
- where: `pkg/gangway/gangway.go:604-606`
- concern: `regexp.MustCompile` runs on each `Validate()` call, i.e. once per `CreateJobExecution` request and per pull. The previous code had the same shape, so this is pre-existing rather than introduced, but the line is being touched anyway and hoisting it to a package-level `var pullShaRegexp = regexp.MustCompile(...)` is a one-line improvement.
- excerpt: |
    func (pull *Pull) Validate() error {
        // Commit SHA must be a 40-character (SHA-1) or 64-character (SHA-256) hex string.
        var validSha = regexp.MustCompile(`^[0-9a-f]{40}([0-9a-f]{24})?$`)

### [nit] Unused capture group in the regex
- where: `pkg/gangway/gangway.go:606`
- concern: `([0-9a-f]{24})?` is a capturing group that nothing reads; `(?:[0-9a-f]{24})?` or an explicit alternation `^(?:[0-9a-f]{40}|[0-9a-f]{64})$` states "40 or 64 characters" more directly. Behaviour is identical.
- excerpt: |

### [nit] Error message does not state the accepted lengths
- where: `pkg/gangway/gangway.go:607-609`
- concern: A caller sending a 48- or 65-character SHA gets back only the offending value. Naming the expected formats would make the rejection self-explanatory, e.g. `pull: invalid SHA: %q (want 40 or 64 lowercase hex characters)`. Optional.
- excerpt: |
    if !validSha.MatchString(pull.Sha) {
        return fmt.Errorf("pull: invalid SHA: %q", pull.Sha)
    }

## Checked
- Regex semantics: `^[0-9a-f]{40}([0-9a-f]{24})?$` matches exactly 40 or 64 lowercase hex characters and nothing in between; the table test exercises 40, 64, 48, 63, 65, empty and uppercase inputs.
- Regression value: substituting `upstream/main`'s `gangway.go` makes `TestPullValidate` fail on the 64-character case; the PR version passes.
- Downstream flow: `pull.Sha` is copied unchanged into `refs.Pulls[].SHA` (`pkg/gangway/gangway.go:396`), and `validateRefs` (`pkg/gangway/gangway.go:853`) only requires non-empty `BaseSHA`/`Pulls` — no further 40-character check in the gangway path.
- `BaseSha` needs no change: `Refs.Validate` only checks non-empty (`pkg/gangway/gangway.go:591`).
- Verification: `go test ./pkg/gangway/` passes, `go vet ./pkg/gangway/` reports nothing, `golangci-lint run ./pkg/gangway/...` reports 0 issues, `gofmt -l pkg/gangway/` is clean.
- The new test file's license header matches the repo convention.

## Open questions
- Is the PR-body caveat plus #1106 sufficient documentation for "jobs created this way still fail in clonerefs", or would a code comment near `Validate` help future readers?
- Any objection to hoisting the regex to package scope and naming the accepted lengths in the error message in this same PR?

## Followups

Recorded 2026-12-05 against kubernetes-sigs/prow#1108 (open, approved, not yet merged; head `2ece46cf6`). If the PR has merged by the time a followup runs, take `main` where that commit landed as the base. Tally: 3 accepted (2 deliver, 1 probe), 0 skipped.

Note: sibling SHA-256 work for `pkg/config` already exists as PR #1107, and clonerefs/deck are tracked in issue #1106 — none of that is duplicated below.

### cleanup: hoist and tighten the SHA regex
- where: `pkg/gangway/gangway.go:604-609`
- necessity: could
- mode: deliver
- source: unaddressed REVIEW.md nits

```text
In kubernetes-sigs/prow, following PR #1108 "gangway: accept SHA-256 pull SHAs" (merged to main; if not yet merged, branch sha256-gangway), do the following.

Task:
- In pkg/gangway/gangway.go, add a package-level regex following the repo convention for package-level regexes (see pkg/pjutil/filter.go:30), e.g.:
  var pullShaRegexp = regexp.MustCompile(`^(?:[0-9a-f]{40}|[0-9a-f]{64})$`)
- Replace the in-function `var validSha = regexp.MustCompile(...)` in `(*Pull).Validate` with the package-level var.
- Make the error name the accepted formats while keeping the existing prefix:
  return fmt.Errorf("pull: invalid SHA %q: want 40 or 64 lowercase hex characters", pull.Sha)
  (The current message is not matched anywhere in the repo, so changing it is safe.)

Acceptance criteria:
- `go test ./pkg/gangway/` passes, including TestPullValidate.
- `go vet ./pkg/gangway/`, `golangci-lint run ./pkg/gangway/...` and `gofmt -l pkg/gangway/` are clean.
- The regex accepts exactly 40 or 64 lowercase hex characters and rejects everything else.

Scope guard:
- No behaviour change beyond the error text.
- Do not touch BaseSha validation, test semantics, clonerefs, deck, pkg/config, or other components of issue #1106.
```

### tests: exercise the real request path and refs round-trip with SHA-256
- where: `pkg/gangway/gangway_test.go`, FIXME at `pkg/gangway/gangway.go:366`
- necessity: should
- mode: probe
- source: uncovered user-visible path; pre-existing FIXME in the touched file

```text
Mode: probe (throwaway tests; the deliverable is any real bug fix, never the tests).

In kubernetes-sigs/prow, following PR #1108 "gangway: accept SHA-256 pull SHAs" (merged to main; if not yet merged, branch sha256-gangway):

Task:
- Add throwaway tests in pkg/gangway/gangway_test.go (package gangway) that exercise:
  1. `(*Refs).Validate` and `(*CreateJobExecutionRequest).Validate` for a presubmit request whose Pull.Sha is a valid 64-character SHA-256 value (must be accepted), a valid 40-character value, and rejected lengths (empty, 39, 41, 48, 63, 65). This is the actual entry point that produced the "pull: invalid SHA" error.
  2. `ToCrdRefs` -> `FromCrdRefs` round-trip on a Refs value containing a 64-character Pull.Sha and a 64-character BaseSha, asserting no field is lost or altered (the FIXME at pkg/gangway/gangway.go:366).
- Run the tests and triage every failure: is it a real implementation bug (e.g. a validation rule that still rejects 64-character SHAs, or a conversion that drops a field) or a wrong expectation in the probe? Apply only the minimal fix for a real bug.

Acceptance criteria:
- Every listed behaviour is exercised.
- Each failure is classified with evidence.
- If no real bug is found, leave the tree with no changes (remove probe tests you added as new files).

Scope guard:
- Delete the probe tests before finishing; do not submit them.
- Do not fix style, naming, or unrelated code.
- Report the failing case for each real bug found so it can be turned into a regression test.
```

### tech-debt: one SHA validator for pull and base SHAs
- where: `pkg/gangway/gangway.go:591,604-609`
- necessity: could
- mode: deliver
- source: asymmetry left behind by the PR

```text
In kubernetes-sigs/prow, following PR #1108 "gangway: accept SHA-256 pull SHAs" (merged to main; if not yet merged, branch sha256-gangway), do the following.

Task:
- Extract an unexported `validateSHA(s string) error` in pkg/gangway/gangway.go that accepts exactly 40 or 64 lowercase hex characters. Reuse the package-level regex from the regex-cleanup followup if it has landed; otherwise create it.
- Use it from `(*Pull).Validate` for `pull.Sha`, preserving the `pull: invalid SHA` error prefix.
- In `(*Refs).Validate`, after the existing non-empty check for `BaseSha`, call the same helper and wrap the error as `gitRefs: invalid BaseSha: %s`. Keep the distinct "gitRefs: BaseSha cannot be empty" message for the empty case.
- Add table cases to pkg/gangway/gangway_test.go for a valid 64-character BaseSha and rejected values.

Acceptance criteria:
- `Pull.Sha` and `BaseSha` share one validation rule; no duplicated regex.
- `go test ./pkg/gangway/`, `go vet ./pkg/gangway/`, `golangci-lint run ./pkg/gangway/...` and `gofmt -l pkg/gangway/` are clean.
- Empty BaseSha still returns "gitRefs: BaseSha cannot be empty".

Scope guard:
- This is a behaviour change: clients sending a non-SHA BaseSha will now be rejected. Call that out in the PR description so it gets a compatibility decision.
- Do not alter the pull-SHA acceptance rules, and do not touch clonerefs, deck, pkg/config, or other components of issue #1106.
```
