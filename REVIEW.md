---
pr: kubernetes-sigs/prow#1101
title: "chore(deps): bump cloud.google.com/go/auth from 0.24.4 to 0.24.5"
head_sha: b231a10f55e5ff56149c61cac5f436ec408bfc9b
base: main
reviewed_at: 2026-12-03T13:56:15Z
verdict: approve
---

# Review

## Verdict

Safe to take now; no blocking findings.

Dependabot bumps `cloud.google.com/go/auth` 0.24.4 → 0.24.5, which via MVS also raises the direct
requirements `google.golang.org/api` 0.312.0 → 0.317.0 and `golang.org/x/net` 0.62.0 → 0.63.0, plus
the indirect `x/crypto` 0.58.0 → 0.59.0, `x/sys`, `x/term` and `genproto/googleapis/rpc`. The
`go.sum` diff is only version swaps of these seven modules, with no new modules. The two newest
artifacts (`auth` 0.24.5, `api` 0.317.0) are 8–9 days old and contain fixes/discovery regeneration on
APIs Prow either does not use or uses only through stable packages. The bump incidentally clears a
module-level `x/crypto` advisory that was never reachable from Prow's code.

## What this PR does

- Bumps `cloud.google.com/go/auth` 0.24.4 → 0.24.5 (direct; the trigger for everything else).
- Raises `google.golang.org/api` 0.312.0 → 0.317.0 and `golang.org/x/net` 0.62.0 → 0.63.0,
  required to satisfy `auth v0.24.5`'s own `go.mod`.
- Pulls indirect `x/crypto` 0.58.0 → 0.59.0, `x/sys` 0.49.0 → 0.50.0, `x/term` 0.47.0 → 0.48.0,
  and a newer `genproto/googleapis/rpc` pseudo-version; all are `x/net v0.63.0`/`auth` closure.
- Touches only `go.mod` and `go.sum` (21 insertions, 21 deletions); no project code, no vendor dir.

## Findings

### [question] auth 0.24.5 and api 0.317.0 are only 8–9 days old

- where: `go.mod:6`, `go.mod:71`
- concern: Both are inside the <2-week soak window (`auth` cut 2026-11-25T01:08Z, `api` 2026-11-24T21:06Z).
  Nothing in their changelogs argues for blocking, but if the team prefers a longer soak on the
  credential-loading path, waiting a few more days is a valid choice. Not a defect in the PR.
- excerpt: |
    -	cloud.google.com/go/auth v0.24.4
    +	cloud.google.com/go/auth v0.24.5
    ...
    -	google.golang.org/api v0.312.0
    +	google.golang.org/api v0.317.0

### [nit] x/crypto 0.59.0 removes the openpgp package entirely

- where: `go.mod:159`
- concern: `x/crypto v0.59.0` carves `openpgp` out into a separate module and deletes it, which is why
  `GO-2026-5932` disappears at module level. No action needed: Prow never imports `x/crypto/openpgp`
  (only `hkdf`, transitively via go-git → ProtonMail/go-crypto), so the advisory was never reachable.
  Recording it so the disappearing OSV finding is not mistaken for a code change.
- excerpt: |
    -	golang.org/x/crypto v0.58.0 // indirect
    +	golang.org/x/crypto v0.59.0 // indirect

## Resolved

None.

## Checked

- Classification: dep-only; `git diff --stat` shows only `go.mod` and `go.sum`.
- Direct usage of `cloud.google.com/go/auth`: only `pkg/io/credentials.go:22` (`auth/credentials`),
  via `GoogleCredentialsFileOption`, called from `pkg/io/opener.go:144` and
  `pkg/googlecloudbuild/client/client.go:96`.
- Direct usage of `google.golang.org/api`: nine files via `iterator`, `option`, `googleapi`
  (`pkg/io`, `cmd/webhook-server/secretmanager`, `pkg/googlecloudbuild/client`, plus tests).
- Direct usage of `golang.org/x/net`: `xsrftoken` in `pkg/githuboauth` and `x/net/html` in
  `pkg/spyglass/lenses/html/html.go:26`; `x/net/html` is unchanged between v0.62.0 and v0.63.0.
- auth v0.24.5 changelog: downscope universe resolution, directpath resolution, ES256 length
  validation in `credentials/idtoken` (package not used by Prow). No behavior change on normal ADC.
- api v0.312.0→v0.317.0: essentially auto-regenerated discovery clients, `option/internaloption`
  `ResolvedUniverseDomain`, a transport directpath fix, and an `api/idtoken` ES256 length fix
  (package not used by Prow).
- x/net v0.63.0: two commits, an `http2` in-flight-reporting fix (golang/go#83005) and a dep update.
- OSV: no advisories for auth, api, x/net, x/sys, x/term or genproto-rpc at either version;
  `GO-2026-5932` (x/crypto/openpgp) present at v0.58.0, absent at v0.59.0.
- govulncheck module scan: base has `GO-2026-5932` and `GO-2023-1901`; head has only `GO-2023-1901`.
- govulncheck symbol scan: at base, `GO-2026-5932` is module-only (package/function null, openpgp not
  imported/called); no new reachable findings at head.
- `go build ./pkg/io/... ./pkg/spyglass/lenses/html/... ./pkg/githuboauth/... ./pkg/googlecloudbuild/client/...`
  passes at head.

## Open questions

- `GO-2023-1901` (CVE-2023-37264, tektoncd/pipeline child-UID validation) is reachable at both base
  and head (`cmd/deck`, `cmd/pipeline`, `test/integration/test`) and is untouched by this PR. Worth a
  separate issue if nobody is tracking it, but not something to hold this bump for.

## Dependency followups

No improvement opportunities identified.

Modules and version ranges examined:
- `cloud.google.com/go/auth` v0.24.4 → v0.24.5 (direct; we call `credentials.DetectDefault` at `pkg/io/credentials.go:38`)
- `google.golang.org/api` v0.312.0 → v0.317.0 (direct; `iterator`, `option`, `googleapi`)
- `golang.org/x/net` v0.62.0 → v0.63.0 (direct; `x/net/html`, `xsrftoken`)
- `golang.org/x/crypto` v0.58.0 → v0.59.0 (indirect; no direct imports in Prow; openpgp removed from the module and never imported here)
- `golang.org/x/sys` v0.49.0 → v0.50.0, `golang.org/x/term` v0.47.0 → v0.48.0, `genproto/googleapis/rpc` (indirect; no direct imports)

Reason: the release range contains only bug fixes (three in auth: downscope universe resolution, DirectPath resolution, ES256 length validation in `credentials/idtoken`), auto-regenerated discovery clients in `google.golang.org/api`, and regenerated protos. None of it deprecates, replaces, or adds APIs in the packages Prow imports (`auth/credentials`, `api/{iterator,option,googleapi}`, `x/net/{html,xsrftoken}`). The one deprecated call we retain — `credentials.DetectOptions.CredentialsFile` — predates this bump and is a deliberate choice documented with a rationale and `nolint:staticcheck` at `pkg/io/credentials.go:32-38`.
