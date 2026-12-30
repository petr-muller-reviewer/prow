---
pr: kubernetes-sigs/prow#1146
title: "chore(deps): bump github.com/klauspost/compress from 1.20.1 to 1.20.2 in /hack/tools"
head_sha: 4d6c1769d4b5ef319833d47e99e251a669ee829c
base: main
reviewed_at: 2026-12-30T00:13:17Z
verdict: approve
---

# Review

## Verdict

**Approve — safe to bump now.** This is a dep-only patch bump in the `hack/tools` tooling module, released 2026-10-12 (79 days of soak), and it removes a govulncheck-confirmed reachable vulnerability (GO-2026-6865 / CVE-2026-116591) from the image-build toolchain. The release is fixes-only with no API or behavior changes, and prow itself imports none of the affected code — the only consumer is `ko` building/pushing prow images in CI.

## What this PR does

- Bumps `github.com/klauspost/compress` v1.20.1 → v1.20.2 in `hack/tools/go.mod` (the tooling module, not prow's main module), marked `// indirect`.
- Updates the two `hack/tools/go.sum` checksum lines; nothing else changes.
- compress reaches this repo only via `hack/tools → github.com/google/ko → go-containerregistry/internal/zstd → compress/zstd`; `hack/tools/prowimagebuilder/main.go:74` builds the `ko` binary that builds/pushes prow images.
- No prow source imports compress (0 files outside `vendor/`; absent from root `go.mod`), so this never runs in a prow runtime component — only in CI image builds.

## Findings

No findings. Dep-only bump; the dependency analysis is recorded under Checked.

## Checked

- **Freshness**: v1.20.2 tagged and released 2026-10-12T09:34:06Z per proxy.golang.org (79 days before review). Real tag (`refs/tags/v1.20.2`), not a pseudo-version. Well past the soak window.
- **OSV**: v1.20.1 is affected by GO-2026-6865 / CVE-2026-116591 (zstd "Panic on two-block frames", GHSA-fpmh-frq8-7rj8). v1.20.2 returns no advisories.
- **govulncheck reachability** (module-level on both sides, symbol-level on the base where a finding existed): base build list flags GO-2026-6865; head build list is clean. Symbol scan at base shows the vulnerable `huff0.Compress1X/Compress4X` are **called**, traced `huff0` ← `zstd.encode` ← `zstd.ReadFrom` ← `io.Copy` ← go-containerregistry `crane/cmd.NewCmdBlob` ← ko `commands.Root.ExecuteContext`. Head symbol scan shows no compress finding. Other advisories in the ko toolchain (GO-2026-5932, GO-2026-6162, GO-2026-6225, GO-2026-6974, GO-2026-6975, GO-2026-7051, GO-2026-7052) are identical at base and head — pre-existing, not introduced by this bump.
- **Changelog v1.20.1..v1.20.2** (fixes only, no API/behavior changes): zstd fix for DecodeAll crash on crafted input (the CVE; this is the path go-containerregistry's `UnzipReadCloser` uses when pulling zstd layers); s2 fix for LZ4 block conversion writing past dst (#1244); stricter dict input validation (#1250); zstd reject snappy copy shorter than minimum match (#1235).
- **Exposure**: vulnerable symbols are genuinely exercised by ko (layer compression on push, decompression on pull), but only in the CI image-build context — blast radius is build jobs, not production traffic.

## Open questions

None.

## Dependency followups

Examined `github.com/klauspost/compress` v1.20.1 → v1.20.2 (the only module changed, direct or transitive). No opportunities identified: the changelog contains only bug/security fixes — no deprecations, no new or replacement APIs, no behavior/default changes — and prow owns no call sites into compress (sole consumer is the `ko` toolchain in `hack/tools`), so there is nothing to migrate, adopt, or simplify.
