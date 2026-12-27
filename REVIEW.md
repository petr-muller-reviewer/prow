---
pr: kubernetes-sigs/prow#801
title: "Add nil guard to publisher.Commit and set GitUser in GithubOptions.GitClientFactory"
head_sha: b8efacee1b5d98e1647b21dd97608647b8c6d301
base: main
reviewed_at: 2026-12-26T23:06:21Z
verdict: request-changes
gate:
  decision: do-not-merge
  gated_at: 2026-12-26T23:06:56Z
  gated_head_sha: b8efacee1b5d98e1647b21dd97608647b8c6d301
  reviewed_head_sha: b8efacee1b5d98e1647b21dd97608647b8c6d301
refresh_log:
  - from: b8efacee1b5d98e1647b21dd97608647b8c6d301
    to: b8efacee1b5d98e1647b21dd97608647b8c6d301
    summary: "No code changes. Maintainer ylink-lfs submitted CHANGES_REQUESTED review 2026-07-29T16:03:39Z with inline comment on publisher.go:56 re: error message lacking remediation guidance."
  - from: b8efacee1b5d98e1647b21dd97608647b8c6d301
    to: b8efacee1b5d98e1647b21dd97608647b8c6d301
    summary: "No code changes. petr-muller commented /ok-to-test; kubernetes-prow[bot] added ok-to-test and removed needs-ok-to-test. No new reviews or inline comments."
  - from: b8efacee1b5d98e1647b21dd97608647b8c6d301
    to: b8efacee1b5d98e1647b21dd97608647b8c6d301
    summary: "No code changes. k8s-triage-robot posted the standard inactivity notice and applied lifecycle/stale (2026-12-26T15:35:32Z). No new reviews, inline comments, or author activity; all prior findings remain unaddressed."
---

## Gate

**Verdict: do-not-merge.** The head (`b8efacee`) is unchanged since the saved review and unchanged since `@ylink-lfs`'s 2026-07-29 CHANGES_REQUESTED review. Every gating item — the blocking error-message concern, both test gaps, and the commit-identity concern — is unaddressed in the current head. The author has not pushed or responded since 2026-07-15, and the PR was marked `lifecycle/stale` on 2026-12-26.

Gating items:
- **Not addressed, blocks merge — `@ylink-lfs` CHANGES_REQUESTED (2026-07-29) and `REVIEW.md`:** `pkg/git/v2/publisher.go:56` still returns `GitUser is not set` with no remedy named. The maintainer asked for the error to tell developers how to fix it (set `GitUser` via `WithGitUser` / `ClientFactoryOpts.GitUser`). Revise the error, then get the CHANGES_REQUESTED resolved or re-reviewed.
- **Not addressed, should fix — `REVIEW.md` and `@ylink-lfs`:** `pkg/git/v2/publisher_test.go:28-133` has no `info: nil` case; the new no-panic branch is untested. Add a case asserting an error and no git calls.
- **Not addressed, should fix — `REVIEW.md`:** `pkg/flagutil/github.go:359` sets `GitUser`, but `pkg/flagutil/github_test.go` does not verify the resulting name/email for token or app authentication. Add focused coverage for the factory path.
- **Not addressed, reviewer concern stands — `@ylink-lfs` issue comment (2026-07-26):** `pkg/flagutil/github.go:359` still derives commit identity from the authentication login with an empty email. The reviewer asked for commit identity to be configured separately from auth and validation to follow prow convention, pointing to the paired `GitName`/`GitEmail` flags and `BotUser()` + `<login>@users.noreply.github.com` fallback in `cmd/generic-autobumper/bumper/bumper.go:327-341`. Supply a separately configured identity or agree a valid fallback with the reviewer before merging.

Independent merge risk: the full PR diff is four inserted lines in two files — no exported API, flag, config schema, or default changes. The behavioral change affects callers that make commits through `GitHubOptions.GitClientFactory` with token or app authentication (tide, hook, moonraker, deck, cherrypicker, generic-autobumper, sub, gangway): commits now use `<authentication login> <>` as the author, implicitly and without a release note in this PR. That may affect author attribution or downstream checks requiring a nonempty email; its scope is commit-producing callers, not every user of the factory. The nil guard changes a panic into a returned error for callers without `GitUser`, including Gerrit paths; that is a safe failure-mode change. No repo-specific compatibility skill applies to these two Go edits.

## What this PR does
- Fixes #800: `publisher.Commit` dereferenced `p.info` unconditionally, panicking with nil pointer when `GitUser` was unset.
- `pkg/git/v2/publisher.go`: adds `if p.info == nil` guard in `Commit`, returns wrapped error instead of panicking.
- `pkg/flagutil/github.go`: `GitClientFactory` now sets `opts.GitUser` (using the same `user` login as `opts.Username`, empty email) in the token/app-auth branch, root-causing the panic for the real-world construction path.
- No test changes included.
- Since previous review: no code changes (head SHA unchanged). A maintainer (`ylink-lfs`, MEMBER) submitted a CHANGES_REQUESTED review with one inline comment, escalating the tone on the error-message finding below from a style nit to a blocking ask.
- Since previous review (2026-09-27): no code changes. `petr-muller` commented `/ok-to-test`; `kubernetes-prow[bot]` added `ok-to-test` and removed `needs-ok-to-test`. No new reviews or inline comments.
- Since previous review (2026-12-26): no code changes (head still `b8efacee`). `k8s-triage-robot` posted the standard inactivity notice at 2026-12-26T15:35:32Z and applied `lifecycle/stale`; the PR is now 90+ days inactive and will go `rotten` then auto-close absent author or maintainer action. No new reviews, inline comments, or commits — the blocking error-message finding and both test gaps remain unaddressed.

## Findings

### [blocking] error message doesn't explain remedy
- where: `pkg/git/v2/publisher.go:55-57`
- concern: maintainer `ylink-lfs` (MEMBER) requested changes on 2026-07-29, commenting inline that "the returned error doesn't explain the remedy for developers." The message `"error committing %q: GitUser is not set"` tells the caller what's wrong but not how to fix it (e.g. set `GitUser` via `WithGitUser`/`ClientFactoryOpts.GitUser`, or which flag/option is responsible when reached via `GitClientFactory`). Needs a revision that names the fix, not just the symptom, before this can merge.
- excerpt: |
    if p.info == nil {
        return fmt.Errorf("error committing %q: GitUser is not set", title)
    }

### [should-fix] missing test for nil `info` guard
- where: `pkg/git/v2/publisher_test.go:28-133`
- concern: `TestPublisher_Commit` covers "info fails", "add fails", "commit fails", but has no case for `info == nil`, which is exactly the new branch being added. Should add a case with `info: nil`, `expectedErr: true`, `expectedCalls: [][]string{}`.
- excerpt: |
    p := publisher{
        executor: &e,
        info:     testCase.info,
        logger:   logrus.WithField("test", testCase.name),
    }
    actualErr := p.Commit(testCase.title, testCase.body)

### [should-fix] no test asserting GitClientFactory sets GitUser
- where: `pkg/flagutil/github.go:340-366`
- concern: the actual root-cause fix (populating `opts.GitUser` from the token/app-auth branch) has no accompanying test. A unit test asserting `opts.GitUser` is non-nil/returns expected user after this branch runs would cover the real bug, not just the defensive guard in publisher.go.
- excerpt: |
    opts.Username = func() (string, error) { return user, nil }
    opts.GitUser = func() (string, string, error) { return user, "", nil } // pass empty email, git allows this
    opts.Token = generator

### [question] empty email acceptable for all downstream consumers?
- where: `pkg/flagutil/github.go:359`
- concern: using an empty email is valid git (`--author "name <>"`), but worth confirming GitHub/downstream systems handle commits with empty-email authors as expected (e.g. commit attribution, signature/verification tooling) for every caller of `GitClientFactory` (tide, hook, moonraker, deck, cherrypicker, gerrit, generic-autobumper, sub, gangway).

### [nit] consider noreply-style email instead of empty string
- where: `pkg/flagutil/github.go:359`
- concern: a synthesized email like `<login>@users.noreply.github.com` (GitHub's own convention for bot commit authorship) would maximize compatibility with any external tooling that assumes a non-empty author email, versus the current empty string. Non-blocking follow-up.

## Checked
- Nil guard error format matches existing wrapping style in the same function (`fmt.Errorf("error committing %q: ...", title)`).
- `GitUser` is only set inside the `cookieFilePath == "" && (TokenPath != "" || AppPrivateKeyPath != "")` branch, consistent with where `Username`/`Token` are set — Gerrit path unaffected, correctly out of scope. The Gerrit path still leaves `GitUser` nil after this PR and relies solely on the new guard in `publisher.go` to fail cleanly instead of panicking — confirmed intentional defense-in-depth, not an oversight.
- All current callers of `GitClientFactory` (cmd/moonraker, cmd/tide, cmd/deck, cmd/hook, cmd/gangway, cmd/sub, cmd/external-plugins/cherrypicker, cmd/generic-autobumper/bumper, cmd/gerrit) go through this fixed path and benefit.
- Change is minimal and additive; low blast radius, no behavior change for already-correctly-configured callers. No config/CLI/API surface changes — safe, low-risk upgrade with clean rollback.
- Multi-perspective maintainer review (code quality, maintainability, deployment risk) independently converged on the same two findings below; deployment risk assessed LOW, maintenance burden assessed LOW.

## Open questions
- Can you revise the nil-guard error message in `publisher.go:56` to point the caller at the fix (e.g. mention `WithGitUser`/`ClientFactoryOpts.GitUser`), per ylink-lfs's review comment?
- Can you add a `TestPublisher_Commit` case covering `info == nil` to lock in the new guard?
- Can you add/extend a test in `pkg/flagutil/github_test.go` verifying `GitClientFactory` populates `opts.GitUser` when token/app auth is configured?

## Followups

### deferred-review: caller-configurable commit identity for GitClientFactory (completes the #800 fix)
- where: `pkg/flagutil/github.go:40-56,340-366`, `pkg/git/v2/publisher.go:53-57`, `pkg/git/v2/client_factory.go:177-178,420`
- necessity: should — PR #801 fixes the #800 panic but not the configurability the issue asked for; recorded as a followup so the better fix is not lost whether #801 merges as-is or is revised first.

```text
In kubernetes-sigs/prow, following PR #801 ("Add nil guard to publisher.Commit and set GitUser in GithubOptions.GitClientFactory"; open at time of writing — if it has merged, work from the default branch), finish the fix for issue #800 so callers can configure commit identity through GitHubOptions.GitClientFactory instead of inheriting the authentication login with an empty email.

Context: PR #801 added a nil guard in pkg/git/v2/publisher.go Commit (keep it) and hardcoded opts.GitUser = func() (string, string, error) { return user, "", nil } in pkg/flagutil/github.go:359. Reviewer ylink-lfs asked for commit identity to be configured separately from authentication and for validation to follow prow convention. Issue #800's second requested fix — "let callers set the git user through GitHubOptions.GitClientFactory" — is not delivered by the hardcoded line, and the Gerrit/cookie-file branch still leaves GitUser nil.

Task:
1. Add GitName and GitEmail fields to flagutil.GitHubOptions with --git-name / --git-email flags, mirroring cmd/generic-autobumper/bumper/bumper.go:119-126 (a pair; error if exactly one is set).
2. In GitHubOptions.GitClientFactory (pkg/flagutil/github.go:340-366), build opts.GitUser from those fields when set.
3. When unset, fall back to the bot identity convention from bumper.go:327-341: call gc.BotUser(), append "[bot]" to the login if missing, and use "<login>@users.noreply.github.com" as the email. Apply to the token/app branch; confirm with maintainers whether the Gerrit branch should get a fallback too or keep returning the nil-guard error.
4. Keep the nil guard in publisher.Commit but revise its error message to name the remedy (set --git-name/--git-email, or WithGitUser / ClientFactoryOpts.GitUser for library callers).
5. Add tests: a TestPublisher_Commit case with info: nil asserting an error and no git calls (pkg/git/v2/publisher_test.go); a pkg/flagutil/github_test.go case asserting opts.GitUser returns the configured name/email when the flags are set and the noreply fallback when unset.

Acceptance criteria: --git-name/--git-email are settable through GitHubOptions and validated as a pair; GitClientFactory yields a working GitUser for token and app auth with a non-empty noreply email by default; the nil-guard error names the fix; both test files cover the new behavior; no in-repo caller of GitClientFactory changes behavior (none call publisher.Commit — verified by repo-wide grep).

Scope guard: do not change how cherrypicker (cmd/external-plugins/cherrypicker/server.go uses r.Config + git am), the interactor merge path (pkg/git/v2/interactor.go:357), or generic-autobumper (bumper.go gitCommit) create commits — they have their own identity handling. Do not add unrelated flags or refactor GitHubOptions beyond the two new fields.
```

### tech-debt: relocate GitClientFactory's git-client construction out of flagutil
- where: `pkg/flagutil/github.go:337-366` (pre-existing `TODO(chaodaiG)`), target home `pkg/git/v2/`
- necessity: could — pure structural cleanup; the PR's GitUser wiring makes the auth/git-client seam visible, but extracting it is out of scope for a 4-line bugfix.

```text
In kubernetes-sigs/prow, following PR #801 ("Add nil guard to publisher.Commit and set GitUser in GithubOptions.GitClientFactory"; open at time of writing — if it has merged, work from the default branch), relocate the git client construction logic out of pkg/flagutil/github.go.

Context: GitHubOptions.GitClientFactory (pkg/flagutil/github.go:340-366) carries a pre-existing "TODO(chaodaiG): move this logic to somewhere more appropriate instead of in github.go". It assembles a gitv2.ClientFactoryOpts (Censor, CookieFilePath, Host, Persist, SigningKeyPath, CacheDirBase, Username, GitUser, Token) inside a file whose job is GitHub flag/auth handling. PR #801 added the GitUser line, making the seam between auth resolution and git-client construction visible.

Task: move the ClientFactoryOpts assembly (including the GitUser wiring) into a helper in pkg/git/v2 (or a small dedicated package), leaving GitHubOptions.GitClientFactory as a thin wrapper that resolves GitHub authentication and delegates. Keep the exact same options and behavior; update or add tests as needed.

Acceptance criteria: pkg/flagutil/github.go no longer builds ClientFactoryOpts inline; the TODO is resolved or removed; GitClientFactory returns a factory with identical options to today for token, app, and cookie-file auth; existing tests pass; no caller observes a behavior change.

Scope guard: no behavior changes, no new flags, no changes to how callers use the factory; do not refactor unrelated parts of flagutil or pkg/git/v2.
```

### tests: end-to-end probe of the new commit path with empty-email identity
- where: `pkg/flagutil/github.go:359` → `pkg/git/v2/publisher.go:53-66`
- necessity: could — the PR's only behavioral change is `GitUser = <auth login>, ""`; nothing verifies a real git commit with that identity works, and the author's "git allows this" is an assumption worth testing.
- Mode: probe

```text
In kubernetes-sigs/prow, following PR #801 ("Add nil guard to publisher.Commit and set GitUser in GithubOptions.GitClientFactory"; open at time of writing — if it has merged, work from the default branch), probe the new commit path end-to-end. Mode: probe — the tests are throwaway; the deliverable is any bug they surface.

Context: PR #801 sets opts.GitUser = func() (string, string, error) { return user, "", nil } in pkg/flagutil/github.go:359, so publisher.Commit (pkg/git/v2/publisher.go:53-66) creates commits with --author "<login> <>" (empty email). The PR comment asserts "git allows this"; no test exercises a real git commit with this identity.

Task: write temporary tests (scratch space or uncommitted files) that: (a) build a real client via flagutil.GitHubOptions.GitClientFactory with token auth, run publisher.Commit against a temp git repo, and assert the commit is created and `git log --format='%an|%ae'` shows the expected login and empty email; (b) exercise the app-auth branch if feasible (it may need a fake app private key — if not feasible, say why); (c) exercise the cookie-file/Gerrit branch and assert Commit returns the new "GitUser is not set" error instead of panicking. Run them, then classify each result: real implementation bug (e.g. git rejects the empty email, malformed commit, downstream push/attribution breakage) vs test/expectation mistake.

Acceptance criteria: every named behavior was exercised; each failure classified with evidence. If real bugs were found: the minimal fix is applied, nothing else. If none: no files changed. Delete the probe tests before finishing; report the failing case for each bug so it can be kept as a regression test.

Scope guard: do not submit the probe tests unless a bug is found and keeping them is requested; do not change identity semantics (that is the separate "completes the #800 fix" followup); do not fix style or unrelated code.
```

### cleanup: wrap the p.info() error with commit context in publisher.Commit
- where: `pkg/git/v2/publisher.go:58-60`, `pkg/git/v2/publisher_test.go:79-85`
- necessity: could — every other failure in Commit is wrapped with `error committing %q: ...`; the GitUser getter error is returned bare, losing which operation failed.

```text
In kubernetes-sigs/prow, following PR #801 ("Add nil guard to publisher.Commit and set GitUser in GithubOptions.GitClientFactory"; open at time of writing — if it has merged, work from the default branch), make publisher.Commit's error wrapping consistent.

Context: pkg/git/v2/publisher.go Commit wraps every failure with `error committing %q: ...` except the p.info() call (lines 58-60), which returns the bare error. PR #801 touched this exact function and added a new error path right next to it.

Task: change `return err` to `return fmt.Errorf("error committing %q: %w", title, err)`. Extend the existing "info fails" case in pkg/git/v2/publisher_test.go (around line 79-85) to assert the wrapped message.

Acceptance criteria: an info() failure returns an error containing `error committing "<title>":`; the test asserts it; `go test ./pkg/git/v2/...` passes.

Scope guard: do not change the nil-guard message (covered by the "completes the #800 fix" followup); do not alter other error strings; do not refactor Commit.
```
