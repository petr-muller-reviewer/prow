---
pr: kubernetes-sigs/prow#1110
title: "chore(deps): bump the kubernetes group across 1 directory with 4 updates"
head_sha: 95915cef5a6709af1b980c9a77f6bcc5ac36561e
base: main
reviewed_at: 2026-12-05T21:52:23Z
verdict: approve
---

# Review

## Verdict

Merge as-is; both patch trains are behaviorally inert for us and carry no security content.

The Kubernetes `v0.37.3` patch is a Go 1.27 preparation change (`vet: go fix -inline`) touching only `reflect.Ptr` → `reflect.Pointer` and `ioutil.ReadFile` → `os.ReadFile`; no API, behavior, or dependency changes. controller-runtime `v0.25.3` has three cherry-picks, none of which lands in code paths Prow exercises (the `PartialObjectMetadata` Delete fix is the only one near our usage, and Prow never constructs that type). Both releases have 10–20 days of soak, no OSV advisories at either old or new version, and `govulncheck -scan module` is clean at head.

## What this PR does

- Bumps `k8s.io/api`, `k8s.io/apimachinery`, `k8s.io/client-go` from `v0.37.2` to `v0.37.3` (patch).
- Bumps the indirect `k8s.io/streaming` from `v0.37.2` to `v0.37.3` (via `client-go/tools/remotecommand`).
- Bumps `sigs.k8s.io/controller-runtime` from `v0.25.2` to `v0.25.3` (patch).
- Touches only `go.mod` and `go.sum` — no project code, no `go` directive change (`go 1.26.9`).

## Findings

No findings.

## Checked

- Classification: dep-only; `git diff --stat` shows only `go.mod` (10 lines) and `go.sum` (20 lines).
- Freshness: `k8s.io/*` `v0.37.3` released 2026-11-25 (10 days), controller-runtime `v0.25.3` released 2026-11-15 (20 days); all real tags, no pseudo-versions.
- Vulnerabilities: OSV returns no advisories for either old or new version of all five modules; `govulncheck -scan module` at head returns `[]`.
- Kubernetes patch content: `kubernetes/{api,apimachinery,client-go,streaming}` compare `v0.37.2...v0.37.3` is `vet: go fix -inline` plus dependency-tag bumps — `reflect.Ptr`→`reflect.Pointer` (identical alias) in `apimachinery/third_party/forked/golang/reflect/deep_equal.go` and `client-go/tools/clientcmd/api/helpers.go:205`, and `ioutil.ReadFile`→`os.ReadFile` in apitesting roundtrip code we do not import.
- controller-runtime `v0.25.3` cherry-picks: Windows `signalProcess` redeclaration in `pkg/envtest` (build portability only), `setup-envtest` dir mode `0755` (tooling only), and "Fix Delete of PartialObjectMetadata for kinds not in the scheme".
- `PartialObjectMetadata` is not referenced anywhere in Prow (`grep -rn` zero hits); the `Delete` call sites in `pkg/plank/reconciler.go:526,801,846` delete typed `Pod` objects, so that fix does not change our behavior.
- controller-runtime `go.mod` hash is unchanged between `v0.25.2` and `v0.25.3` — no transitive dependency movement.
- Import surface (blast radius, for context): `k8s.io/api` 293 files, `k8s.io/apimachinery` 284, `k8s.io/client-go` 76, `sigs.k8s.io/controller-runtime` 55, `k8s.io/streaming` 0 direct imports.
- `go build ./...` passes at head with Go 1.26.11.

## Open questions

- None blocking. If you want an extra safety net beyond patch-level semantics, confirm the dependabot PR's own CI run is green before merge.

## Dependency followups

No improvement opportunities identified for this bump.

Examined (PR #1110, open; base `main`, head `95915cef5`):

- `k8s.io/api`, `k8s.io/apimachinery`, `k8s.io/client-go`, `k8s.io/streaming` `v0.37.2 → v0.37.3` (direct, except `streaming` indirect): the staging-repo diff is only `vet: go fix -inline` (`reflect.Ptr` → `reflect.Pointer`, `ioutil.ReadFile` → `os.ReadFile`) plus dependency tag bumps — no deprecations, no new APIs we could adopt. The Kubernetes `v1.37.3` release notes list bug fixes only in `kubelet`/`kubeadm`/`scheduler`/`kube-proxy`/kubectl, none of which Prow imports; its "Dependencies" section reports nothing added, changed, or removed.
- `sigs.k8s.io/controller-runtime` `v0.25.2 → v0.25.3` (direct): three cherry-picks, all bug fixes (Windows `signalProcess` compile, `setup-envtest` dir mode `0755`, `Delete` of `PartialObjectMetadata` for kinds not in the scheme). No deprecation or new API, and Prow never constructs `PartialObjectMetadata` (`grep` zero hits), so there is nothing to migrate.
- No transitive dependency version moved between the two tags (`controller-runtime`'s `go.mod` hash is unchanged and no other `go.sum` module lines changed), so no transitive changelog applies.
