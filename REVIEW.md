---
pr: kubernetes-sigs/prow#1139
title: "approve: do not let filter-scoped approvers approve subdirectories"
head_sha: 95813493aaaa5f4f74878e79f1e01f6966e59d06
base: main
reviewed_at: 2026-12-18T19:26:04Z
verdict: approve
gate:
  decision: merge
  gated_at: 2026-12-18T19:29:32Z
  gated_head_sha: 95813493aaaa5f4f74878e79f1e01f6966e59d06
  reviewed_head_sha: 95813493aaaa5f4f74878e79f1e01f6966e59d06
---

# Review

## Gate

**Merge** at `95813493a`.

The current PR head matches the reviewed commit. The plugin now retains a child directory when approvals of the parent files do not cover every child file. The two outstanding findings in the local review can be addressed after merge. GitHub has no submitted reviews, inline comments, or substantive issue comments raising further concerns.

### Findings disposition

- **Not addressed, follow-up.** `REVIEW.md` flagged the comma-joined key at `pkg/plugins/approve/approvers/owners.go:299`. A collision requires a malformed entry already in OWNERS and collaborator filtering to be skipped or fail. Valid GitHub logins have unambiguous keys.
- **Not addressed, follow-up.** `REVIEW.md` identified a missing case at `pkg/plugins/approve/approvers/owners_test.go:819`. The tests still use one file per child directory. The loop at `pkg/plugins/approve/approvers/owners.go:320` checks every distinct child set and keeps the directory on the first uncovered set. Prioritize a test where only one of two child files is covered.

### Deployment impact

- After upgrade, repositories using OWNERS filters may need another approval when a PR changes both a matching parent file and a child file outside that approver’s scope. The correction applies automatically. The PR has no release note, and the guide still describes descendant approval as unrestricted at `site/content/en/docs/components/plugins/approve/approvers/_index.md:96`. Clarify that wording in a follow-up.
- The full diff changes the approve package and its tests. It preserves exported signatures and requires no config or CRD migration. External Go callers that reuse an `Owners` value across changes to its input files or repository data should create a new instance for each evaluation because `GetOwnersSet` now caches its first result. Prow already constructs it per evaluation at `pkg/plugins/approve/approve.go:427`.

## Verdict

Approve. The PR fixes the reported approval bug for valid GitHub logins.

The previous implementation dropped a child directory whenever a required ancestor covered the same directory tree. The new check requires every child file to have a parent file whose approvers can all approve that child file. The remaining deduplication issue requires a malformed entry already present in OWNERS and collaborator filtering to be skipped or to fail. It can be fixed in a follow-up.

## What this PR does

- Groups changed files by the OWNERS entry responsible for their approval.
- Checks each child file against files owned by the closest retained ancestor. A filter that grants approval for one parent file can therefore leave a child directory requiring separate approval.
- Keeps the child directory when either directory has no recorded files.
- Computes the required OWNERS set once per PR evaluation and returns a fresh copy to each caller.

## Findings

### [should-fix] Distinct approver sets can share a deduplication key

- where: `pkg/plugins/approve/approvers/owners.go:297-304`
- concern: The loader can return configured strings without validating them against GitHub logins (`pkg/github/types.go:166`, `pkg/repoowners/repoowners.go:320-339`). If a malformed entry makes two distinct child sets share a key, the later set is skipped and the directory can be removed while one of its files still needs approval. In a follow-up, use an unambiguous encoding or compare the sets for equality before discarding one.
- excerpt: |
    key := strings.Join(sets.List(approvers), ",")
    if seen.Has(key) {
        continue
    }

### [should-fix] Cover a child directory with two different approval requirements

- where: `pkg/plugins/approve/approvers/owners_test.go:809-850`
- concern: The filter-aware cases exercise multiple parent files, but each child directory contains a single file. Add a case with two files in the same child directory for which the parent covers only one, and assert that the child directory stays required.
- excerpt: |
    testName:    "Subdir removed when approvers of another parent file cover it",
    directories: sets.New[string]("", "a"),
    dirFiles:    map[string][]string{"": {"Makefile", "README.md"}, "a": {"a/test.go"}},

### [nit] Qualify the guide’s claim about descendant approval

- where: `site/content/en/docs/components/plugins/approve/approvers/_index.md:94-96`
- concern: The guide promises that every listed approver can approve every descendant. Clarify that an approver listed only in a filter can approve files matching that filter.
- excerpt: |
    First, it is important to understand that ALL approvers in an OWNERS file can approve any file in that directory AND its subdirectories.

## Checked

- `UnapprovedFiles` checks each changed file mapped to a retained OWNERS entry. Approval of the parent therefore implies approval of each child file that passes the subset check. See `pkg/plugins/approve/approvers/owners.go:320-325` and `pkg/plugins/approve/approvers/owners.go:548-556`.
- The directory walk compares against the closest retained ancestor and stops at a `no_parent_owners` boundary. The resolver stops at that boundary only after finding entries, so pruning is conservative here. A lookup with no matching entry can fall back to the root with an empty approver set. See `pkg/plugins/approve/approvers/owners.go:328-339` and `pkg/repoowners/repoowners.go:828,888`.
- The copy on return preserves the exported method’s behavior. A test mutates its result and checks that the next call still returns the original contents. See `pkg/plugins/approve/approvers/owners.go:228` and `pkg/plugins/approve/approvers/owners_test.go:352-355`.
- The assignment to `o.filenames` affects only the value receiver. It predates this PR and can be addressed separately. See `pkg/plugins/approve/approvers/owners.go:249`.
- Existing resolver tests exercise matching and nonmatching file-specific approvers. The approval tests use a fake repository, so a fixture connecting the real parser to the approval decision would add integration coverage. See `pkg/repoowners/repoowners_test.go:1004-1017`.
- Static review covered the three PR commits through `95813493a`. GitHub reported successful unit, race, lint, and integration checks on that SHA. The Go suites were not rerun locally during validation.

## Open questions

- After the two-file child case is covered, would a follow-up fixture that loads real OWNERS files and checks the final approval decision be useful?

## Followups

Four accepted (two implementation handoffs and two probes). The documentation change was skipped.

### Compare approver sets by membership

- Category: deferred-review
- Necessity: should
- Mode: deliver
- Where: `pkg/plugins/approve/approvers/owners.go:299`

```text
Work on main in kubernetes-sigs/prow after PR #1139, “approve: do not let
filter-scoped approvers approve subdirectories” (merge commit
2682b4527063f21905326251b431dedea4301e70).

In removeSubdirs, replace comma-joined set identity with exact membership
comparison or an unambiguous encoding. Deduplicate equal sets regardless
of iteration order and retain every set with different members, including
strings accepted by the OWNERS loader. Verify these properties and run the
approvers package tests. Limit the change to deduplication and its coverage.
```

### Check two changed files in one child directory

- Category: tests
- Necessity: should
- Mode: probe
- Where: `pkg/plugins/approve/approvers/owners_test.go:742`

```text
Work on main in kubernetes-sigs/prow after PR #1139, “approve: do not let
filter-scoped approvers approve subdirectories” (merge commit
2682b4527063f21905326251b431dedea4301e70).

Add temporary cases to TestRemoveSubdirs with two files in one child
directory. Expect the child to stay required when the parent covers only
one file, in either file order. Expect it to be pruned when both are covered.
Run the cases and check any mismatch against the per-file coverage rule.
Delete the temporary tests. Report expected and observed results for any
confirmed bug and keep only its minimal fix. If the rule holds, leave no diff.
```

### Remove the discarded filename slice

- Category: cleanup
- Necessity: could
- Mode: deliver
- Where: `pkg/plugins/approve/approvers/owners.go:232`

```text
Work on main in kubernetes-sigs/prow after PR #1139, “approve: do not let
filter-scoped approvers approve subdirectories” (merge commit
2682b4527063f21905326251b431dedea4301e70).

In computeOwnersSet, remove the newFilenames declaration, append, and
assignment to the value receiver. Update the loop comment to describe how
it skips files when collecting owners and dirFiles. Preserve the existing
skip condition and approval decisions. Run the approvers package tests.
```

### Check approval using parsed OWNERS files

- Category: tests
- Necessity: could
- Mode: probe
- Where: `pkg/plugins/approve/approvers/approvers_test.go:420`

```text
Work on main in kubernetes-sigs/prow after PR #1139, “approve: do not let
filter-scoped approvers approve subdirectories” (merge commit
2682b4527063f21905326251b431dedea4301e70).

Use a temporary local fixture to load real parent and child OWNERS files
through pkg/repoowners and pass the result to the approve package. Use a
parent filter that matches the changed parent file and a different approver
for the changed child file. Check that the parent approval leaves the child
outstanding and that adding the child approval completes file approval.
Run the checks and distinguish fixture mistakes from implementation bugs.
Delete the fixture and temporary tests. Report any confirmed mismatch with
its expected and observed results and keep only its minimal fix. If the
components agree, leave no diff.
```
