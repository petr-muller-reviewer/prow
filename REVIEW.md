---
pr: kubernetes-sigs/prow#1144
title: "feat(peribolos): manage pull request creation caps"
head_sha: 43d10541ce4dc5edb3ed54bc459b3eebd028dde3
base: main
reviewed_at: 2026-12-22T16:33:40Z
verdict: request-changes
gate:
  decision: merge
  gated_at: 2026-12-22T16:36:48Z
  gated_head_sha: 43d10541ce4dc5edb3ed54bc459b3eebd028dde3
  reviewed_head_sha: 43d10541ce4dc5edb3ed54bc459b3eebd028dde3
refresh_log:
  - old_sha: 7fdef10455afcff72cc10904d0597e1131beadd4
    new_sha: 43d10541ce4dc5edb3ed54bc459b3eebd028dde3
    summary: "Resolved repository 404 handling and flagged the dump-wide retry override."
---

# Review

## Gate

**Merge.**

At `43d10541c`, the repository cap scan continues after a 404, addressing @petr-muller's review comment. The dump retry behavior and report attribution are acceptable follow-ups. [Review thread](https://github.com/kubernetes-sigs/prow/pull/1144#discussion_r5019397718)

### Findings disposition

- **Follow-up · REVIEW.md · `cmd/peribolos/main.go:181`.** The dump overrides configured 404 retries. A repository metadata 404 makes the read-only command fail visibly, and an operator can rerun the dump.
- **Follow-up · REVIEW.md · `cmd/peribolos/main.go:1731`.** A successful cap update followed by a failed rename can appear under the requested name in the report. The command logs and returns the rename failure. Scope is limited to report attribution during that partial failure.

### Independent merge risk

- **Go source compatibility · `pkg/github/client.go:69`, `:226`, `:291`.** The new methods require downstream custom client implementations and mocks to change when they rebuild. Prow documents these Go packages as intended for Prow itself and makes no backward compatibility commitment, so the interface expansion can ship under that policy. [Prow library policy](https://docs.prow.k8s.io/docs/overview/)
- **Existing dump workflows · `cmd/peribolos/main.go:336`, `:562`.** Existing dumps make one additional cap request for the org and each unarchived repo. Cap read failures produce warnings and omit that cap. The CLI docs cover the new output. Applying cap changes still requires the cap configuration and the corresponding fix flag.
- **New cap workflows · `cmd/peribolos/main.go:1241`, `:1461`.** Live API behavior for unset caps, private-to-public transitions, and inherited repo caps remains unverified. This affects cap management and workflows that apply cap fields from a dump.

## Verdict

Request changes.

The dump now continues after a repository cap lookup fails. The fix also overrides the configured 404 retry limit for every dump request, including repository metadata reads that can abort the dump. A successful cap update followed by a failed rename can still be reported under the desired repository name.

## What this PR does

- Adds optional organization and repository cap settings to Peribolos configuration.
- Reconciles caps through GitHub's interaction-limit endpoints under the existing org and repo fix flags.
- Adds enabled caps to dumped configs and successful cap changes to the JSON report.

Since previous review:

- `43d10541c` removes the early exit after one repository cap lookup returns 404 and updates the regression test to expect later enabled caps. GitHub apply operations retain their configured retries.
- On Dec 22 at 15:09 UTC, @petr-muller cc'd @hoxhaeris. At 15:17–15:19 UTC, @petr-muller raised the incomplete dump and otherwise gave an LGTM. [Comment](https://github.com/kubernetes-sigs/prow/pull/1144#issuecomment-7956105691) · [Review](https://github.com/kubernetes-sigs/prow/pull/1144#pullrequestreview-6462800922)
- At 16:02 UTC, @cblecker confirmed that the change removes the skip and disables retries during dump. [Author reply](https://github.com/kubernetes-sigs/prow/pull/1144#discussion_r5020035597)

## Findings

### [should-fix] Preserve configured 404 retries for existing dump requests

- where: `cmd/peribolos/main.go:179-182`
- concern: `SetMax404Retries(0)` overrides `--github-client.max-404-retries` for every request during `--dump`. A transient 404 from an existing repository metadata lookup now aborts the dump at lines 529–531, even when the caller configured retries. Scope the override to the cap reads.
- excerpt: |
    if o.dump != "" {
        // A dump only reads existing state, so a 404 is not worth retrying.
        githubClient.SetMax404Retries(0)
        ret, err := dumpOrgConfig(githubClient, o.dump, o.ignoreSecretTeams, o.ignoreEnterpriseTeams, o.github.AppID)

### [should-fix] Report a cap update under the repository name GitHub kept

- where: `cmd/peribolos/main.go:1723-1731`
- concern: When the repo is matched via `previously`, the cap PATCH uses `existing.Name`. If the cap succeeds and the subsequent rename fails, the report records the applied cap under `wantName`, which may name a nonexistent repository. Use the existing name until the rename succeeds.
- excerpt: |
    if len(changed) > 0 {
        report.record(change{Kind: kindRepo, Org: orgName, Target: wantName, Action: actionUpdate, ChangedFields: changed})
    }

### [nit] Defer archival until cap reconciliation succeeds

- where: `cmd/peribolos/main.go:1708-1723`
- concern: With `archived: true` and `--allow-repo-archival`, a failed cap GET or PATCH still allows the subsequent repository update to archive the repo. Archived repositories cannot accept new pull requests. The missed cap matters if someone later unarchives the repository, at which point reconciliation can repair it.
- excerpt: |
    } else if capChanged, err := configureRepoPullRequestCreationCap(client, orgName, existing.Name, wantRepo.PullRequestCreationCap, isNew); err != nil {
        repoLogger.WithError(err).Error("failed to configure pull request creation cap")
        allErrors = append(allErrors, err)
    } else if capChanged {
        changed = append(changed, pullRequestCreationCapField)
    }
    delta := newRepoUpdateRequest(*existing, wantName, wantRepo)

## Resolved

### [should-fix] Continue dumping other repos after a repository-scoped 404

- where: `cmd/peribolos/main.go:561-568`
- concern: GitHub documents 404 as “Resource not found” for this repo-scoped endpoint. A repo removed between the metadata and cap reads can return 404, causing `--dump` to skip every later repo's enabled cap. Continue to the next repo and address retry overhead in the client if needed. [GitHub REST API](https://docs.github.com/en/rest/interactions/repos?apiVersion=2022-11-28#get-pull-request-creation-cap-for-a-repository)
- excerpt: |
    case github.IsNotFound(err):
        // The API is likely unavailable, and the client retries every 404
        // with backoff, so do not pay for that on each remaining repo.
        logrus.WithError(err).Warnf("Pull request creation cap not found for %s/%s; omitting caps for it and all remaining repos from dump", orgName, repo.Name)
        dumpRepoCaps = false
- Resolution: `43d10541c` logs the cap lookup failure for the affected repository and continues. The updated test covers a 404 on the first repository followed by a repository with an enabled cap. [Commit](https://github.com/kubernetes-sigs/prow/commit/43d10541ce4dc5edb3ed54bc459b3eebd028dde3)

## Checked

- Standards review found no documented violations in the changed code. The PR description served as the spec.
- Confirmed that the GitHub REST API version used by Prow defines both GET and PATCH endpoints, their response status and fields, and the limits used for validation. [GitHub OpenAPI description](https://github.com/github/rest-api-description/blob/main/descriptions/api.github.com/api.github.com.2022-11-28.json)
- The refresh verified the 404 regression test expectation in the diff and passed `git diff --check` for the new commit.
- On the original reviewed head, the unit suites passed with `go test ./pkg/github ./pkg/config/org ./cmd/peribolos`. `git diff --check 2682b4527` passed.

## Open questions

- What does a live test org return for an unset cap, a private repository, and a public repo governed by its org cap? Those cases determine first-time reconciliation, private-to-public ordering, and whether a dump would recreate inherited settings as local overrides.
- Can GitHub store explicitly configured `max_open_pull_requests` and `include_drafts` while a cap is disabled? At `cmd/peribolos/main.go:1198-1202`, Peribolos skips those fields when the current and desired caps are already disabled. The PR describes only omitted fields as preserving current values.

## Followups

0 accepted, 4 skipped.
