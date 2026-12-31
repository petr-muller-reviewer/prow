---
pr: kubernetes-sigs/prow#1155
title: "peribolos: reconcile GitHub repository rulesets"
head_sha: 91aea59cd9a945d07dd9d563c957b135c76519a4
base: main
reviewed_at: 2026-12-30T23:45:06Z
verdict: request-changes
---

# Review

## Verdict

Request changes: several valid configurations do not converge, and removing a configurable rule parameter is silently ignored.

The reconciler has good ownership and deletion guards, and the unit tests pass. However, the comparison logic does not model GitHub's response defaults, and the request types repeat the omitted-field problem that this PR already fixed for bypass actors. I also confirmed the relevant response shapes against public GitHub rulesets: GitHub returns populated default conditions and parameter objects that the fakes do not reproduce.

## What this PR does

- Adds a `rulesets` field to Peribolos repository configuration, plus `--fix-rulesets` and `--allow-ruleset-deletion`.
- Reconciles repository-owned rulesets named `peribolos/<name>`, resolving team, user, and app actors before writing.
- Creates replacements before updates and delays stale deletion until the desired rulesets converge.
- Adds GitHub client support, a `ruleset` report kind, and documentation for adoption and Tide interaction.

## Findings

### [blocking] Removing a configurable rule parameter is ignored
- where: `cmd/peribolos/rulesets.go:363-384`
- excerpt: |
    for key, wantVal := range wantMap {
        haveVal, ok := haveMap[key]
        if !ok {
            return false
        }
        ...
    }
    return true
- concern: Only keys still present in the desired parameters are compared, so deleting a key from config leaves its live value untouched. This affects configurable request fields such as `allowed_merge_methods`, `dismissal_restriction`, `strict_required_status_checks_policy`, and `do_not_enforce_on_create`; for example, removing `do_not_enforce_on_create` cannot restore enforcement on newly created branches. The test at `cmd/peribolos/rulesets_test.go:714-724` treats `allowed_merge_methods` as response-only, but GitHub's request schema defines it as configurable. Compare a schema-aware set of configurable keys, or manage the full parameters object, and add a removal case.

### [blocking] Clearing all rules is detected but not sent
- where: `pkg/github/types.go:1940-1941`
- excerpt: |
    BypassActors []RulesetBypassActor `json:"bypass_actors"`
    Conditions   *RulesetConditions   `json:"conditions,omitempty"`
    Rules        []RulesetRule        `json:"rules,omitempty"`
- concern: `rulesetNeedsUpdate` reports drift when the desired rule list is empty, but `omitempty` removes `rules` from the update body. Under the same omitted-field behavior this PR already works around for `bypass_actors` in commit e74317f, GitHub keeps the existing rules, so the next run plans the same update forever. Serialize an explicit empty list for a managed ruleset with no rules and verify the wire format.

### [blocking] Omitted conditions have no convergent semantics
- where: `cmd/peribolos/rulesets.go:325-327`
- excerpt: |
    if !equalRulesetConditions(have.Conditions, want.Conditions) {
        return true
    }
    ...
    if have == nil || want == nil {
        return false
    }
- concern: A config that omits `conditions` has `want == nil`, but GitHub returns a populated default such as `{"ref_name":{"include":["~ALL"],"exclude":[]}}` (or `~DEFAULT_BRANCH`), so every run plans an update. Removing custom conditions also cannot converge: the update omits `conditions` because of `omitempty`, leaving either the old value or GitHub's non-nil default to compare unequal to nil. Treat nil as GitHub's default and compare normalized values, or send an explicit conditions value that resets the ruleset.

### [should-fix] Parameter comparison does not model GitHub defaults
- where: `cmd/peribolos/rulesets.go:350-384`
- excerpt: |
    if len(want) == 0 || len(have) == 0 {
        return len(want) == 0 && len(have) == 0
    }
    ...
    wantJSON, _ := json.Marshal(wantVal)
    haveJSON, _ := json.Marshal(haveVal)
    if string(wantJSON) != string(haveJSON) {
        return false
    }
- concern: GitHub adds nested defaults that are not in config. For example, a valid `dismissal_restriction` containing only `enabled` comes back with `allowed_actors: []`, and the exact JSON comparison fails on every run. There is also an omission inconsistency: `parameters: {}` matches any live object because the loop has no keys, while omitted `parameters` requires the live object to be empty; for `pull_request` and `required_status_checks`, GitHub returns a populated default parameter object, so omission loops. Normalize known defaults and give omitted and empty parameters deliberate, consistent semantics.

### [should-fix] Dry-run aborts for repositories created or renamed in the same run
- where: `cmd/peribolos/main.go:1447-1451`
- excerpt: |
    reconciler := newRulesetReconciler(client, orgName)
    for _, repoName := range slices.Sorted(maps.Keys(orgConfig.Repos)) {
        if err := reconciler.configureRepoRulesets(repoName, orgConfig.Repos[repoName].Rulesets, opt.allowRulesetDeletion, report); err != nil {
            return fmt.Errorf("failed to configure %s/%s rulesets: %w", orgName, repoName, err)
        }
    }
- concern: With `--fix-repos --fix-rulesets` in dry-run mode, `CreateRepo` returns a synthetic repo without creating it, but `ListRepoRulesets` performs a real GET and returns 404, aborting the whole org run. A rename through `previously` has the same problem because the new name does not exist yet. Track repos created or renamed in this run and use an empty current ruleset state, or skip reconciliation with a clear message, similar to the `created` handling in `configureRepoPullRequestCreationCap`.

### [question] Verify actor_id handling for OrganizationAdmin and DeployKey
- where: `cmd/peribolos/rulesets.go:312-323`
- excerpt: |
    key := fmt.Sprintf("%s:%d:%s", a.ActorType, ptrIntVal(a.ActorID), a.BypassMode)
- concern: GitHub's schema says `actor_id` is ignored for `OrganizationAdmin` and should be null for `DeployKey`, but the comparison includes it. The test fixture uses `ActorID: intPtr(1)` for `OrganizationAdmin`; if GitHub returns null for that actor type, this is another perpetual diff. Please verify the response shape and normalize or reject IDs for these actor types.

## Checked

- `go test ./cmd/peribolos/... ./pkg/config/org/... ./pkg/github/...` passes.
- The GitHub client methods use the expected ruleset endpoints; non-GET requests are blocked in dry-run by `requestRawWithContext`, including ruleset deletion.
- Ownership filtering, duplicate detection, actor resolution before writes, create-before-update ordering, and the stale-deletion guard are covered and behave as documented.
- Public GitHub ruleset responses confirm default `conditions`, default `pull_request` parameters, and configurable fields such as `allowed_merge_methods` and `do_not_enforce_on_create`.

## Open questions

- Should rule `parameters` be a complete desired object or a partial overlay? The current docs say the configuration follows GitHub's request schema, which implies removals should be reconciled, but the comparison implements partial-overlay behavior.
