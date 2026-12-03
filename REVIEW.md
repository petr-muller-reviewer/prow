---
pr: kubernetes-sigs/prow#1098
title: "peribolos: add --ignore-enterprise-team-members"
head_sha: 03881476120d8b66bd9d89915209f0747f9ff0cc
base: main
reviewed_at: 2026-12-03T23:14:33Z
verdict: approve
---

# Review

## Verdict
Approve with suggestions. The change is two lines plus a flag, mirrors existing enterprise-team handling, defaults off (no breaking changes), and is covered by a behavioral test that proves repo access and regular-team sync still work; the remaining items are hardening and documentation polish, not correctness blockers.

## What this PR does
- Adds `--ignore-enterprise-team-members` (default false) to `options` and `parseArgs`.
- In `configureTeamAndMembers`, skips `configureTeamMembers` (members, maintainers, invitations) for teams whose `Type` is `enterprise`, only when `--fix-team-members` is set.
- Leaves team metadata, repo-permission reconciliation (`--fix-team-repos`), and org-role reconciliation working for the enterprise team.
- Documents the flag and the intended invocation for managing an enterprise team's repo access.
- Adds an httptest-backed `configureOrg` regression test covering empty roster, ignored roster, and default reconciliation.

## Findings

### [should-fix] Warn when a declared enterprise roster is silently ignored
- where: `cmd/peribolos/main.go:1647-1652`
- concern: With the flag on and `members`/`maintainers` still declared, the roster is dropped with only an Info line. A Warn when `len(team.Members)+len(team.Maintainers) > 0` tells operators their config is not being applied. Flagged by Code Quality and Deployment Risk.
- excerpt: |
    // Configure team members
    if !opt.fixTeamMembers {
        logrus.Infof("Skipping %s member configuration", name)
    } else if skipMembership {
        logrus.Infof("Skipping %s member configuration: enterprise team membership is managed at the enterprise level", name)

### [should-fix] The EditTeam/no-type invariant is untested
- where: `cmd/peribolos/main_test.go:1840-1858`
- concern: The test config never changes metadata, so `configureTeam` returns nil and the defensive `skipMembership`-before-`gt = *updated` ordering (the reason for the comment at `main.go:1630`) is never exercised. Add a subtest that patches a description and returns a team without `type`, then assert membership is still skipped. Flagged by Code Quality and Maintainability.
- excerpt: |
    opt := options{
        confirm:                     true,
        fixTeams:                    true,
        fixTeamMembers:              true,
        fixTeamRepos:                true,
        fixOrgRoles:                 true,
        ignoreEnterpriseTeamMembers: tc.ignoreEnterpriseMembers,
    }

### [should-fix] Enterprise-flag interaction is only enforced by prose
- where: `cmd/peribolos/main.go:149-159`, `cmd/peribolos/main.go:950`
- concern: `--ignore-enterprise-team-members` is a silent no-op without `--fix-team-members`, and setting it together with `--ignore-enterprise-teams` filters the declared enterprise team out of `configureTeams` so it looks missing and `CreateTeam` is attempted. Add parse-time validation (requires `--fix-team-members`, conflicts with `--ignore-enterprise-teams`) or at least a cross-reference in `--help`. Flagged by Maintainability, Code Quality, and Deployment Risk.
- excerpt: |
    if o.fixTeamMembers && !o.fixTeams {
        return fmt.Errorf("--fix-team-members requires --fix-teams")
    }

    if o.fixTeamRepos && !o.fixTeams {
        return fmt.Errorf("--fix-team-repos requires --fix-teams")
    }

### [nit] Document the `type` dependency and skip count
- where: `cmd/peribolos/main.go:95`
- concern: The guard only works when `ListTeams` returns `type`. Document that dependency and consider a run-level "N enterprise teams skipped" log so operators can confirm the flag engaged.
- excerpt: |
    flags.BoolVar(&o.ignoreEnterpriseTeamMembers, "ignore-enterprise-team-members", false, "Skip enterprise team member and maintainer reconciliation when --fix-team-members is set")

### [nit] Narrow the regression test or share the request recorder
- where: `cmd/peribolos/main_test.go:1729-1869`
- concern: This is the only `configureOrg`-level test and it pins an exact request set spanning unrelated subsystems (team repos, org roles), so unrelated refactors can break a membership test. Narrow `opt` to `fixTeams`+`fixTeamMembers` or extract the request-recording server into a helper.
- excerpt: |
    "GET /orgs/example/organization-roles":                          {response: `{"roles":[{"id":3,"name":"Security manager"}]}`},
    "GET /orgs/example/organization-roles/3/teams":                  {response: "[]"},
    "PUT /orgs/example/organization-roles/teams/ent:platform-sre/3": {},

### [nit] Docs placement and `--fix-teams` dependency
- where: `site/content/en/docs/components/cli-tools/peribolos.md:188-191`
- concern: The four-flag recipe sits in the "safety checks" list, and it implies `--fix-team-members` is needed for repo access (only `--fix-teams` + `--fix-team-repos` are). A dedicated "Enterprise teams" subsection would age better.
- excerpt: |
    * `--ignore-enterprise-team-members=false` - with `--fix-team-members`, leave enterprise team members and maintainers managed at the enterprise level and continue reconciling organization team membership.
      To manage an enterprise team's repository access, declare the team by its current name under `teams`, set `repos`, and use `--fix-teams --fix-team-members --fix-team-repos --ignore-enterprise-team-members`.

### [nit] Note the dump to apply gap
- where: `cmd/peribolos/main.go:276-318`
- concern: `--dump` still emits enterprise-team rosters when `--ignore-enterprise-teams` is off, so a dump-then-apply cycle produces rosters the new flag silently ignores. Worth a doc note or a test pinning the behavior.
- excerpt: |
    teams, err := client.ListTeams(orgName)

### [question] Does the flag need to protect `--fix-org-members` too?
- where: `cmd/peribolos/main.go:674-693`
- concern: Enterprise-member exclusion in `configureOrgMembers` only activates with `--ignore-enterprise-teams`, so `--fix-org-members` plus the new flag can still remove enterprise-conferred org members. The docs say `--fix-org-members` is separate; is that intentional?
- excerpt: |
    if opt.ignoreEnterpriseTeams {
        allTeams, err := client.ListTeams(orgName)
        ...
        have.super = have.super.Difference(enterpriseMembers)
        have.members = have.members.Difference(enterpriseMembers)
    }

### [question] Fail-open if `ListTeams` omits `type`
- where: `cmd/peribolos/main.go:1631`
- concern: If a GHES version does not return `type`, `Type` is empty, the skip never engages, and enterprise members are removed with no warning. Which versions are supported, and should the flag warn when it cannot identify any enterprise team?
- excerpt: |
    skipMembership := opt.ignoreEnterpriseTeamMembers && gt.Type == github.TeamTypeEnterprise

## Checked
- No config schema or struct-tag changes; the flag defaults to false and rollback is trivial.
- `skipMembership` is computed before `configureTeam` can reassign `gt` from the EditTeam response, so a response that drops `type` does not disable the skip.
- Metadata updates, repo-permission reconciliation, and org-role reconciliation still run for the enterprise team; regular org-team membership still reconciles.
- Default-off behavior is unchanged; `TestOptions` covers flag parsing.
- `go test ./cmd/peribolos`, `go vet ./cmd/peribolos`, and `gofmt -l` are clean.

## Open questions
- Should `--ignore-enterprise-teams` + `--ignore-enterprise-team-members` be rejected at parse time?
- Should the new flag also exclude enterprise-conferred members from `configureOrgMembers`?
- What GHES versions omit `type`, and should Peribolos warn when the flag cannot identify any enterprise team?
