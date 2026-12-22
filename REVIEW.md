---
pr: kubernetes-sigs/prow#1144
title: "feat(peribolos): manage pull request creation caps"
head_sha: 7fdef10455afcff72cc10904d0597e1131beadd4
base: main
reviewed_at: 2026-12-22T14:42:08Z
verdict: request-changes
gate:
  decision: hold
  gated_at: 2026-12-22T15:05:27Z
  gated_head_sha: 7fdef10455afcff72cc10904d0597e1131beadd4
  reviewed_head_sha: 7fdef10455afcff72cc10904d0597e1131beadd4
---

# Review

## Gate

**Hold.**

On reviewed head `7fdef10455afcff72cc10904d0597e1131beadd4`, a single repository 404 still makes the dump omit later enabled caps. Fix that behavior and explicitly disposition the report attribution and Go interface compatibility changes before merging. The archival case is non-blocking because archived repositories cannot accept new pull requests.

### Findings disposition

- **Non-blocking · REVIEW.md · `cmd/peribolos/main.go:1701-1729`.** If cap reconciliation fails and archival succeeds, the next run skips the archived repository. The cap has no effect while the repository is archived. If someone later unarchives it, a reconciliation run can repair the cap.
- **Should fix before merge · REVIEW.md · `cmd/peribolos/main.go:561-573`.** A single repository 404 still suppresses cap lookups for later repositories. Continue after a repository-local failure and test that later enabled caps survive both 404 and 405. The 405 path already continues.
- **Should fix before merge · REVIEW.md · `cmd/peribolos/main.go:1729-1737`.** A successful cap change followed by a failed rename still reports the desired name. Record the existing name when GitHub rejects the rename.

### Independent merge risk

- **Go source compatibility · `pkg/github/client.go:69-70`, `:226-227`, `:291-297`.** Adding methods to the exported organization and repository client interfaces also expands `github.Client`. Downstream custom clients and mocks that implement those interfaces themselves must add the methods to compile. This applies at build time, independent of Peribolos config. Preserve the existing method sets or explicitly document the breaking change and migration.
- **Existing dump workflows · `cmd/peribolos/main.go:334-338`, `:561-573`.** Existing `--dump` runs gain cap requests and can emit new config blocks even when the operator has never configured cap management in Peribolos. Dump jobs on large orgs incur extra API calls and may see permission or support warnings. Apply operations still require a cap block and the corresponding fix flag. The CLI docs describe the new output fields.
- **New cap configurations · `cmd/peribolos/main.go:1247-1249`, `:1468-1470`, `:1714-1729`.** First-time reconciliation and private-to-public transitions still depend on live endpoint behavior. Verify unset-cap reads, visibility transitions, and whether repo reads return inherited org caps before relying on dumped caps as desired config. This risk applies to the new cap settings and to dump-and-apply workflows.

## Verdict

Request changes.

A failed cap operation can be followed by successful archival, which prevents retrying the requested cap. The dump also stops reading all repository caps after one repository returns 404, and a partial update can report the change under a repository name that GitHub rejected.

## What this PR does

- Adds optional organization and repository cap settings to Peribolos configuration.
- Reconciles caps through GitHub's interaction-limit endpoints under the existing org and repo fix flags.
- Adds enabled caps to dumped configs and successful cap changes to the JSON report.

## Findings

### [blocking] Defer archival until cap reconciliation succeeds

- where: `cmd/peribolos/main.go:1714-1729`
- concern: With `archived: true` and `--allow-repo-archival`, a failed cap GET or PATCH still allows the subsequent repository update to archive the repo. Retrying the same config skips the archived repo at lines 1701–1704 and can succeed with the cap still unapplied. Defer the archival field until the cap step succeeds.
- excerpt: |
    } else if capChanged, err := configureRepoPullRequestCreationCap(client, orgName, existing.Name, wantRepo.PullRequestCreationCap, isNew); err != nil {
        repoLogger.WithError(err).Error("failed to configure pull request creation cap")
        allErrors = append(allErrors, err)
    } else if capChanged {
        changed = append(changed, pullRequestCreationCapField)
    }
    delta := newRepoUpdateRequest(*existing, wantName, wantRepo)

### [should-fix] Continue dumping other repos after a repository-scoped 404

- where: `cmd/peribolos/main.go:561-568`
- concern: GitHub documents 404 as “Resource not found” for this repo-scoped endpoint. A repo removed between the metadata and cap reads can return 404, causing `--dump` to skip every later repo's enabled cap. Continue to the next repo and address retry overhead in the client if needed. [GitHub REST API](https://docs.github.com/en/rest/interactions/repos?apiVersion=2022-11-28#get-pull-request-creation-cap-for-a-repository)
- excerpt: |
    case github.IsNotFound(err):
        // The API is likely unavailable, and the client retries every 404
        // with backoff, so do not pay for that on each remaining repo.
        logrus.WithError(err).Warnf("Pull request creation cap not found for %s/%s; omitting caps for it and all remaining repos from dump", orgName, repo.Name)
        dumpRepoCaps = false

### [should-fix] Report a cap update under the repository name GitHub kept

- where: `cmd/peribolos/main.go:1729-1737`
- concern: When the repo is matched via `previously`, the cap PATCH uses `existing.Name`. If the cap succeeds and the subsequent rename fails, the report records the applied cap under `wantName`, which may name a nonexistent repository. Use the existing name until the rename succeeds.
- excerpt: |
    if len(changed) > 0 {
        report.record(change{Kind: kindRepo, Org: orgName, Target: wantName, Action: actionUpdate, ChangedFields: changed})
    }

## Checked

- Standards review found no documented violations in the changed code. The PR description served as the spec.
- Confirmed that the GitHub REST API version used by Prow defines both GET and PATCH endpoints, their response status and fields, and the limits used for validation. [GitHub OpenAPI description](https://github.com/github/rest-api-description/blob/main/descriptions/api.github.com/api.github.com.2022-11-28.json)
- The existing unit suites passed with `go test ./pkg/github ./pkg/config/org ./cmd/peribolos`. `git diff --check 2682b4527` passed.

## Open questions

- What does a live test org return for an unset cap, a private repository, and a public repo governed by its org cap? Those cases determine first-time reconciliation, private-to-public ordering, and whether a dump would recreate inherited settings as local overrides.
- Can GitHub store explicitly configured `max_open_pull_requests` and `include_drafts` while a cap is disabled? At `cmd/peribolos/main.go:1204-1208`, Peribolos skips those fields when the current and desired caps are already disabled. The PR describes only omitted fields as preserving current values.
