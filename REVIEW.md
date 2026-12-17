---
pr: kubernetes-sigs/prow#1037
title: "peribolos: support org-level repo defaults"
head_sha: 57a068056a9d848d80c24668e1d4338c40cbbba8
base: main
reviewed_at: 2026-12-15T22:59:58Z
verdict: request-changes
refresh_log:
  - at: 2026-12-15T22:59:58Z
    old_sha: 2930af9fa960fe74d13efd67837b3191f9abedc7
    new_sha: 57a068056a9d848d80c24668e1d4338c40cbbba8
    summary: "Rebase onto b8e11f064 (upstream change-report feature); the PR's own diff is unchanged at 8 files, +1248/-101. No finding addressed; the blocking message-only squash issue remains."
gate:
  decision: do-not-merge
  gated_at: 2026-12-15T23:14:59Z
  gated_head_sha: 57a068056a9d848d80c24668e1d4338c40cbbba8
  reviewed_head_sha: 57a068056a9d848d80c24668e1d4338c40cbbba8
---

# Review

## Gate

**Verdict: do-not-merge** at `57a068056a9d848d80c24668e1d4338c40cbbba8`.

The one blocking finding from the review is unchanged: when only the squash message changes, `newRepoUpdateRequest` (`cmd/peribolos/main.go:1469-1470`) and `newRepoCreateRequest` (`:1378-1379`) still send `squash_merge_commit_message` with no `squash_merge_commit_title`, while GitHub's OpenAPI description for `PATCH /repos/{owner}/{repo}`, `POST /orgs/{org}/repos` and `POST /user/repos` marks the title "Required when using `squash_merge_commit_message`". The author's own 2026-11-03 comment says they confirmed the docs require a title when setting the message, and the title backfill that satisfied this was removed on 2026-11-05 in favour of pair validation only. The PR's content has not changed since the review (the 2026-12-15 update was a rebase); nothing addresses this.

### Findings disposition

- **Not addressed — message-only squash payload**, from `REVIEW.md` (blocking) and independently flagged during the maintainer review by the Code Quality and Deployment Risk reviewers. Current code still omits the title (`main.go:1469-1470`, `:1378-1379`); `repos_test.go:569-592` still asserts the title-less payload. Blocks merge: either send the effective title with the message (current title on update, `COMMIT_OR_PR_TITLE` on create) or reject message-without-title locally, and update the tests.
- **Not addressed — `WithDefaults` field-list drift**, from `REVIEW.md` (should-fix). The hand-written list at `pkg/config/org/org.go:146-178` is still the only inheritance path. Hardening rather than a merge gate on its own; a reflect-based parity test would close it.
- **Addressed — reviewer feedback**, from @cblecker: Go 1.26.4 retained, nested `RepoSettings` literals, unrelated Jira/rifle/lint/module changes dropped, archived and squash-pair behaviour accepted on 2026-11-05. No open reviewer ask remains; there has been no review activity since.

### Independent merge risk

- **Go source API:** `pkg/config/org/org.go:63-64` embeds `RepoSettings`, so Go 1.26 importers using keyed `org.Repo` literals must nest the fields. Source-only; the PR description documents the migration. Release-note this.
- **Existing configuration behaviour:** squash title/message validation now runs for every config (`main.go:1426`), not just those using `repo_defaults`; an invalid effective pair fails that repository and aborts the org's remaining collaborators/teams/roles. Intentional and documented, but operators should audit single-sided squash settings before upgrading.
- **Opt-in rollout:** `repo_defaults` can update every listed repository; null is not an opt-out. Deploy the binary before migrating settings and dry-run with `--fix-repos` (`peribolos.md:124`).
- The rebase pulls in upstream's change-report feature, but the PR's own diff against its base is unchanged; no new API surface, dependencies or config-format change comes from this PR. No repository-specific compatibility skill applied.

### Gating list

- `cmd/peribolos/main.go:1469-1470` / `:1378-1379` — message-only squash requests omit the title GitHub requires (`REVIEW.md` blocking finding; converged with the maintainer-review Code Quality and Deployment Risk findings).

## Verdict

Request changes: the message-only squash path sends a payload GitHub's API description says is invalid. Everything else in the PR is sound.

The feature is well scoped and tested: defaults are opt-in, the flat YAML/JSON format is preserved, archived and unlisted repos are handled, and the docs cover the surprising cases. The `RepoRequest.Defined()` fix is the reason message-only squash changes now reach the API — but `newRepoUpdateRequest` and `newRepoCreateRequest` then omit `squash_merge_commit_title` while sending `squash_merge_commit_message`, and GitHub's published OpenAPI description marks the title "Required when using `squash_merge_commit_message`". That needs to be fixed (send the effective title, or reject locally) before the exact case the PR targets can be trusted.

## What this PR does

- Adds an optional org-level `repo_defaults` block sharing nine repository settings; listed repositories inherit unset values and keep explicit overrides, including `false`.
- Extracts those fields into `org.RepoSettings` and embeds it in `org.Repo`, keeping the YAML/JSON repository format flat and legacy `private` parsing intact; `repo_defaults` uses a separate alias type with strict key checking.
- Applies defaults only to listed repositories on create and update, ignores them for repos archived on GitHub when `archived` is unset, and still manages explicit per-repository settings.
- Makes `RepoRequest.Defined()` recognize the squash title/message, validates the effective squash pair before create/update, and omits squash fields when squash merging will be disabled.
- Documents scope, per-repo overrides, archived-repo behavior, dump limitations and binary-before-config rollout; the final commit keeps Go 1.26.4 and drops the unrelated Jira, rifle, lint and module changes.

Since previous review (`2930af9fa` → `57a068056`):

- The branch was rebased onto `b8e11f06` (current `upstream/main`), pulling in the unrelated peribolos change-report feature; `configureRepos` now takes a `report *changeReport` argument and this PR's tests pass `nil`.
- The PR's own diff against its new base is unchanged at 8 files, +1248/−101, and `git range-diff` shows the same 17 commits with only rebase adaptations. The blocking squash-title finding still applies at `cmd/peribolos/main.go:1469-1470` and `:1378-1379`.
- The rebase exposed a documentation conflict: upstream's `changedRepoFields` comment now contradicts the `Defined()` behaviour this PR adds (new nit below).

## Findings

### [blocking] Message-only squash requests omit the title GitHub requires

- where: `cmd/peribolos/main.go:1469-1470`, `cmd/peribolos/main.go:1378-1379`
- concern: When only the squash message differs, the request contains `squash_merge_commit_message` and no `squash_merge_commit_title`. GitHub's OpenAPI description for `PATCH /repos/{owner}/{repo}`, `POST /orgs/{org}/repos` and `POST /user/repos` says of `squash_merge_commit_title`: "Required when using `squash_merge_commit_message`." The new `Defined()` behaviour is what activates these requests, so the message-only case this PR is meant to fix is the one at risk of a 422. Send the effective current title alongside the message on update (falling back to `COMMIT_OR_PR_TITLE` when the observed title is empty) and `COMMIT_OR_PR_TITLE` on create, or reject a message without a title locally with a clear error. The tests at `cmd/peribolos/repos_test.go:569-592` assert the current title-less payloads and would need updating.
- excerpt: |
    			SquashMergeCommitTitle:   setIfChanged(current.SquashMergeCommitTitle, repo.SquashMergeCommitTitle),
    			SquashMergeCommitMessage: setIfChanged(current.SquashMergeCommitMessage, repo.SquashMergeCommitMessage),

### [should-fix] WithDefaults can silently miss a new RepoSettings field

- where: `pkg/config/org/org.go:146-178`
- concern: `RepoDefaults` is an alias of `RepoSettings` (`org.go:130`), so a field added to `RepoSettings` is automatically accepted by the strict decoder but is not inherited unless someone also edits this hand-written list. That is exactly the silent-misconfiguration class the strict decode is meant to prevent, and neither the compiler nor the current fixtures catch it. A reflect-based parity test, or a merge implementation that cannot drift, would close the gap.
- excerpt: |
    func (r Repo) WithDefaults(defaults *RepoDefaults) Repo {
    	if defaults == nil {
    		return r
    	}
    	if r.AllowSquashMerge == nil {
    		r.AllowSquashMerge = defaults.AllowSquashMerge
    	}

### [nit] Importer migration note lives only in the PR description

- where: `pkg/config/org/org.go:63-64`
- concern: Embedding `RepoSettings` is a source break for external Go consumers using keyed literals with promoted fields. The PR description gives the nested form, but the package doc and site docs do not, so a downstream compile error will not explain itself. Add a sentence on `Repo` showing the nested literal form.
- excerpt: |
    type Repo struct {
    	RepoSettings

### [nit] Archived-repo fallback is implicit

- where: `cmd/peribolos/main.go:1634-1643`
- concern: Reaching back into `orgConfig.Repos` to "un-apply" defaults works but is easy to misread or break in a refactor that resolves defaults earlier. A named helper or a comment carrying the rationale would localize the rule.
- excerpt: |
    				if wantRepo.Archived == nil {
    					wantRepo = orgConfig.Repos[wantName]
    					if orgConfig.RepoDefaults != nil {
    						repoLogger.Infof("repo %q is archived, ignoring repository defaults", wantName)
    					}
    				}

### [nit] Effective squash settings are duplicated between create and update

- where: `cmd/peribolos/main.go:1381-1384`, `cmd/peribolos/main.go:1481-1484`
- concern: The effective `allow_squash_merge` computation and the "drop title/message when disabled" rule exist twice, and the GitHub enum strings exist a third time in validation (`1347-1352`) and a fourth in the create-path defaults (`1473-1474`). A shared helper plus typed constants would keep the branches consistent and make a future API value one edit. Configured squash settings dropped because squash is disabled are also not logged.
- excerpt: |
    	if !allowSquashMerge {
    		repoUpdate.SquashMergeCommitTitle = nil
    		repoUpdate.SquashMergeCommitMessage = nil
    	}

### [nit] repo_defaults decode errors lack the org name

- where: `pkg/config/org/org.go:133-141`
- concern: The error names the block and field but not the org, so a multi-org config still requires grepping to find the offending block. `UnmarshalJSON` also decodes a single JSON value and ignores trailing data.
- excerpt: |
    func (r *RepoDefaults) UnmarshalJSON(data []byte) error {
    	var settings RepoSettings
    	decoder := json.NewDecoder(bytes.NewReader(data))
    	decoder.DisallowUnknownFields()
    	if err := decoder.Decode(&settings); err != nil {
    		return fmt.Errorf("repo_defaults: %w", err)
    	}

### [nit] Upstream change-report comment contradicts the new Defined() behaviour

- where: `cmd/peribolos/main.go:1490-1502`
- concern: The rebase brought in upstream's `changedRepoFields` comment, which states that `Defined()` "does not look at SquashMergeCommitTitle or SquashMergeCommitMessage" and that a squash-only delta is neither applied nor reported. This PR adds both fields to `Defined()` (`pkg/github/types.go:494-495`), so after merge the comment is wrong and will mislead the next reader. Update or drop it in this PR.
- excerpt: |
    // subset of fields and does not look at SquashMergeCommitTitle or
    // SquashMergeCommitMessage, so a delta whose only changes are those two fields is
    // neither applied nor reported. That is a pre-existing gate limitation, not
    // specific to the report.

### [question] Can observed squash values be empty?

- where: `cmd/peribolos/main.go:1430-1438`
- concern: Validation treats the values from the repo lookup as always populated. If a GHES version omits them, or returns them empty when squash merging is disabled, a valid single-sided configuration is rejected locally. Should empty observed values be treated as unknown (skip the unspecified half or substitute GitHub's defaults)?
- excerpt: |
    	title, message := current.SquashMergeCommitTitle, current.SquashMergeCommitMessage
    	if request.SquashMergeCommitTitle != nil {
    		title = *request.SquashMergeCommitTitle
    	}
    	if request.SquashMergeCommitMessage != nil {
    		message = *request.SquashMergeCommitMessage
    	}

## Resolved

Earlier feedback on this PR is addressed at `2930af9fa` and is not re-raised above.

- **Go minimum and unrelated changes** (raised by @cblecker): `go.mod` is back to `go 1.26.4`, literals use the nested `RepoSettings` form, and the Jira, rifle, `embedlit` and module changes are gone from the diff.
- **Archived-repo and squash behavior** (raised by @cblecker): defaults are ignored for archived repos with unset archival while explicit settings still surface the read-only error, and the squash pair is validated on create and update with squash fields omitted when disabled.
- **Strict `repo_defaults` decoding and docs** (raised by @cblecker): a separate alias type rejects unsupported keys, and the docs cover null inheritance, the absence of a per-repo opt-out, dump pruning, archived repos and rollout ordering.

## Checked

- Flat JSON/YAML repository configs still parse unchanged (peribolos uses `sigs.k8s.io/yaml`), including legacy `private`, `null` inheritance and explicit `false` overrides; source configs are not mutated.
- Inheritance covers nil/empty defaults, supported fields, overrides, unlisted repositories and `PruneRepoDefaults` for dumps.
- `repo_defaults` rejects unknown keys, `visibility`, `private`, `archived`, typos and wrong types; per-repository parsing stays permissive.
- Create and update paths apply defaults, skip archived repos appropriately, omit squash fields when squash will be disabled, and `Defined()` now recognizes squash-only changes.
- Deployment: no new dependencies, API calls, permissions or per-request work beyond the existing O(#repos) loop; the feature is inert without `repo_defaults`; rollback leaves applied repo settings in place.
- Verified the OpenAPI wording for `squash_merge_commit_title` on `POST /orgs/{org}/repos`, `PATCH /repos/{owner}/{repo}` and `POST /user/repos`.
- Re-checked the content at `57a068056` after the rebase: the PR's diff against its new base `b8e11f06` is identical to the reviewed diff, and `git range-diff 091a7d73..2930af9fa b8e11f06..57a068056` shows only rebase adaptations (`configureRepos` report parameter, upstream test changes).
- Tests were not independently re-run here; the reviewers ran `go test ./pkg/config/org ./pkg/github ./cmd/peribolos` at `2930af9fa` and reported it passing. No live GitHub write was performed.

## Open questions

- Will GitHub.com (and which GHES versions) actually reject a PATCH/POST that sets only `squash_merge_commit_message`? A check against a scratch repo would settle it.
- Do any supported GHES versions omit `squash_merge_commit_title`/`squash_merge_commit_message` from repo responses?

