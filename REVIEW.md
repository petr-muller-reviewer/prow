---
pr: kubernetes-sigs/prow#1113
title: "chore(deps): bump github.com/spf13/pflag from 1.0.10 to 1.1.0"
head_sha: 5911b0331fa82b049dd91e283ab6303236ac40a2
base: main
reviewed_at: 2026-12-05T17:15:45Z
verdict: approve
---

# Review

## Verdict

Safe to take now: dep-only bump, zero advisories, light and insensitive usage, and the same version is already accepted in the `hack/tools` module.

The PR bumps a direct dependency from `v1.0.10` to `v1.1.0` and touches only `go.mod`/`go.sum` (no transitive churn). The new release is ~29-37 days old, so it has had soak time, is a real tag (not a pseudo-version), is the latest in the proxy list, and is not a prerelease. OSV has no advisories for pflag at either version, and `govulncheck` output is identical at base and head. In the root module pflag is imported by two CLI commands plus one test, using only the typed `String/StringSlice/Bool/Int` flag helpers and `Parse`; none of the release's behavior changes land on a sensitive path.

## What this PR does

- Bumps `github.com/spf13/pflag` from `v1.0.10` to `v1.1.0` in the root module's `go.mod`.
- Updates the two corresponding `go.sum` lines; nothing else moves (2 files, 3 insertions, 3 deletions).
- Aligns the root module with `hack/tools`, which already took the same bump in #1115 (merged into `main` as 3a6158888).
- Picks up a large catch-up release (first since `v1.0.10`, 2025-09-02), including a Go 1.24 fix, typed-flag error-string changes, help/usage formatting changes, and new unknown-flag handling APIs.

## Findings

None. Dep-only bump with no project-code changes, no advisories, and no behavioral change on the code paths we exercise.

## Checked

- Freshness: `v1.1.0` tagged 2026-10-29, GitHub release published 2026-11-06 — ~29-37 days old as of 2026-12-05. Real tag, not prerelease, latest in `proxy.golang.org/.../@v/list`.
- Vulnerabilities: OSV query for pflag at `1.0.10` and `1.1.0` returns no advisories. `govulncheck` module scan and symbol scan (scoped to `./cmd/cm2kc ./cmd/generic-autobumper`) at base (3a6158888) and head (5911b0331) show only `GO-2023-1901` / CVE-2023-37264 in `github.com/tektoncd/pipeline v1.16.0`, imported-only (no package/function frames), unrelated to this bump and unchanged by it.
- Directness and import surface: direct dependency (`go mod why` → `sigs.k8s.io/prow/cmd/cm2kc`). Imported by `cmd/cm2kc/main.go:25`, `cmd/cm2kc/main_test.go:26`, `cmd/generic-autobumper/main.go:33`; no `pkg/` usage. `hack/tools/prowimagebuilder/main.go:291-297` uses it through the separate `hack/tools` module, already on `v1.1.0`.
- API surface used: `StringVarP` (`cmd/cm2kc/main.go:59-60`), `StringVar`/`StringSliceVar`/`BoolVar`/`IntVar` (`cmd/generic-autobumper/main.go:187-193`), `Parse`, and `NewFlagSet`/`CommandLine` in the cm2kc test. No custom `Value` types are registered with pflag; `pkg/flagutil/bool.go:30` (`IsBoolFlag`) is used with stdlib `flag`, so the `#487` custom-`IsBoolFlag` fix does not apply.
- Changelog exposure: `#469` changes error text returned by typed `Set` methods (no tests assert those strings), `#453`/`#503` change help formatting (cosmetic), `#502` is a no-op because no `SetOutput` is used, and the `StringToString`/`IP`/`UintSlice` fixes cover APIs we do not call. No security fixes in the release. Exposure is light and non-sensitive: CLI argument parsing only.
- Build and tests: `go build ./cmd/cm2kc ./cmd/generic-autobumper` and `go test ./cmd/cm2kc ./cmd/generic-autobumper` pass at the PR head.

## Open questions

- Does anything downstream parse `generic-autobumper`/`cm2kc` `--help` output or assert on invalid-flag error text? `v1.1.0` tweaks both (help bool syntax and usage wrapping; stdlib parse-error wording in typed `Set` methods). If not, nothing to do here.

## Dependency followups

No opportunities identified.

- `github.com/spf13/pflag` `v1.0.10 → v1.1.0` (direct; the only module changed — `go.sum` moves only the two pflag lines, no transitive churn): none of the release's deprecations or new APIs have call sites in our code. The new/deprecated surface (`UnknownFlagsHandling`, `PassUnknownFlagToArgs`, `ParseErrorsWhitelist`/`UnknownFlags` deprecations, `StringToString`, `IP`/`IPMask`/`UintSlice`, `SetOutput` printing) is unused; our calls are limited to `StringVarP`, `StringVar`, `StringSliceVar`, `BoolVar`, `IntVar`, `Parse`, and `NewFlagSet`/`CommandLine` in `cmd/cm2kc` and `cmd/generic-autobumper`, none of which is deprecated or superseded. The behavior changes (help/usage formatting, typed `Set` error text) require no call-site adjustment.
- `hack/tools` module (already on `v1.1.0` via #1115) examined too: `hack/tools/prowimagebuilder/main.go:291-297` uses the same typed `String`/`StringSlice`/`Int`/`Bool` helpers — no deprecated or newly-superseded API there either.
