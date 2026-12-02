---
pr: kubernetes-sigs/prow#1079
title: "git/v2: censor remote URL credentials in fetch logs"
head_sha: d4cd726c08b7bff26c53c4cb5bff791a0f8dccef
base: main
reviewed_at: 2026-12-01T22:40:45Z
verdict: approve
gate:
  decision: merge
  gated_at: 2026-12-02T13:46:06Z
  gated_head_sha: d4cd726c08b7bff26c53c4cb5bff791a0f8dccef
  reviewed_head_sha: d4cd726c08b7bff26c53c4cb5bff791a0f8dccef
---

# Review

## Gate

**Decision: merge.** The head is unchanged since the review (`d4cd726c0`), the local
`REVIEW.md` has no blocking or should-fix findings, and the only human review (`@Prucek`,
APPROVED at `d4cd726c0`) came with no inline comments and no concerns in its body. The
remaining findings are test-hardening nits that do not affect the shipped code, so there
is nothing to resolve before merging.

**Gating items:** none. The two unaddressed nits
(`pkg/git/v2/interactor_test.go:2121-2135`, `:2142-2146`) make the regression test less
future-proof, not the fix less correct.

**Merge risk:** none notable. The diff only changes how the remote is rendered in
`pkg/git/v2/interactor.go`'s log lines and in `FetchFromRemote`'s error text; no exported
API, configuration, or git-command behavior changes, and the uncensored remote is still
what is passed to `git fetch`. Nothing in the tree consumes or string-matches the old
message text. Blast radius is limited to the text of `Fetching ...` log lines — the
redacted form keeps the user and host, so log-shape-based parsing still works. Worth a
release note: with #696 this closes the installation-token leak in `hook`/`tide` fetch
logs, while the underlying formatter-ordering issue remains open.

## Verdict
Approve. Every place these three fetch paths put the resolved remote into a log line
or an error now goes through `censorURLCredentials`, matching what `publisher.go`
already does for pushes, and the new test demonstrates the leak on the parent commit.
The remaining comments are test-hardening nits; leaving the logrus formatter ordering
out of scope is the right call for a backportable change.

## What this PR does
- Wraps the resolved remote in `censorURLCredentials` at the three `git/v2` fetch log
  sites (`Fetch`, `FetchRef`, `FetchFromRemote`).
- Redacts the remote in `FetchFromRemote`'s returned error, which interpolated it directly.
- Adds a table-driven regression test covering all three methods and asserting that
  neither the returned error nor the emitted log message contains the token.
- Reuses the existing `url.Redacted()`-based helper shared with `publisher.go`; the git
  command itself still gets the original, uncensored remote.

## Findings

### [nit] Test would still pass if redaction leaked into the git command
- where: `pkg/git/v2/interactor_test.go:2121-2135`
- concern: `fakeExecutor` returns an error for any unconfigured key, so if a future refactor
  censored the remote passed to `Run` as well, the fetch would still "fail as expected" and
  the token checks would pass. The test therefore protects the log output but not the
  property that fetching keeps working with the real remote. Asserting the recorded args
  contain the unredacted remote would close that gap.
- excerpt: |
    executor: &fakeExecutor{
        records:   [][]string{},
        responses: map[string]execResponse{
            "fetch " + remote:                  {err: errors.New("oops")},
            "fetch " + remote + " pull/1/head": {err: errors.New("oops")},
            "fetch " + remote + " " + branch:   {err: errors.New("oops")},
        },
    },
    ...
    err := testCase.fetch(&i)
    if err == nil {
        t.Fatal("expected an error but got none")
    }

### [nit] Only `entry.Message` is scanned for the token
- where: `pkg/git/v2/interactor_test.go:2142-2146`
- concern: The current calls use `Infof`, so the message is the only carrier. If someone
  later switches to `WithField("remote", remote)`, the token would move to `entry.Data` and
  this test would keep passing. Scanning `entry.String()` (or the data map too) makes the
  regression test robust to that change.
- excerpt: |
    for _, entry := range hook.AllEntries() {
        if strings.Contains(entry.Message, token) {
            t.Errorf("log message contains the token: %q", entry.Message)
        }
    }

## Checked
- All remote-bearing log sites in `pkg/git/v2`: `interactor.go:514`, `:527`, `:541` are now
  censored; `publisher.go:83`/`:108` already were; `executor.go` censors command args before
  logging them.
- `Fetch`/`FetchRef` error paths wrap only the git output, not the remote. Git anonymizes
  userinfo in transport errors (verified: `git ls-remote https://x-access-token:<token>@nonexistent.invalid/org/repo`
  prints `unable to access 'https://nonexistent.invalid/org/repo/'`), and the censoring
  executor applies the registered-secret censor to output anyway.
- `RemoteUpdate` (`interactor.go:486-505`) and `MirrorClone` do not log the URL;
  `CloneWithRepoOpts`'s `from` is always the local cache dir (`client_factory.go:492`), so no
  additional site needed changing.
- The redacted form keeps the `x-access-token` username and the host, strips the token, and
  passes SSH/local-path remotes through unchanged — same shape as the publisher logs.
- `go test ./pkg/git/v2/`, `go vet ./pkg/git/v2/` and `gofmt` are clean; reverting
  `interactor.go` to the parent commit makes the new test fail with the token in both the
  log message and the `FetchFromRemote` error.

## Open questions
- Do you want a tracking issue for the formatter-ordering root cause (`logrusutil.ComponentInit()`
  replacing the secret-censoring formatter), so the other log lines that can carry
  installation tokens get audited rather than fixed one component at a time?
- Would you add the recorded-args assertion so the test also protects the "redaction never
  reaches the git command" property?
