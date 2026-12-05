---
issue: kubernetes-sigs/prow#1106
title: "clonerefs: cannot clone SHA-256 repositories"
state: open
labels: kind/feature
main_sha: 89d1184d0ea38137a5df6d79f4d608a67325eda8
triaged_at: 2026-12-05T22:02:47Z
verdict: accepted
advice:
  advised_at: 2026-12-05T23:36:03Z
  based_on_triaged_at: 2026-12-05T22:02:47Z
---

# Triage

## Verdict

Accepted — clonerefs cannot clone SHA-256 repositories, and the failure is reproducible and in scope for this repo.

clonerefs runs a bare `git init`, which creates a SHA-1 repository, then fetches into it; git rejects a cross-format transfer with `fatal: mismatched algorithms: client sha1; server sha256`. The reporter supplied a local reproduction (confirmed on git 2.56.1) and a real `clone.Run` record, and three open companion PRs (#1107 config, #1108 gangway, #1109 deck) already cover the other 40-character assumptions. The remaining work is the clonerefs change plus a decision on `BaseRef`-only refs (periodics and `extra_refs`), which carry no SHA to inspect.

## What the issue reports

- GitHub began offering SHA-256 repositories in public preview on 2026-12-03; clonerefs cannot clone them because it initializes a SHA-1 repo and the fetch then fails.
- A job cannot work around this with `GIT_DEFAULT_HASH`, because decoration forwards only encoded clonerefs options in that container's environment.
- Three other spots assume 40-character SHAs: Tide's context-description parser (`pkg/config`), gangway pull validation, and deck PR history.
- The author has a prototype with tests and offers one PR per component, and asks whether clonerefs should use a length check or an explicit object-format field, and whether to pin `--object-format=sha1`.
- The failure was reproduced offline with the supplied script and against a GitHub SHA-256 repository using the clonerefs image.

## Findings

### [reproducibility] SHA-256 clone failure reproduces on git 2.56.1
- detail: A plain-init SHA-1 repo fetching from a SHA-256 server fails with `fatal: mismatched algorithms: client sha1; server sha256` (exit 128). `git ls-remote` against the same server prints 64-character OIDs.
- evidence: issue's offline script, re-run locally with git 2.56.1.

### [reproducibility] clone.Run record shows the same failure
- detail: The reporter's record shows `git init` followed by `git fetch file:///tmp/server.git --tags --prune` failing after nine retries with exit status 128.
- evidence: issue body clone record.

### [cause] clonerefs pins every clone to SHA-1
- detail: `git init` is called without `--object-format`, creating a SHA-1 repository; the later fetch and merge cannot cross object formats.
- evidence: `pkg/pod-utils/clone/clone.go:231`, `:263`, `:284`, `:347`

### [cause] Tide parses only 40-character base SHAs
- detail: `BaseSHAFromContextDescription` returns a SHA only when it has 40 characters, so on SHA-256 repositories Tide treats passing results as missing and the jobs re-run.
- evidence: `pkg/config/config.go:3566-3579`; used at `pkg/tide/tide.go:1125`

### [cause] gangway accepts only 40-character pull SHAs
- detail: `(*Pull).Validate` rejects 64-character SHAs, so job requests for SHA-256 repositories fail with `pull: invalid SHA`.
- evidence: `pkg/gangway/gangway.go:604-611`

### [cause] deck handles only 40-character hashes
- detail: PR history links and sorts only 40-character hashes; 64-character hashes render without a link and sort as unknown. Display only.
- evidence: `cmd/deck/pr_history.go:41`, `:74-77`, `:174`

### [related-code] clonerefs base-ref command sequence
- where: `pkg/pod-utils/clone/clone.go:227-300`
- excerpt: |
    commands = append(commands, g.gitCommand("init"))
    ...
    fetchArgs = append(fetchArgs, g.repositoryURI, "--tags", "--prune")
    commands = append(commands, g.gitFetch(fetchArgs...))
    ...
    fetchArgs = append(fetchArgs, g.repositoryURI, fetchRef)
    commands = append(commands, g.gitFetch(fetchArgs...))

### [related-code] decoration forwards only encoded clonerefs options
- where: `pkg/pod-utils/decorate/podspec.go:476-498`
- excerpt: |
    env, err := cloneEnv(clonerefs.Options{
        CookiePath:              cookiefilePath,
        GitRefs:                 refs,
        GitUserEmail:            clonerefs.DefaultGitUserEmail,
        GitUserName:             clonerefs.DefaultGitUserName,
        ...
    })
    container := coreapi.Container{
        Name:  cloneRefsName,
        ...
        Env:   env,
    }

### [related-code] refs carry BaseSHA for presubmit/postsubmit, not for extra_refs
- where: `pkg/pjutil/pjutil.go:128-147`, `pkg/plugins/trigger/push.go:51-60`, `pkg/config/jobs.go:709`
- excerpt: |
    return prowapi.Refs{
        Org:      org,
        Repo:     repo,
        BaseRef:  pr.Base.Ref,
        BaseSHA:  baseSHA,
        ...
    }
    ...
    ExtraRefs []prowapi.Refs `json:"extra_refs,omitempty"`

### [related-pr] config: accept SHA-256 base SHAs
- ref: kubernetes-sigs/prow#1107
- relevance: Widens the length check to 40 or 64 characters and adds round-trip tests; open and mergeable.

### [related-pr] gangway: accept SHA-256 pull SHAs
- ref: kubernetes-sigs/prow#1108
- relevance: Widens `Pull.Validate` to 40 or 64 hex characters and adds `TestPullValidate`; open and mergeable.

### [related-pr] deck: handle SHA-256 hashes in PR history
- ref: kubernetes-sigs/prow#1109
- relevance: Widens `pullCommitRe` and the length checks and adds tests; open and mergeable.

## Checked

- Swept the repo for other 40-character assumptions (`{40}`, `len == 40`, `!= 40`, `[:40]`): only `pkg/config/config.go:3569/3571`, `pkg/gangway/gangway.go:606`, and `cmd/deck/pr_history.go:41/74/77/174`. `pkg/plugins/dco/dco.go` truncates to 7 characters and is length-agnostic.
- Confirmed presubmit (`pkg/pjutil/pjutil.go:128`) and postsubmit (`pkg/plugins/trigger/push.go:51`) refs carry `BaseSHA`, so a length heuristic covers those paths.
- Confirmed periodics/`extra_refs` are typically `BaseRef`-only (`pkg/config/jobs.go:709`; `PeriodicSpec` sets no primary `Refs`), the gap a length heuristic leaves open.
- git 2.56.1 behavior: `git init --object-format=sha1` is accepted; `git ls-remote --object-format` is not a real option; `git clone --bare` auto-detects a SHA-256 remote; `GIT_DEFAULT_HASH` is honored.
- Similar-issue searches (`sha256 clonerefs`, `clonerefs clone`, `object-format`): no duplicates. #872 (moved tag) and #1043 (blobless PR merge) are unrelated.
- Timeline cross-references: only #1107, #1108, #1109.

## Next steps

- Reply to the author accepting the direction and answering the two design questions below.
- Review and land #1107, #1108, #1109 — each is small, additive, test-covered, and independent of clonerefs.
- Ask for the clonerefs PR using the length heuristic plus an explicit `--object-format=sha1` default, with `TestCommandsForRefs` cases for 40- and 64-character SHAs.
- Prefer a `git ls-remote` auto-detect follow-up over adding a `Refs.ObjectFormat` field for periodics/`extra_refs`.
- Consider a shared 40/64-character helper to avoid duplicating the length checks across `pkg/config`, `pkg/gangway`, and `cmd/deck`.

## Advice

Advised 2026-12-05T23:36:03Z (based on triage 2026-12-05T22:02:47Z). Live check: issue still OPEN with only `kind/feature`, no new comments since triage; #1107/#1108/#1109 still open and mergeable, and #1109 is already APPROVED.

1. **Merge the approved deck PR.** #1109 has `reviewDecision: APPROVED` and is mergeable, so it can land without further review; it is display-only and independent of clonerefs.
   ```
   gh pr merge 1109 --repo kubernetes-sigs/prow --squash
   ```
   (Use the repo's configured merge method if it is not squash.)

2. **Review the other two companion PRs.** #1107 (config) and #1108 (gangway) are mergeable but have no review yet; each is small, additive, and test-covered, and neither depends on clonerefs.
   ```
   gh pr review 1107 --repo kubernetes-sigs/prow --approve
   gh pr review 1108 --repo kubernetes-sigs/prow --approve
   ```

3. **Apply triage and area labels.** Adds the accepted state and routes the clonerefs, Tide, gangway, and deck parts. `priority/backlog` is optional while SHA-256 is a GitHub preview and Git 3.0 is future.
   ```
   gh issue edit 1106 --repo kubernetes-sigs/prow \
     --add-label "triage/accepted,area/podutils/clonerefs,area/tide,area/gangway,area/deck"
   ```

4. **Answer the two design questions and ask for the clonerefs PR.** This is the remaining work; the author offered to send it once the approach is confirmed.
   ```
   gh issue comment 1106 --repo kubernetes-sigs/prow --body-file - <<'EOF'
   > *This was generated by AI during triage.*

   Thanks for the detailed report and reproducer — the clonerefs failure and the three companion PRs all look right.

   For the clonerefs part:

   1. Keep the length check for the initial PR (64-hex `BaseSHA`/pull `SHA` -> `--object-format=sha256`) and leave `BaseRef`-only refs (periodics, `extra_refs`) unsupported for now. I'd prefer a follow-up that detects the format with `git ls-remote` over adding an `ObjectFormat` field to `Refs`, since that covers those refs without a new config/API surface.
   2. Yes, pass `--object-format=sha1` explicitly for the 40-char/no-SHA default, so a future Git default change does not break SHA-1 clones. Please note the minimum git version this relies on (`--object-format` is 2.29+).

   Could you send the clonerefs PR with `TestCommandsForRefs` cases for 40- and 64-character SHAs, and ideally an end-to-end clone against a local SHA-256 repo?

   Also: is SHA-256 support something you want in scope now, or should it wait for GitHub GA / Git 3.0?
   EOF
   ```

5. **Optional: assign the author** once they confirm they are taking the clonerefs PR.
   ```
   gh issue edit 1106 --repo kubernetes-sigs/prow --add-assignee thc1006
   ```

## Open questions

- For clonerefs, do you want to keep the length check and leave `BaseRef`-only refs (periodics and `extra_refs`) unsupported for now, or cover them? I'd prefer `git ls-remote` detection over a new `Refs` field.
- Should clonerefs pin `--object-format=sha1` for 40-character/no-SHA refs to guard against Git 3.0 changing the default? If so, what minimum git version does Prow guarantee for clonerefs utility images?
- Is SHA-256 support in scope now, or should it wait for GitHub GA / Git 3.0?
