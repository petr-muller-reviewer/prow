---
pr: kubernetes-sigs/prow#755
title: "assign: optionally restrict /assign on issues to org members"
head_sha: c7466956c24f8221e16777314c19ac9fb57c4017
base: main
reviewed_at: 2026-12-02T14:56:21Z
verdict: request-changes
gate:
  decision: do-not-merge
  gated_at: 2026-11-30T18:11:29Z
  gated_head_sha: c7466956c24f8221e16777314c19ac9fb57c4017
  reviewed_head_sha: c7466956c24f8221e16777314c19ac9fb57c4017
refresh_log:
  - at: 2026-12-02T14:56:21Z
    old_sha: c7466956c24f8221e16777314c19ac9fb57c4017
    new_sha: c7466956c24f8221e16777314c19ac9fb57c4017
    summary: "No code change at head c7466956. @dims asked whether the PR is ready to land, citing interest in enabling it in kubernetes/kubernetes; no new reviews or inline comments. Findings and gate unchanged."
  - at: 2026-11-30T18:05:08Z
    old_sha: 1ee75d56f07c27eec50c0714aa2b2762bbdbb472
    new_sha: c7466956c24f8221e16777314c19ac9fb57c4017
    summary: "Pure rebase onto main (merge base e62c1412 -> 6dceccd0); PR hunks unchanged apart from rebase context. One author comment, no reviews or inline comments. Findings unchanged."
---

# Review

## Gate

**do-not-merge** — three blocking findings from the local review are unaddressed at the current head, which contains the same PR hunks as the reviewed commit.

The refresh confirmed `c7466956` is a pure rebase of the reviewed `1ee75d56` (only upstream context changed), so none of the gating defects were touched. The feature is opt-in and backward compatible, and @petr-muller's earlier `CHANGES_REQUESTED` concerns are substantively addressed, but a policy-enforcement feature whose malformed config can silently never apply, whose documented opt-out form does not opt out, and which posts two contradictory replies in warn mode should not merge.

Gating list:
- `pkg/plugins/config.go:1685-1690` (REVIEW.md, blocking): `validateAssign()` never validates map keys; `org/repo/extra` or `""` loads successfully but never matches `AssignFor()`.
- `pkg/plugins/config.go:1176-1184` (REVIEW.md, blocking): `AssignFor()` tests map values for non-nil, so a present `org/repo:` key with a nil value falls through to the org restriction instead of opting out.
- `pkg/plugins/assign/assign.go:264-268` (REVIEW.md, blocking): warn mode posts the nudge, then returns `MissingUsers`, and `handle()` posts a second assignment-failure comment.

Findings disposition:
- @petr-muller's `CHANGES_REQUESTED` review (2026-08-12) is addressed at this head: the `restrict` struct, `HasConfigFor()` awareness, org-level/wildcard keys, issue-only gating, and the self-vs-someone documentation are all present. He has not re-reviewed since the 2026-09-30 refactor, so a re-review is advisable but is not the blocker.
- @Prucek's approval (2026-06-26) predates the `restrict` refactor; all his inline threads are addressed. @matthyx's docs/codegen request is satisfied by the regenerated `pkg/plugins/plugin-config-documented.yaml`.
- The local should-fix and nits still stand: a member's assignment depends on the label lookup (`assign.go:275-279`), a failed warning comment is only logged (`assign.go:265-267`), and lookup errors lack context (`assign.go:275-285`).

Merge risk:
- No backward-incompatible API or configuration change: `assign` is a new optional top-level plugins-config key, and without it `AssignFor()` returns `&Assign{}` so `/assign` behaves exactly as before. New exported types and fields are additive.
- Behavioral change is confined to repositories that opt in. Once enabled, `/assign` on issues depends on the bot's org-membership API access; a permission failure aborts assignment (fail-closed) with only a server-side log, and neither the config docs nor the help text call out the required token permission. Worth a deployment note, not a merge blocker on its own.
- `HasConfigFor()` now shards on `assign` keys; this only affects instances using supplemental-config sharding and is the intended behavior.

## Verdict

Request changes.

The opt-in, issue-only policy preserves existing behavior, but three confirmed defects merit changes before merge: malformed scope keys silently never apply, a null repo entry fails to override an org restriction, and warn mode posts a nudge even when GitHub rejects the assignment. Restricted issue assignments also depend on GitHub membership access, so operators should verify the bot's credentials before broad rollout.

## What this PR does

- Adds per-repository, per-organization, and wildcard `assign` configuration with an optional `restrict` block and required `warn` or `block` action.
- Applies the restriction to `/assign` on issues based on the commenter's organization membership; pull requests and `/unassign` remain unrestricted.
- Allows issues with configured exempt labels to bypass the restriction, with case-insensitive label matching.
- Adds configuration validation, supplemental-config merging, scope detection, help text, and tests for the new behavior.

Since previous review:
- The author force-pushed a rebase onto `main` (`1ee75d56` → `c7466956`, merge base `e62c1412` → `6dceccd0`) and asked for another look.
- `git range-diff` over the five PR files shows only rebase context changes (upstream `MilestoneApplier` additions in `pkg/plugins/config.go`); the PR's own hunks are unchanged.
- No new reviews or inline comments; the only activity is the author's rebase comment on 2026-11-29.

Since previous review (2026-12-02):
- No code changes: head remains `c7466956`; no new reviews or inline comments.
- @dims asked on 2026-12-02 whether the PR is ready to land, citing interest in turning the restriction on in `kubernetes/kubernetes`.

## Findings

### [blocking] Validate assign scope keys
- where: `pkg/plugins/config.go:1685-1690`
- concern: |
    `validateAssign()` checks the action but never validates map keys. A key such as `org/repo/extra`, `Kubernetes/Prow`, or `""` loads successfully, yet `AssignFor()` only looks up exact `org/repo`, `org`, and `*` keys, so an intended access restriction silently never applies. This is not only a `checkconfig` gap: `validateAssign()` runs from `Configuration.Validate()` on Prow's normal plugin-config load (`pkg/plugins/plugins.go:358`) as well, so malformed keys are accepted at startup and config reload too. The fix turns the silent no-op into a config load error. Reject invalid keys and test the rejected forms.
- excerpt: |
    func validateAssign(assign map[string]*Assign) error {
        for key, cfg := range assign {
            if cfg == nil || cfg.Restrict == nil {
                continue
            }
            switch cfg.Restrict.Action {

### [blocking] Honor a null repo entry as an override
- where: `pkg/plugins/config.go:1176-1184`
- concern: |
    The documented most-specific entry is supposed to replace an org or wildcard restriction, including an empty repo entry used to opt out. YAML `org/repo:` decodes to a present map key with a nil `*Assign`, but `AssignFor()` tests the value for non-nil and falls through to the org entry, so that repo remains restricted; a null org entry falls through to `*` the same way. Because the null form resolves correctly when there is no inherited restriction, it appears to work until deployed under an org-wide or global policy. The test covers `org/repo: {}` but not the equally natural null form. Check key presence before falling back, or reject null entries explicitly during validation.
- excerpt: |
    if c.Assign[fmt.Sprintf("%s/%s", org, repo)] != nil {
        return c.Assign[fmt.Sprintf("%s/%s", org, repo)]
    }
    if c.Assign[org] != nil {
        return c.Assign[org]
    }

### [blocking] Suppress the warn nudge when assignment fails
- where: `pkg/plugins/assign/assign.go:264-268`
- concern: |
    For a non-member in warn mode, the code posts the nudge before checking the result of `AssignIssue`, so every failure produces misleading output. With `github.MissingUsers` (for example, `/assign @alice @bob` where `bob` is not assignable, or any partial assignment), the nudge is followed by `handle()`'s assignment-failure comment, leaving two contradictory bot replies for one command. With any other error (403, 422 for an unknown login, 5xx, network), `handle()` returns the error without a user-facing response, so the contributor sees only the nudge and can believe they were assigned when nothing was. Block mode is unaffected because it fails before calling `AssignIssue`. Post the nudge only when `assignErr == nil`; on error, let `handle()` post a single response (optionally a warn-specific failure message that also explains the membership restriction), and for partial success name the failed users in one combined comment.
- excerpt: |
    assignErr := gc.AssignIssue(owner, repo, number, logins)
    if err := gc.CreateComment(owner, repo, number, plugins.FormatResponseRaw(e.Body, e.HTMLURL, e.User.Login, warnMessage(org, restrict.ExemptLabels))); err != nil {
        log.WithError(err).Error("failed to post warning comment for /assign by a non-org-member")
    }
    return assignErr

### [should-fix] Let an org member assign when label lookup fails
- where: `pkg/plugins/assign/assign.go:275-285`
- concern: |
    With `exempt_labels` configured, `commenterMayAssign()` fetches labels before checking the commenter. A label API failure therefore stops even a confirmed org member's `/assign`, although member assignments do not depend on an exemption. Check membership on label lookup failure so members can still assign while non-members remain fail-closed.
- excerpt: |
    labels, err := gc.GetIssueLabels(owner, repo, number)
    if err != nil {
        return false, err
    }
    if hasExemptLabel(labels, exemptLabels) {
        return true, nil
    }

### [nit] Report a failed warning-comment post
- where: `pkg/plugins/assign/assign.go:265-268`
- concern: |
    When assignment succeeds but `CreateComment` fails, the handler returns success after logging the failure, so users never receive the configured warning. Surface the comment failure to operators without blindly retrying the already completed assignment.
- excerpt: |
    if err := gc.CreateComment(owner, repo, number, plugins.FormatResponseRaw(e.Body, e.HTMLURL, e.User.Login, warnMessage(org, restrict.ExemptLabels))); err != nil {
        log.WithError(err).Error("failed to post warning comment for /assign by a non-org-member")
    }
    return assignErr

### [nit] Add context to lookup errors
- where: `pkg/plugins/assign/assign.go:275-285`
- concern: |
    Raw label and membership API errors are returned without the issue, org, or lookup operation, making failures harder to diagnose in a multi-repository installation. Wrap them with that context.
- excerpt: |
    if err != nil {
        return false, err
    }
    return gc.IsMember(org, commenter)

## Resolved

### [previously should-fix] HasConfigFor() did not recognize Assign
- resolved by: `HasConfigFor()` now includes `Assign` in its equality baseline and enumerates org, repo, and wildcard keys; `TestHasConfigFor` covers all three scopes.

### [previously should-fix] Restriction fields were flat on Assign
- resolved by: The fields now live under optional `Assign.Restrict`, and `validateAssign()` requires `restrict.action` to be `warn` or `block`.

### [previously question] Restriction scope and membership direction were unclear
- resolved by: The code, config comments, help text, and tests now specify issue-only behavior and check the commenter's membership rather than assignment targets.

### [previously question] Org-level and wildcard lookup lacked direct tests
- resolved by: `TestAssignFor` now exercises org, repo, wildcard, precedence, and an empty `{}` repo override.

## Checked

- Reviewed the five-file PR diff against merge base `e62c14122b7de539fb60236fb8085c0fd1f5dc83` at head `1ee75d56f07c27eec50c0714aa2b2762bbdbb472`.
- Refreshed at `c7466956c24f8221e16777314c19ac9fb57c4017`: `git range-diff` between merge bases `e62c1412` and `6dceccd0` shows no change to the PR's hunks, so all cited `file:line` locations and the three blocking scenarios still stand.
- `newAssignHandler` gates the restriction on `!e.IsPR`; the existing `handle()` uses `gc.UnassignIssue` separately for `/unassign`.
- `commenterMayAssign` bypasses membership checks on exempt labels and propagates label and membership lookup errors.
- `validateAssign` rejects missing or unsupported actions for non-nil `restrict` blocks.
- Supplemental config merging and `HasConfigFor()` include the new `Assign` map.
- Inspected `TestAssignRestrict`, `TestValidateAssign`, `TestAssignFor`, `TestHasConfigFor`, and `TestMergeFrom`; the three blocking scenarios above lack direct coverage. The Code Quality reviewer ran `go test ./pkg/plugins/assign ./pkg/plugins` successfully at this head.
- Existing configurations retain their `/assign` behavior when `restrict` is absent; PR assignments and `/unassign` remain available when it is present.
- GitHub's [organization membership endpoint](https://docs.github.com/en/rest/orgs/members?apiVersion=2022-11-28#check-organization-membership-for-a-user) documents `Members: read` for fine-grained tokens and a `302` response when the requester is not an org member; the Prow client converts that `302` to an error.

## Open questions

- Should an empty repo override written as `org/repo:` disable the inherited restriction, like `org/repo: {}`?
- In warn mode, should a failed assignment produce only the existing GitHub failure response?
- Can the deployment bot read private org membership in each org that will enable this restriction, and will the rollout start with one repository before org-wide or wildcard scope?
