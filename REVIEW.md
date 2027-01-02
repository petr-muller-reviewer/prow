---
pr: kubernetes-sigs/prow#1158
title: "chore(deps): bump github.com/yuin/goldmark from 1.8.5 to 1.8.8"
head_sha: 2c5b3c0dc9a08b76f3e4ed49ba8364b9dcc484b2
base: main
reviewed_at: 2027-01-02T02:18:00Z
verdict: approve
---

# Review

## Verdict

Approve — safe to bump now.

Dep-only bump of a direct dependency with no advisories at either version, 17 days of soak, and no API or behavior change that threatens the one place prow uses it. The only security-adjacent fix in the range (URLEscape) is a correctness improvement with no XSS impact on prow's usage, and the consuming package builds and tests clean.

## What this PR does

- Bumps `github.com/yuin/goldmark` from v1.8.5 to v1.8.8 in `go.mod`, with matching `go.sum` hash updates. No other files change.
- goldmark is the CommonMark Markdown parser/renderer prow uses in the Spyglass markdown lens to render job-artifact Markdown into the prow UI.
- The three upstream releases in range (v1.8.6, v1.8.7, v1.8.8) are bug-fix/perf releases: URLEscape correctness, linkify trailing-punctuation trimming, tab handling in indented code blocks, HTML-block type 7 closing tags, table AST position, and blank-line detection.
- No exported API was added or removed in the range, and no new module dependencies were pulled in.

## Findings

No findings. This is a dep-only PR; there is no project code to review.

## Checked

- **Freshness:** v1.8.8 released 2026-12-16 (tagged, not a pseudo-version); 17 days old at review time, past the ~2-week soak guideline. v1.8.6 (2026-09-03) and v1.8.7 (2026-10-30) are the intermediate releases.
- **Vulnerabilities:** OSV reports no advisories for goldmark 1.8.5 or 1.8.8. `govulncheck -scan module` (DB snapshot 2026-12-16) reported 0 findings at both merge-base and head; no symbol-level scan needed. The scan was run against copies of `go.mod`/`go.sum` with a dummy source file because prow's module root has no `.go` files, and a positive control (golang.org/x/text v0.3.7) confirmed the setup reports known vulns.
- **Usage:** direct dependency, imported in exactly one file: `pkg/spyglass/lenses/markdown/markdown.go:28-29` (`goldmark` + `extension`). `go mod why -m` confirms the only chain is `pkg/spyglass/lenses/markdown -> goldmark`. Usage is `goldmark.New(goldmark.WithExtensions(extension.GFM))` + `md.Convert`; output is injected as `template.HTML` at `pkg/spyglass/lenses/markdown/markdown.go:117`. Raw HTML stays escaped (no `html.WithUnsafe()`).
- **Changelog vs exposure:** linkify/table/parser fixes land in code paths the GFM extension exercises; URLEscape fixes land on the link-rendering path. Tested old vs new with attribute-injection payloads (`[a](</x%A" onmouseover="alert(1)>)` and variants): quotes are escaped by the renderer in both versions, so the URLEscape bug was correctness (raw space/`<`/invalid UTF-8 in href), not XSS. Table #648 changes only AST `Pos()`, which `Convert` does not expose. No call-site adjustments needed.
- **Build/test:** `go test ./pkg/spyglass/lenses/markdown/` passes at head.

## Open questions

None.

## Dependency followups

No opportunities identified. Examined `github.com/yuin/goldmark v1.8.5 → v1.8.8` (the only module changed; no transitive churn) against our usage in `pkg/spyglass/lenses/markdown/markdown.go`.

- No deprecations added and no exported declarations removed in the range; the pre-existing `ast`/`util` deprecations don't touch us (we don't import those packages).
- The only new exported non-test symbol is `util.IndentWidthN`; the new `IsBlankLine()` methods are on unexported `text` reader types. Neither affects `goldmark.New`, `WithExtensions`, `extension.GFM`, or `Convert`.
- No new feature or default change maps to a call site of ours; the rendering fixes require no code changes.
- goldmark v2 (`github.com/yuin/goldmark/v2`) exists but is a separate module not unlocked by this bump; migrating would be an independent decision, not a followup from this PR.
