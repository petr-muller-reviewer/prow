---
pr: kubernetes-sigs/prow#1115
title: "chore(deps): bump github.com/spf13/pflag from 1.0.10 to 1.1.0 in /hack/tools"
head_sha: ef35a6f9c760e7c8d7814a6fa2757921b7507f59
base: main
reviewed_at: 2026-12-05T01:51:53Z
verdict: approve
---

# Review

## Verdict

Approve — safe to take now.

Dep-only bump of `github.com/spf13/pflag` from v1.0.10 to v1.1.0 in the standalone `hack/tools` module. The release is a real tag cut 2026-10-29 (published 2026-11-06), roughly four weeks old at review time, so it has had soak time. OSV lists no advisories for either version and `govulncheck` produced no findings at base or head. Our only importer in this module is a CLI helper using basic string/int/bool flags, so exposure is light and non-sensitive; the sole observable difference on our path is slightly different error text/destination when an operator passes a bad flag value.

## What this PR does

- Bumps `github.com/spf13/pflag` from v1.0.10 to v1.1.0 in `hack/tools/go.mod`, updating only the two `go.sum` hash lines for the module.
- Takes the first pflag release since v1.0.10, which accumulated ~26 merged changes: hashed parse-error wrapping in typed `Set` methods, `UnknownFlagsHandling`/`PassUnknownFlagToArgs`, IP/IPSlice and `UintSlice` fixes, and help/usage formatting fixes.
- Leaves the project's own code untouched; the root module's pflag requirement (`go.mod:56`, v1.0.10) is not part of this change.
- The only affected call sites are the flag definitions in `hack/tools/prowimagebuilder/main.go`.

## Findings

None. The bump is low-risk for the code this module exercises.

## Checked

- Release provenance: v1.1.0 tag commit 2026-10-29, release published 2026-11-06; not a pseudo-version.
- OSV: no advisories for `github.com/spf13/pflag` at v1.0.10 or v1.1.0.
- `govulncheck -scan module` cannot load `hack/tools` (its `tools.go` imports `golangci-lint`'s `cmd` package, which is a program, not an importable package), so a symbol-level scan was scoped to `./prowimagebuilder`: both base and head completed with zero findings.
- `go mod verify` passes in `hack/tools`; `go mod tidy -diff` reports no changes.
- Usage: `hack/tools/prowimagebuilder/main.go:291-297` uses `StringVar`, `StringSliceVar`, `IntVar`, `BoolVar`, `Parse`. No deprecated flags, no parse-error configuration, no `StringToString`/`IPSlice`/`UintSlice`/custom `IsBoolFlag` usage.
- Changelog v1.1.0: only the wrapped stdlib parse errors and error output destination touch APIs we call; those need no call-site adjustment.
- Repo-wide importers `cmd/cm2kc` and `cmd/generic-autobumper` belong to the root module and stay on v1.0.10, so this PR does not change their behavior.

## Open questions

- pflag remains at v1.0.10 in the root module; is leaving it un-bumped here intentional (separate module, separate cadence), or do you want a matching bump tracked separately?

## Dependency followups

No opportunities identified. Examined `github.com/spf13/pflag` v1.0.10 → v1.1.0 (direct, sole module in this bump; `hack/tools/go.mod` and `go.sum` show no transitive version changes). None of our call sites use APIs deprecated or superseded in v1.1.0; the only new exported surface (`UnknownFlagsHandling` / `PassUnknownFlagToArgs`) does not fit `prowimagebuilder`'s strict parsing, and the remaining changes (IP/IPSlice validation, hex `UintSlice`, `StringToString` nil default, custom `IsBoolFlag`, help/usage wrapping, wrapped parse errors) touch APIs we do not call or need no call-site change.
