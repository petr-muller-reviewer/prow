---
pr: kubernetes-sigs/prow#1093
title: "peribolos: support unarchiving repositories via --allow-repo-unarchival"
head_sha: c0c8531c460c6359d60bc0a285f09a6cda638787
base: main
reviewed_at: 2026-12-03T23:27:56Z
verdict: request-changes
---

# Review

## Verdict

The unarchival logic itself is correct and well tested; the branch cannot merge as-is and needs a non-trivial rebase, plus two design points should be settled first.

`configureRepos` now returns the set of repos that remain archived and threads it into collaborator/team-repo reconciliation, which is the right fix for the "archived repos are read-only" 403s, and the `archived:false` premise is correct (the old guard was stale). But the PR is based on 6f9f58136 while current upstream `main` is 6e2a91d07, and #1008 ("add end-of-run change report") threaded a `report *changeReport` parameter through `configureOrg`, `configureRepos`, `configureCollaborators`, `configureTeamRepos`, and friends and changed `configureRepos` to return only `error`. This PR rewrites exactly those signatures, so it is `DIRTY` and the rebase will require real re-integration, not just conflict resolution. That, plus the failure-semantics inconsistency below, is why this is request-changes rather than approve.

## What this PR does

- Adds `--allow-repo-unarchival`, mirroring `--allow-repo-archival`, and drops the stale "asked to unarchive an archived repo, unsupported by GH API" guard from `sanitizeRepoDelta`.
- Treats an archived repo as read-only during repo config: keeps it untouched when the config keeps/omits `archived`, warns and skips when unarchival is requested without the flag, and lets an allowed unarchival flow through the normal delta (so `archived:false` plus other drift go in one `UpdateRepo` call).
- Returns the resulting set of archived repos from `configureRepos`, seeds it from `GetRepos` when `--fix-repos` is off but permission reconciliation is on, and uses it to skip collaborator and team-repo writes against archived repos.
- Adds `TestConfigureOrgArchivedRepoPermissions` covering unarchival skipped/allowed, permission-only reconciliation, and archiving in the same run, and reworks the fake repo client to model the unarchive exception to the read-only rule.

## Findings

### [blocking] Behind main; rebase must re-integrate with the new change report

- where: `cmd/peribolos/main.go:1214-1268`
- concern: Upstream #1008 added `report *changeReport` to the exact functions and call chain this PR edits, and `configureRepos` there returns only `error`; this PR changes it to `(sets.Set[string], error)`. The rebase must re-apply the skip/unarchive logic on top of the report plumbing and keep unarchivals visible in the report — `changedRepoFields` uses reflection over the delta's pointer fields, so it will report `archived` only if `sanitizeRepoDelta` still leaves `Archived=false` intact (which this PR does), and skipped archived repos must not emit spurious report entries. Verify this deliberately rather than treating the rebase as mechanical.
- excerpt: |
    // this PR (head c0c8531c4)
    func configureRepos(opt options, client repoClient, orgName string, orgConfig org.Config) (sets.Set[string], error) {
        ...
        if existing.Archived {
            switch {
            case wantRepo.Archived == nil || *wantRepo.Archived:
                archived.Insert(currentName, strings.ToLower(wantName))
                repoLogger.Infof("repo %q is archived, skipping changes", wantName)
                continue
            case !opt.allowRepoUnarchival:
                archived.Insert(currentName, strings.ToLower(wantName))
                repoLogger.Warnf("repo %q is archived and config requests unarchival, but this is not allowed by default (see --allow-repo-unarchival); skipping", wantName)
                continue
            }
            repoLogger.Infof("repo %q is archived, unarchiving", wantName)
        }
    // upstream/main (post-#1008): func configureRepos(..., report *changeReport) error

### [should-fix] Unarchival is non-fatal when disallowed, unlike sibling gates

- where: `cmd/peribolos/main.go:1479-1483`
- concern: `--allow-repo-archival` and `--allow-repo-publish` turn a disallowed config change into a returned error, so the run exits non-zero. This PR instead warns and skips a requested unarchival, so the run exits 0 while the repo does not match config. The PR description calls this out as intended, but it is an inconsistency an operator can easily miss; either make it fatal to match the siblings, or make the "exits 0 but left archived" behavior explicit in the flag help so it is not a silent divergence.
- excerpt: |
    case !opt.allowRepoUnarchival:
        archived.Insert(currentName, strings.ToLower(wantName))
        repoLogger.Warnf("repo %q is archived and config requests unarchival, but this is not allowed by default (see --allow-repo-unarchival); skipping", wantName)
        continue

### [nit] Real drift on an archived repo is logged only at Info

- where: `cmd/peribolos/main.go:1474-1477`
- concern: When a config omits `archived` (or keeps it) but has other drift against a repo that is archived on GitHub, the skip is logged at Info as "repo ... is archived, skipping changes" even though the config is not being satisfied. A Warn here (only when `delta.Defined()` would have been true) would make the unapplied drift noticeable; the always-Info path also fires for no-op repos.
- excerpt: |
    case wantRepo.Archived == nil || *wantRepo.Archived:
        archived.Insert(currentName, strings.ToLower(wantName))
        repoLogger.Infof("repo %q is archived, skipping changes", wantName)
        continue

### [question] Has `archived:false` plus other fields been verified against the real API?

- where: `cmd/peribolos/main.go:1483-1490`
- concern: The change relies on GitHub applying `archived:false` and other changed fields in one PATCH; the fake client encodes that assumption, so the unit tests cannot catch it being wrong. The OpenAPI description confirms `archived:false` unarchives, so the main premise is solid, but the "same request also applies other fields" part is worth a one-line note (or a manual test) in the commit/PR so it is not re-litigated.
- excerpt: |
    // Unarchival requested and allowed: fall through to the normal update
    // path. The computed delta carries archived:false alongside any other
    // drift, and GitHub applies them together in a single request.
    repoLogger.Infof("repo %q is archived, unarchiving", wantName)

## Checked

- `archivedRepos` is seeded from `GetRepos` when `--fix-repos` is off but `--fix-collaborators`/`--fix-team-repos` is on (`main.go:1219-1229`), and all names are lowercased consistently at insertion and lookup, so case-insensitive matching holds.
- Unmanaged archived repos are covered too: the set is seeded from every `GetRepos` entry, so a team that still lists an archived repo not present in config gets its removal skipped (`main.go:1816`).
- Ordering is right: repos are reconciled (and unarchived) before collaborators and team repos, and a successful unarchival does `archived.Delete(currentName)`, so permission writes proceed against the now-mutable repo.
- Removing the unarchival guard from `sanitizeRepoDelta` is safe today: it has a single caller (`configureRepos`), and `archived:false` can only arise there when `existing.Archived` is true and the gate fell through. A non-archived repo yields a nil `Archived` delta via `setIfChanged`.
- `RepoUpdateRequest.Archived` is `*bool` with `json:"archived,omitempty"`; a non-nil pointer to `false` is serialized and sent by `client.UpdateRepo`, so the PATCH really carries `archived:false`.
- Confirmed against the official GitHub REST OpenAPI description that `archived=false` unarchives a previously archived repository, so the removed "unsupported by GH API" guard is genuinely stale.
- `go test ./cmd/peribolos/...` passes (including the new subtests), and `gofmt -l` and `go vet ./cmd/peribolos/` are clean.

## Open questions

- Is the warn-and-skip semantics for `--allow-repo-unarchival` deliberate even though `--allow-repo-archival`/`--allow-repo-publish` fail the run? If so, could the flag help text say the run still succeeds?
- Was `archived:false` combined with other field updates exercised against the real GitHub API, or only reasoned about? A short note would let future readers trust the single-request path.
