---
pr: kubernetes-sigs/prow#1083
title: "tide: support named presets for merge criteria"
head_sha: 14d88c8e016f73b298d5fae1b1bab91483958aca
base: main
reviewed_at: 2026-12-04T13:44:46Z
verdict: approve
gate:
  decision: hold
  gated_at: 2026-12-04T13:49:13Z
  gated_head_sha: 14d88c8e016f73b298d5fae1b1bab91483958aca
  reviewed_head_sha: 14d88c8e016f73b298d5fae1b1bab91483958aca
refresh_log:
  - old_sha: 3f31a4132d8d4a72924b89b73f54efc03a2df889
    new_sha: 651f7b78382040136980d1972818fe24072f6fad
    summary: "Rebase includes mainline checkconfig fix from #1084. Verified the original CLI reproduction now passes."
  - old_sha: 651f7b78382040136980d1972818fe24072f6fad
    new_sha: 14d88c8e016f73b298d5fae1b1bab91483958aca
    summary: "Rebase preserves the three original patches and adds the testfreeze fix. Testfreeze package tests pass."
---

# Review

## Gate

**Hold.** Both prior findings are addressed at `14d88c8e0`. Before merging, document the deployment order for presets and the main config requirement for testfreeze. Existing inline YAML continues to work on upgrade. The risks arise when operators move criteria into presets.

**Prior findings.** `checkconfig` passes supplemental paths to the strict loader (`cmd/checkconfig/main.go:373`). Testfreeze uses the shared preset resolver for the YAML it fetches (`pkg/plugins/testfreeze/checker/checker.go:106`). There are no unresolved requests from GitHub reviewers.

**Gating list (independent compatibility pass)**

- **Document upgrade and rollback order.** Older Tide uses permissive YAML loading (`pkg/config/config.go:1680` at `6dceccd02`). It ignores `query_presets` and `presets` while still using the inline repository selector. A deployment that moves required or blocking labels into a preset before upgrading every Tide instance can silently widen merge eligibility. The same risk applies when rolling back the binary while preset references remain in config. Add a warning to the preset docs (`site/content/en/docs/components/core/tide/config.md:89`) to upgrade Tide before moving criteria into presets and restore inline criteria before downgrading.
- **Document the testfreeze file boundary.** Testfreeze reads only the main Kubernetes Prow YAML and resolves every query in it (`pkg/plugins/testfreeze/checker/checker.go:94`, `pkg/config/tide_query.go:31`). A reference to a supplemental-only preset in any main-file query makes the entire parse fail, including when the unrelated Kubernetes code-freeze exclusion is inline. Tide still accepts that configuration when it loads all shards. Document that every preset referenced by the main file must also be defined there when testfreeze reads it, or change the checker to consume the complete configuration.

**Other merge risk.** `TideGitHubConfig.Queries` changes from `TideQueries` to `[]TideQuerySpec` (`pkg/config/tide.go:275`). This is an intentional source break for downstream Go callers that construct the field or invoke methods on it. Include a migration note covering `TideQuerySpec` for authored config and `ResolvedQueries()` on loaded configs for runtime consumers. Deck `/config` continues to show resolved queries (`cmd/deck/main.go:1518`).

## Verdict

Approve.

Both review findings are resolved. Testfreeze now checks resolved Tide queries, and the focused testfreeze suite passed at `14d88c8e0`.

## What this PR does

- Adds named Tide presets so queries can share merge criteria while keeping repository and organization selectors inline.
- Combines list criteria across presets and inline fields, and rejects repeated scalar assignments.
- Preserves preset definitions and references when serializing authored config. Loading prepares separate runtime queries before deduplication.
- Serves the resolved queries from Deck's `/config` endpoint.

Since previous review:

- All three PR patches are identical in `git range-diff`. The new base includes [#1084](https://github.com/kubernetes-sigs/prow/pull/1084), merged November 20 at 13:16 UTC, and dependency updates.
- Petr Muller CC'd `@jmguzik` on November 19 at 13:52 UTC and pushed the rebase on November 20 at 13:53 UTC. The PR remains open. No new inline comments or submitted reviews.

Since previous review (December 4 refresh):

- Petr Muller force-pushed `14d88c8e0` on November 30 at 16:22 UTC. `git range-diff` shows the three original patches are identical. The new patch adds the parser in `pkg/config/tide_query.go`, updates the testfreeze checker, and adjusts its tests and generated fake.
- Prucek approved `14d88c8e0` on December 1 at 12:25 UTC. The bot added `lgtm` and posted the approval notice. The PR remains open and on hold (`do-not-merge/hold`). No new inline comments. [Approval](https://github.com/kubernetes-sigs/prow/pull/1083#pullrequestreview-6131210118)

## Findings

None open.

## Resolved

### [should-fix] Testfreeze misses branch exclusions inherited from presets
- where: `pkg/plugins/testfreeze/checker/checker.go:132-143` at `651f7b783`.
- concern: Testfreeze fetched the authored Kubernetes Prow YAML directly and decoded only inline `repos` and `excludedBranches`. Moving a release branch exclusion into a preset could leave Tide correctly excluding the branch while testfreeze reported `InCodeFreeze=false`.
- excerpt: |
    for _, query := range config.Tide.Queries {
        for _, repo := range query.Repos {
            if repo == kubernetesRepo {
                if slices.Contains(query.ExcludedBranches, branch) {
                    return true
                }
            }
        }
    }

- resolution: `14d88c8e0` routes the main config through `config.ParseTideQueries`, which uses the same preset resolver as Tide. The regression test confirms that a preset exclusion alone triggers `InCodeFreeze` for the next release before branch creation.

### [should-fix] Strict checkconfig reload omits supplemental preset definitions
- where: `cmd/checkconfig/main.go:372-375` at the original reviewed head `3f31a4132`.
- concern: A main query referencing a preset defined in a global supplemental file passed the initial load but failed the `unknown-fields-all` reload with `unknown preset`. With `--strict`, that warning made checkconfig exit with an error.
- excerpt: |
    if unknownAllEnabled {
        if _, err := config.LoadStrict(o.config.ConfigPath, o.config.JobConfigPaths.Strings(), nil, ""); err != nil {
            errs = append(errs, err)
        }
- resolution: Mainline commit `343c8ae3c` from [#1084](https://github.com/kubernetes-sigs/prow/pull/1084) forwards the supplemental directories and filename suffix to `LoadStrict`. Confirmed that the commit is an ancestor of the rebased head and that `checkconfig --warnings=unknown-fields-all --strict` exits successfully with the original cross-file preset fixture.

## Checked

- No findings against the repository's documented contribution standards.
- Reviewed preset composition, preservation of authored config, runtime query deduplication, and the Deck config view.
- Focused tests passed in `pkg/config`, `cmd/checkconfig`, and `cmd/deck`.
- Verified the checkconfig fix through the CLI at `651f7b783`.
- `go test ./pkg/plugins/testfreeze/... -count=1` passed at `14d88c8e0`, including the regression test for a release branch excluded by a preset and the case for an unresolved reference.
- `ParseTideQueries` reads one YAML document. Testfreeze can resolve presets defined in the main config it fetches. A reference to a preset defined only in a supplemental file returns a parse error.

## Open questions

None.

## Followups

Accepted post-merge followups from `/review:followup`. Ordered most necessary first.

### [should] tech-debt: Extend HasConfigFor/hasGlobalConfig for query_presets
- category: tech-debt
- necessity: should
- mode: deliver
- where: `pkg/config/config.go:3648-3660`
- handoff prompt:

```text
In kubernetes-sigs/prow, following PR #1083 ("tide: support named presets for merge criteria", merged as 4e163cf6782dc1839f736ad04735ae9411963ad2), make `tide.query_presets` an explicit, tested part of the supplemental-config hierarchy check.

Background: `ProwConfig.mergeFrom` was extended to accept `tide.query_presets`, and its doc comment says "If you extend this, please also extend HasConfigFor accordingly." But `ProwConfig.hasGlobalConfig` (pkg/config/config.go:3648) builds its `emptyReference` with `Queries` but not `QueryPresets`, so a supplemental file that defines presets flips `HasConfigFor` to global only by accident, and no test pins the intended behavior. `loadConfig` merges every shard's presets into the single Tide config via `Tide.mergeFrom`, so a preset defined in an org/repo shard has global effect; `HasConfigFor` should therefore report such a file as global.

Task:
1. In `hasGlobalConfig` (pkg/config/config.go), add an explicit `len(pc.Tide.QueryPresets) > 0` condition with a comment explaining that presets from any shard are merged globally, instead of relying on the `emptyReference` diff to notice them incidentally.
2. Add a `TestHasConfigFor` case in pkg/config/config_test.go for a config whose only Tide setting is a `query_presets` entry, asserting `global == true` with no targeted orgs/repos.
3. Add a checkconfig supplemental-config test (see `getSupplementalConfigScope` and the org/repo branches in cmd/checkconfig/main.go) asserting that a repo-scoped shard defining `query_presets` is rejected as "contains global config".

Acceptance criteria:
- Preset-only configs are explicitly classified as global in `hasGlobalConfig`/`HasConfigFor`, with the rule stated in a comment.
- The new tests fail without the change and pass with it.
- `go test ./pkg/config/... ./cmd/checkconfig/...` passes.

Scope guard: Do not change preset resolution/composition semantics, rename fields, or edit documentation. Do not alter unrelated hierarchy checks. Keep the change minimal.
```

### [could] tests: Probe ParseTideQueries for silent-ignore and edge cases
- category: tests
- necessity: could
- mode: probe
- where: `pkg/config/tide_query.go:31-46`
- handoff prompt:

```text
In kubernetes-sigs/prow, following PR #1083 ("tide: support named presets for merge criteria", merged as 4e163cf6782dc1839f736ad04735ae9411963ad2), run a bug-hunting probe on the new `ParseTideQueries` function.

Background: `ParseTideQueries` (pkg/config/tide_query.go:31) decodes a single Prow YAML document into a local anonymous struct and resolves Tide queries/presets; it has no direct unit tests. `TideQueryPreset` embeds only `TideQueryFragment` plus `Name`, so selector fields (`orgs`, `repos`, `excludedRepos`) and a nested `presets:` list inside a preset are unknown fields that permissive `sigs.k8s.io/yaml` unmarshalling silently drops.

Task: write throwaway tests (in scratch space or as uncommitted files beside pkg/config/tide_query_spec_test.go) that exercise:
- unknown preset name, duplicate preset definition, empty/missing preset name, repeated reference within one query, and scalar (`author`/`milestone`/`reviewApprovedRequired`) conflicts;
- malformed YAML and multi-document YAML input;
- a preset carrying `orgs`, `repos`, `excludedRepos`, or a nested `presets:` list — assert whether it errors or silently ignores them, and whether the resulting queries match the YAML's plain intent;
- parity between `ParseTideQueries` and the full `Load` path (same resolved queries) for several representative configs.
Run them and triage each failure: real implementation bug, or a wrong test expectation.

Real bug definition: `ParseTideQueries` accepts a config and returns resolved queries that differ from what the authored YAML plainly says (e.g. a preset selector silently ignored, a conflicting scalar accepted, a multi-doc input misparsed), or it panics/returns a confusing error where the full loader succeeds.

Acceptance criteria: every listed behavior is exercised; each failure is classified with evidence. If a real bug is found, apply only the minimal fix. If none is found, no files changed. Report each failing case as input, expected, actual.

Scope guard: Delete all probe tests before finishing — the deliverable is a bug fix, never the tests. Do not fix style or unrelated code, and do not change documented composition semantics (list unions, scalar conflict rules) unless they contradict the docs.
```
