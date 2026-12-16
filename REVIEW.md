---
pr: kubernetes-sigs/prow#1136
title: "refactor: extract shared `HostAndPathForRefs` and doc SRC_HOST/SRC_BASE"
head_sha: 128404cc26bcde064dedd9aaa21ff2b599f1bc6d
base: main
reviewed_at: 2026-12-16T00:42:37Z
verdict: approve
---

# Review

## Verdict

Approve. The duplication is gone, the behavior change is deliberate, documented and tested, and the runtime impact is confined to configs where the old value was already wrong.

`EnvForSpec` and `PathForRefs` now compute the checkout path through one function, so `SRC_HOST`/`SRC_BASE` can no longer drift from where the repo is actually cloned. The only observable change is `SRC_BASE` becoming empty for a slashless `path_alias` (previously the `org/repo` fallback), which matches the real checkout path (`$GOPATH/src/k8s.io`) and is covered by a new test plus a docs note. Existing consumers that concatenate `$SRC_HOST/$SRC_BASE` are unaffected in the normal cases; the only real risk is a consumer that relied on the old fallback, and that value never matched the checkout path.

## What this PR does

- Extracts `relativePathForRefs` and exports `clone.HostAndPathForRefs`, reusing them from both `PathForRefs` and `downwardapi.EnvForSpec`.
- Changes `SRC_BASE` for a slashless `path_alias` (or host-only `repo_link`) from the `org/repo` fallback to empty, matching the checkout path.
- Documents `SRC_HOST`/`SRC_BASE` in the job environment variable table and adds a `path_alias` note.
- Adds a downward API test for the slashless `path_alias` case.

## Findings

### [nit] New shared helper has no direct unit test

- where: `pkg/pod-utils/clone/clone_test.go:35-60`
- concern: `HostAndPathForRefs` is now the shared contract for what `SRC_HOST`/`SRC_BASE` mean, but it is only exercised indirectly through `EnvForSpec`. A small table test next to `TestPathForRefs` (default, slashed alias, slashless alias, repo link) would pin the split contract where it lives, including the "base path is empty, not `org/repo`" case.
- excerpt: |
    func TestPathForRefs(t *testing.T) {
    	var testCases = []struct {
    		name     string
    		refs     prowapi.Refs
    		expected string
    	}{
    		{
    			name: "literal override",
    			refs: prowapi.Refs{
    				PathAlias: "alias",
    			},
    			expected: "base/src/alias",
    		},
    		{
    			name: "default generated",
    			refs: prowapi.Refs{
    				Org:  "org",
    				Repo: "repo",
    			},
    			expected: "base/src/github.com/org/repo",
    		},
    	}

### [nit] Textual split can disagree with the cleaned checkout path

- where: `pkg/pod-utils/clone/clone.go:140-160`
- concern: `PathForRefs` runs the relative path through `path.Join`, which cleans it, while `HostAndPathForRefs` splits the raw string. For unusual values (`./foo/bar`, `/foo/bar`, `foo/bar/`) the two disagree: `SRC_HOST` can become `.` or empty, or `SRC_BASE` keeps a trailing slash. This is not a regression (the old `EnvForSpec` split the raw alias too) and real configs are clean, but if the goal is "the variables match the checkout path", normalizing the relative path before splitting would make that literally true.
- excerpt: |
    func HostAndPathForRefs(refs prowapi.Refs) (host, basePath string) {
    	host, basePath, _ = strings.Cut(relativePathForRefs(refs), "/")
    	return host, basePath
    }

    func PathForRefs(baseDir string, refs prowapi.Refs) string {
    	return path.Join(baseDir, "src", relativePathForRefs(refs))
    }

### [question] Docs only describe `path_alias`

- where: `site/content/en/docs/jobs.md:377-379`
- concern: The table describes the values as "the primary checkout path", but the note only mentions `path_alias`. Should it also state that `repo_link` is used the same way and that the fallback without either is `github.com/<org>/<repo>`? Otherwise the precedence is only discoverable from the code.
- excerpt: |
    The checkout path uses `path_alias` when set. For example, an alias of
    `source` sets `SRC_HOST` to `source` and leaves `SRC_BASE` empty.

## Checked

- `relativePathForRefs` is behavior-identical to the old `PathForRefs` for all shapes it handled (alias, `repo_link` with `://`, default `github.com/org/repo`).
- `EnvForSpec` output is unchanged for default, slashed `path_alias` and full `repo_link`; the only differences are the two intended empty-`SRC_BASE` cases.
- All `path_alias` values in `pkg/pod-utils/decorate/testdata/*` contain a slash, so existing golden files are unaffected.
- `cmd/pipeline` param expectations (including the `CloneURI`-only case producing `SRC_BASE=/`) still hold.
- `gofmt` clean, `go vet` clean, and tests pass: `pkg/pod-utils/clone`, `pkg/pod-utils/downwardapi`, `pkg/pod-utils/decorate`, `cmd/pipeline`, `pkg/clonerefs`.
- Local checkout matches PR head `128404cc26bcde064dedd9aaa21ff2b599f1bc6d`.

## Open questions

- Is the host-only `repo_link` case reachable in practice? A host-only `repo_link` without `clone_uri` would feed `https://gitlab.com.git` to `git clone`, so it looks like dead config. If it is not a real configuration, only the slashless `path_alias` case needs test/doc coverage, and the PR description's mention of host-only `repo_link` could be dropped.
