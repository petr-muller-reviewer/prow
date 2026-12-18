---
pr: kubernetes-sigs/prow#1139
title: "approve: do not let filter-scoped approvers approve subdirectories"
head_sha: 95813493aaaa5f4f74878e79f1e01f6966e59d06
base: main
reviewed_at: 2026-12-18T19:20:00Z
verdict: approve
---

# Review

## Verdict

Approve — the new pruning predicate is sound and closes the reported self-approval hole; the remaining items are test hardening and small cleanups.

`removeSubdirs` now drops a subdirectory only if, for every changed file in it, some changed file of the closest retained ancestor has an approver set that is a subset of the subdirectory file's approver set. Since `UnapprovedFiles` marks an OWNERS file unapproved if any file mapped to it is unapproved, the witness parent file must have been approved by someone in its approver set, and that someone is also an approver of the subdirectory file, so the subdirectory file is approved too. With a `SimpleConfig` OWNERS (no filters) a subdirectory file's union of ancestor layers is a superset of any parent file's, so pruning is unchanged. With a `FullConfig` root (`filters:`), a filter can add an approver for a root file that does not match subdirectory paths, which is exactly the bypass being fixed. The check fails closed on missing or misaligned information.

## What this PR does

- Records the changed PR files per owning OWNERS directory in `GetOwnersSet` and passes that map to `removeSubdirs`.
- Replaces the unconditional "delete any subdirectory that has an ancestor in the set" with a coverage check (`Approvers(parentFile) ⊆ Approvers(subdirFile)`) that keeps the subdirectory when a filter-scoped approver could not approve it.
- Keeps a subdirectory when no files were recorded for it or its ancestor (defensive; production always populates both together).
- Memoizes `GetOwnersSet` in a shared `*ownersSetCache` (`sync.Once`), returning a clone per call, because evaluation now performs extra `Approvers` lookups.
- Adds tests for the filter bypass, unanchored filters, closest-retained-parent selection, missing `dirFiles`, and cache mutation isolation.

## Findings

### [should-fix] Filter semantics are pinned only through the `FakeRepo` shortcut
- where: `pkg/plugins/approve/approvers/owners_test.go:342-345`
- concern: The new cases encode filter effect as a per-file approver key in `FakeRepo`, which assumes exactly the property under test: that `repoowners` can give a parent file a filter approver that a subdirectory file does not get. The real behavior comes from `entriesForFile` matching regexes against the path relative to each OWNERS directory, and from a root `filters:` file being a `FullConfig` (which cannot also carry top-level `approvers:`). A regression there would silently reintroduce over-approval while all these tests stay green. I verified the real parse by hand (root `filters: {".*": kueue-approvers, "^Makefile$": release-team}` plus `cmd/OWNERS` yields `Approvers(Makefile)={kueue,release}` and `Approvers(cmd/main.go)={kueue,cmd}`), but no checked-in test exercises it. Add one fixture built from real OWNERS content (or at least a `repoowners` test asserting the subset direction) for this security-sensitive fix.
- excerpt: |
    for file, approvers := range test.filterApprovers {
        fr.approversMap[file] = fr.Approvers(file).Union(setToLowerMulti(approvers))
    }

### [nit] Legacy `TestRemoveSubdirs` cases prune only because `∅ ⊆ ∅`
- where: `pkg/plugins/approve/approvers/owners_test.go:759-790`
- concern: These cases provide `dirFiles` but no `fileApprovers`, so every `Approvers(file)` is empty and `coveredBy` succeeds vacuously. They still validate the walk, but they do not exercise the claim that pruning is preserved when approvers are inherited. Give at least one no-filter nested case realistic approvers (subdirectory set ⊇ parent set) so that guarantee is asserted rather than accidental. Real files always have a non-empty approver set here, since `FindApproverOwnersForFile` only returns a directory with a non-empty matching entry.
- excerpt: |
    {
        testName:    "Root and One Level Below PR",
        directories: sets.New[string]("", "a/"),
        dirFiles:    map[string][]string{"": {"README.md"}, "a/": {"a/test.go"}},
        expected:    sets.New[string](""),
    },

### [nit] `o.filenames = newFilenames` is dead under a value receiver
- where: `pkg/plugins/approve/approvers/owners.go:232-250`
- concern: `computeOwnersSet` (and `GetOwnersSet`) use value receivers, so the "purge the file from our filenames list" assignment never reaches `UnapprovedFiles`, which reads `ap.owners.filenames`. This is pre-existing, but the PR moved the body into a named helper where the discarded assignment now looks deliberate. If the intent is to keep `auto_approve_unowned_subfolders` files out of the approval check, that does not happen for a PR that also changes another file owned by the same OWNERS file; otherwise delete the assignment and the stale comment. Not required for this fix.
- excerpt: |
        }
        o.filenames = newFilenames
        o.removeSubdirs(owners, dirFiles)
        return owners
    }

### [nit] `GetOwnersSet` clones the memoized set on every call
- where: `pkg/plugins/approve/approvers/owners.go:221-230`
- concern: All in-repo callers only read the result, so the defensive `Clone()` adds an O(n) copy to each of the many calls the memoization is meant to make cheap. Either return the memoized set with a comment that it is read-only, or keep the clone and note that the per-call allocation is intentional. Low impact either way.
- excerpt: |
        o.ownersSet.once.Do(func() {
            o.ownersSet.set = o.computeOwnersSet()
        })
        // Callers may modify the returned set, so they get a copy of the memoized one.
        return o.ownersSet.set.Clone()

### [question] Release note for stricter filter-scoped approvals?
- where: `site/content/en/docs/components/plugins/approve/approvers/_index.md:14-21`
- concern: The docs only say subdirectories inherit the parent's approvers and never describe `filters:`; operators whose root OWNERS is a `FullConfig` with a narrow filter will start seeing an extra required OWNERS file on PRs that previously self-approved. That is the point of the fix, but it is an observable behavior change worth calling out in a release note or a docs sentence.
- excerpt: |
    * Approval is done on a per directory basis and subdirectories inherit their parents directory's approvers

## Checked

- Invariant against `UnapprovedFiles`: an OWNERS file is approved only when every changed file mapped to it has a non-empty `Approvers(file)` ∩ current approvers. Dropping a subdirectory keyed by dir D against parent P requires each D file to be approved by all approvers of some P file; that P file must itself be approved by one of them, so the D file is approved. The direction of the subset check is correct.
- Real `repoowners` behavior: with a root `FullConfig` (`.*` → kueue-approvers, `^Makefile$` → release-team) and `cmd/OWNERS` → cmd-approver, `Approvers("Makefile")={kueue,release}` and `Approvers("cmd/main.go")={kueue,cmd}`; coverage fails and `cmd` is kept. A root `README.md` under `.*` covers it, which is sound because the root OWNERS entry is only approved when every root file is.
- No-filter behavior: `SimpleConfig` layers are added for every ancestor directory for both files, so the subdirectory file's union is a superset of any parent file's; pruning is unchanged.
- `no_parent_owners`: the upward walk stops before crossing a cut point, matching `entriesForFile`, so a subdirectory is not compared with (or approved by) an ancestor outside its inheritance chain.
- Iteration order: `sets.List` sorts a directory before its descendants; comparing a subdirectory with a grandparent after its closest parent was removed is still sound because the grandparent witness alone implies coverage.
- Empty approver sets do not create a bypass: an unapprovable file (e.g. a `FullConfig` filter miss) makes its OWNERS file permanently unapproved, so a vacuous `∅ ⊆ ∅` result only affects an already-unapprovable PR.
- Auto-approve handling: files skipped by `IsAutoApproveUnownedSubfolders` are omitted from both `owners` and `dirFiles` together, so no dangling directory keys are produced.
- Memoization: the cache is a shared `*ownersSetCache` held by value copies, guarded by `sync.Once`, and the only production constructor is `NewOwners`; the returned clone keeps callers from mutating it.
- `go test -race ./pkg/plugins/approve/approvers/...`, `go test ./pkg/plugins/approve/...`, `go vet`, `gofmt -l`, and `git diff --check` pass; PR CI (unit, race, lint, integration) is green on this head.

## Open questions

- Should the fake-repo filter modeling be backed by a real-OWNERS fixture before merge, given this fixes an approval bypass?
- Do we want a release note or docs sentence for repos whose root OWNERS uses `filters:`?
