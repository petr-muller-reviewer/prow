---
pr: kubernetes-sigs/prow#1140
title: "chore(deps): bump the golang-x group across 1 directory with 2 updates"
head_sha: 570c65ff0eafad6f415353f03ae1d4f977c0c3a1
base: main
reviewed_at: 2026-12-27T16:18:59Z
verdict: approve
---

# Review

## Verdict

Approve — safe to take now; this bump removes two CVEs reachable from prow's GitHub and Jira client paths, and all new releases are past the soak window.

Dep-only PR (go.mod/go.sum in root and hack/tools). Freshness is fine: every new version is a tagged release from 2026-12-09 or earlier (18+ days old). OSV and govulncheck both confirm the bump fixes GO-2026-7051 (CVE-2026-97044, IDNA excessive CPU) and GO-2026-7052 (CVE-2026-97047, HTTP/2 trailer-dedup CPU), both of which are called — not just imported — at the base commit via pkg/github.RoundTrip and pkg/jira.RoundTrip. No advisories are introduced, the packages prow imports directly (x/net/html, x/net/xsrftoken, x/text/cases, x/text/language) are untouched by the changelogs, and the tree builds clean at head.

## What this PR does

- Bumps direct deps in root go.mod: golang.org/x/net v0.63.0 → v0.65.0 and golang.org/x/text v0.44.0 → v0.45.0, plus indirect x/crypto v0.59.0 → v0.61.0, x/sys v0.50.0 → v0.51.0, x/term v0.48.0 → v0.49.0, x/tools v0.52.0 → v0.53.0.
- Bumps the same family in hack/tools/go.mod (all indirect): x/net v0.62.0 → v0.65.0, x/crypto v0.58.0 → v0.61.0, x/mod v0.42.0 → v0.43.0, x/sys v0.49.0 → v0.51.0, x/term v0.47.0 → v0.49.0, x/text v0.44.0 → v0.45.0, x/tools v0.52.0 → v0.53.0.
- Adds golang.org/x/crypto/openpgp v0.1.0-deprecated as an indirect dep in hack/tools — the Go team's carve-out of the unmaintained openpgp package into its own module, pulled in via ko → cosign → rekor.
- No project source changes; go.mod/go.sum only.

## Findings

None.

## Checked

- **Freshness** — all new versions are tagged releases (no pseudo-versions): x/net, x/text, x/crypto, x/term released 2026-12-09 (18 days), x/sys 2026-12-02 (25 days), x/tools 2026-11-17 (40 days), x/mod 2026-11-09 (48 days), openpgp 2026-10-09 (79 days). All past the ~2-week soak guideline.
- **OSV** — x/net v0.63.0 and v0.62.0 carry GO-2026-7051 and GO-2026-7052; v0.65.0 is clean. No advisories at the new version for any bumped module. x/crypto v0.58.0 carries GO-2026-5932 (openpgp unmaintained); x/crypto proper is fixed by the openpgp carve-out, and the new standalone openpgp module carries that advisory by design — it only appears in hack/tools via sigstore/rekor, not in prow runtime.
- **govulncheck reachability** — `govulncheck -scan module` is broken in this environment (v1.11.0 + go1.26 passes a `-` pattern), so base/head were compared with `-scan package`, plus a symbol scan on the base (scoped to ./cmd/... ./pkg/... after full ./... was OOM-killed). At base both x/net advisories are called: GO-2026-7051 via idna.ToASCII ← http2 request encoding ← pkg/github.RoundTrip and pkg/jira.RoundTrip; GO-2026-7052 via http2.declareTrailer ← pkg/github.RoundTrip and http2.writeChunk ← cmd/generic-autobumper. At head no x/net findings remain; only GO-2023-1901 (tektoncd/pipeline) persists, pre-existing at base and unrelated to this bump.
- **Usage / exposure** — x/net is imported directly in 3 files: pkg/githuboauth (xsrftoken), pkg/spyglass/lenses/html (x/net/html). x/text is imported in pkg/plugins/golint/suggestion and pkg/spyglass/lenses/links (cases, language). The vulnerable idna/http2 packages are reached transitively through net/http's HTTP/2 transport in the GitHub/Jira clients — heavy, sensitive exposure that this bump reduces. x/crypto, x/sys, x/term, x/tools, x/mod are not imported by prow code at all.
- **Changelog** — x/net v0.63→v0.65: quic stream-state leak fix, idna Punycode work limit (CVE-2026-97044), http2 trailer dedup O(N²)→O(N) (CVE-2026-97047); no changes to html or xsrftoken. x/text v0.44→v0.45: one fix in internal/export/idna CheckJoiners; cases/language untouched. x/crypto: openpgp carve-out, nacl/box low-order-key rejection. x/sys: NUMA mempolicy and unix-socket fixes. x/tools: gopls/vet-internal fixes. x/term and x/mod: go.mod churn only.
- **Build** — `go mod verify` passes; the packages importing x/net and x/text build clean at head.

## Open questions

None.

## Dependency followups

Recorded 2026-12-27 by /review:depbump-followup. No improvement opportunities identified; no handoff prompts.

Modules and version ranges examined (changelog old→new × our usage):

- golang.org/x/net v0.63.0→v0.65.0 (direct) — the range touches only http2/, idna/, quic/ plus go.mod bumps. We import x/net/html (pkg/spyglass/lenses/html) and x/net/xsrftoken (pkg/githuboauth); both untouched, no deprecation notices or new APIs.
- golang.org/x/text v0.44.0→v0.45.0 (direct) — only internal/export/idna changed (unimportable internal package). We use cases and language; both untouched, no deprecations.
- golang.org/x/crypto v0.59.0→v0.61.0 (indirect, not imported by our code) — openpgp carve-out into its own module and nacl/box low-order-key rejection; no call site of ours affected. The new golang.org/x/crypto/openpgp v0.1.0-deprecated line in hack/tools is the expected upstream restructure, absorbed via go mod tidy.
- golang.org/x/sys, x/term, x/tools, x/mod (indirect, not imported) — pure transitive churn; the direct deps' changelogs surface no new transitive feature we should adopt.

Outcome: 0 candidates, 0 accepted, 0 skipped. Nothing to hand off.
