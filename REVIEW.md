---
pr: kubernetes-sigs/prow#1097
title: "Updates spyglass html lens to properly escape characters"
head_sha: b24a79d379ffa661b558b7f8c5070466b3e8289d
base: main
reviewed_at: 2026-11-26T18:23:24Z
verdict: approve
---

# Review

## Verdict

Approve: escaping the whole payload with `html.EscapeString` is the right fix and makes the `srcdoc` attribute round-trip the artifact byte-for-byte.

The old code escaped only `"`, so any character reference already in the artifact (`&lt;`, `&quot;`) was decoded one level too early when the browser parsed the outer attribute. That is the exact breakage in #1096 (nested `iframe srcdoc` cut short, page blank), and it also silently turned escaped markup in an artifact into real markup. Escaping `&` first, which `html.EscapeString` does, fixes both. The height-notifier script keeps working because it is injected before escaping and is escaped as part of the same string. The change is minimal, has no dependency impact, and the package plus the rest of `pkg/spyglass` test green. The two findings below are adjacent hardening, not regressions.

## What this PR does

- Replaces `strings.ReplaceAll(content, `"`, `&quot;`)` with `html.EscapeString(content)` at `pkg/spyglass/lenses/html/html.go:129`, so `&`, `<`, `>`, `'` and `"` are escaped before the document goes into the `iframe` `srcdoc` attribute.
- Fixes #1096: character references already present in an artifact survive the attribute decode instead of being resolved one level early (the nested `srcdoc="...&quot;..."` case that rendered blank in Spyglass).
- Drops the now-unused `strings` import; `golang.org/x/net/html` was already imported for the tokenizer, so `go.mod`/`go.sum` are untouched.
- Adds a `With character references` test case and regenerates the golden fixtures, whose escaping changes from `&quot;` to `&#34;`/`&lt;`/`&amp;`.

## Findings

### [should-fix] Only the srcdoc payload is escaped; title, description, filename and id still reach the outer page raw

- where: `pkg/spyglass/lenses/html/html.go:131-132`, `pkg/spyglass/lenses/html/template.html:10,16`
- concern: `doc.Title` (the artifact's `<title>` text, entity-decoded by the tokenizer, or the filename) is interpolated into `<h6>{{.Title}}</h6>` and the meta description into `title="%s"` with no escaping, into the deck page itself rather than the sandboxed iframe. A title of `&lt;b&gt;` therefore renders as markup, and a description containing `&quot;` breaks out of the `abbr` attribute. Same class of bug as #1096 on the path this PR leaves alone; pre-existing, so it does not block this change.
- excerpt: |
    if description != "" {
        doc.Title = doc.Title + fmt.Sprintf(` <abbr class="icon material-icons" title="%s">info</abbr>`, description)
    }

    <td ...><h6>{{.Title}}</h6></td>
    <iframe srcdoc="{{.Content}}" title="{{.Filename}}" ... id="{{.ID}}" ...></iframe>

### [nit] The new test pins the escaped spelling, not the round-trip property from the issue

- where: `pkg/spyglass/lenses/html/html_test.go:103-111`
- concern: #1096 asked for "decoding the srcdoc once should give back the original bytes exactly"; the test only compares generated golden fixtures, so the invariant is implied rather than asserted (and the fixtures are produced by the implementation with `UPDATE=true`). I verified the property holds by decoding the rendered `srcdoc` attribute back with `x/net/html`; a one-line assertion would pin it against future regressions.
- excerpt: |
    {
        name: "With character references",
        artifacts: []FakeArtifact{
            {
                path:    "https://s3.internal/bucket/file.html",
                content: []byte(`<body><p>Use &lt;b&gt; for bold</p><iframe srcdoc="<p title=&quot;x&quot;>hi</p>"></iframe></body>`),
            },
        },
    },

## Resolved

- smg247's review comment asked for the trailing comment line to explain why `&` must be escaped instead of restating the call, and for "iframes" → "iframe's". Head `b24a79d` addresses both: the comment now reads "& has to be escaped as well as \", otherwise character references already in the document (e.g. a nested srcdoc's &quot;) are decoded one level too early."

## Checked

- Round-trip holds: rendering an artifact containing `&lt;`, `&gt;`, `&amp;`, `"` and `'` and reading the iframe's `srcdoc` attribute back with `x/net/html` yields exactly `injectHeightNotifier(<original bytes>, id)`.
- `x/net/html.EscapeString` escapes exactly `& ' < > "` and `\r` (as `&#13;`), and documents `UnescapeString(EscapeString(s)) == s`, so nothing is lost and carriage returns are preserved instead of being normalised by the parser.
- The injected notifier script is escaped with the rest of the payload and decodes back verbatim, so `parent.postMessage` height reporting still works.
- The lens uses `text/template`, not `html/template`, so there is no second escaping layer: content is escaped exactly once, after `injectHeightNotifier` and before the template executes.
- Escaping `<`/`>` is safe because they sit in a quoted attribute value: `common.go:138-141` wraps `lens.Body` in `template.HTML` and writes it out untouched, nothing in prow sanitizes or re-parses lens output, and the browser decodes the attribute before parsing the `srcdoc` document, so the iframe receives the identical HTML.
- The only cost is output size: escaping markup and quotes roughly doubles the rendered body for tag-dense HTML (43 KB -> 79 KB on a synthetic sample) - page weight, not rendering behaviour.
- The nested-iframe case from #1096 is now a test; the new golden shows `&amp;quot;` in the outer attribute, i.e. one decode restores the original `&quot;`.
- `rg` over the repo finds `srcdoc` only in this lens, so no sibling lens needs the same treatment. The markdown lens also emits `template.HTML`, but that is outside this PR's scope and unrelated to the escape being changed here.
- `go test ./pkg/spyglass/...` passes, `gofmt -l pkg/spyglass/lenses/html/` and `go vet ./pkg/spyglass/lenses/html/` are clean.
- The `.yaml` fixture extension holding raw HTML (and the stale `./prow/spyglass/...` path in the test's failure message) are pre-existing and unchanged by this PR.

## Open questions

- Do you want the title/description escaping fixed in this PR, since it is the same "escape what the artifact controls" bug and the file is already open, or tracked as a follow-up issue against the html lens?
- Is a golden fixture enough here, or should the test also assert the `srcdoc`-decodes-back-to-original property that #1096 spells out?

## Followups

Recorded 2026-11-30, after #1097 merged as `6dceccd023bddef7f0d2afe6b8302d749132ef84`. Four accepted, one skipped (lens-author documentation in `site/content/en/docs/spyglass/write-a-lens.md`).

### 1. Switch the html lens to html/template (Mode: deliver)

- category: tech-debt
- necessity: should
- where: `pkg/spyglass/lenses/html/html.go:129`, `pkg/spyglass/lenses/html/template.html`
- why: closes the `should-fix` finding that merged unfixed (`Title`, `Filename`, `ID` and the meta description still reach the page raw) and replaces the hand-rolled escape with the standard mechanism; `html/template` treats `srcdoc` as an HTML context (`$GOROOT/src/html/template/attr.go`, `"srcdoc": contentTypeHTML`) and escapes it once with the same spelling as the current code.
- prompt:

```text
In kubernetes-sigs/prow, following PR #1097 ("Updates spyglass html lens to properly escape characters", merged as 6dceccd0), replace the html lens's hand-rolled escaping with html/template.

Context: pkg/spyglass/lenses/html/html.go:129 does `doc.Content = html.EscapeString(doc.Content)` before feeding documents to a text/template that renders `<iframe srcdoc="{{.Content}}">` (pkg/spyglass/lenses/html/template.html:16). Go's html/template understands `srcdoc` as an HTML context ("srcdoc": contentTypeHTML in src/html/template/attr.go) and escapes it exactly once with the same spelling as golang.org/x/net/html.EscapeString. Meanwhile `doc.Title` (rendered as `<h6>{{.Title}}</h6>`) and the meta description (concatenated into `title="%s"` at html.go:131-132) still reach the page unescaped, so a title of `&lt;b&gt;` renders as markup and a description containing `"` breaks out of the abbr attribute.

Tasks:
1. Switch pkg/spyglass/lenses/html/html.go from `text/template` to `html/template`. The package already imports `golang.org/x/net/html` under the name `html`, so alias the stdlib import (e.g. `htmltemplate "html/template"`).
2. Delete the explicit `html.EscapeString` call on `doc.Content`; html/template escapes the srcdoc context, and keeping both would double-escape.
3. Add a `Description` field to the `document` struct, stop building the `<abbr>` markup in Go, and render it from template.html with `{{if .Description}}<abbr class="icon material-icons" title="{{.Description}}">info</abbr>{{end}}` next to the title in the `<h6>`.
4. Keep `Content` a plain string (do not wrap it in `template.HTML`).
5. Regenerate fixtures with `UPDATE=true go test ./pkg/spyglass/lenses/html/... -run TestRenderBody` and review the diff: the srcdoc escaping spelling must be byte-identical to the current goldens.
6. Add test cases proving an artifact `<title>` containing `&lt;b&gt;` and a meta description containing `&quot;` render as escaped text / an intact attribute. Parse `Body()` output with golang.org/x/net/html rather than only comparing goldens.

Acceptance criteria:
- `go test ./pkg/spyglass/...` passes; `gofmt -l` and `go vet` are clean for the package.
- No golden srcdoc line changes spelling versus the merged fixtures.
- A title/description containing `<`, `&` or `"` no longer produces markup in the rendered page, demonstrated by a test.
- The `abbr` markup comes from template.html, not from Go string concatenation.

Scope guard: do not change the iframe sandbox, the height notifier, the filename/ID derivation, or any other lens. If html/template's srcdoc escaping differs from the current goldens in any way, stop and report the diff instead of regenerating fixtures.
```

### 2. Derive the document name from JobPath instead of CanonicalLink (Mode: deliver)

- category: cleanup
- necessity: could
- where: `pkg/spyglass/lenses/html/html.go:90`
- why: with a GCS credentials file deck signs artifact URLs, so `filepath.Base(artifact.CanonicalLink())` returns `report.html?X-Goog-Algorithm=...&X-Goog-Signature=...`; that query string becomes the section heading, the iframe id and the id literal inside the injected notifier script. `StorageArtifact.JobPath()` (`pkg/spyglass/storageartifact.go:123`) already returns the clean path.
- prompt:

```text
In kubernetes-sigs/prow, following PR #1097 (merged as 6dceccd0), derive the html lens's per-document name and ID from the artifact's job path rather than its canonical link.

Context: pkg/spyglass/lenses/html/html.go:90 does `name := filepath.Base(artifact.CanonicalLink())`, and `doc.ID` is `fmt.Sprintf("%s-%d", name, id)`. For storage artifacts the canonical link is a signed URL whenever deck has a GCS credentials file (see opener.SignedURL in pkg/io/opener.go, which calls storage.SignedURL), so filepath.Base yields `report.html?X-Goog-Algorithm=...&X-Goog-Credential=...&X-Goog-Signature=...`. That string becomes the section heading (template.html:10), the iframe's title and id, and the `"id": "%s"` literal inside the injected notifier script (html.go:176). StorageArtifact.JobPath() returns the clean artifact path within the job.

Tasks:
1. Use `filepath.Base(artifact.JobPath())` as the display name when JobPath() is non-empty, falling back to `filepath.Base(artifact.CanonicalLink())` otherwise. Keep the current behaviour for artifacts whose JobPath is empty.
2. Keep `doc.ID` unique per artifact index, as today.
3. Extend the test FakeArtifact with separate path and canonical-link fields (it currently returns one field for both), then add a case where CanonicalLink() is `https://storage.googleapis.com/bucket/file.html?X-Goog-Signature=abc&X-Goog-Expires=1` and JobPath() ends in `file.html`; assert the rendered heading and iframe id contain neither `?` nor `X-Goog-`.

Acceptance criteria:
- `go test ./pkg/spyglass/...` passes; gofmt/go vet clean.
- New test shows a clean name and the existing fixtures are unchanged (regenerate only if the ID derivation legitimately changes).

Scope guard: do not change artifact fetching, the JobPath implementations, the escaping, or other lenses.
```

### 3. Probe the srcdoc invariant and escaping edge cases (Mode: probe)

- category: tests
- necessity: could
- where: `pkg/spyglass/lenses/html/html_test.go:80-175`
- why: #1096 asked for "decoding the srcdoc once should give back the original bytes exactly" and the merged test only pins generated goldens; a probe reaches entity references, CR/CRLF, invalid UTF-8, empty documents and hostile filenames that the goldens never touch.
- prompt:

```text
In kubernetes-sigs/prow, following PR #1097 (merged as 6dceccd0), write throwaway probe tests for the html lens in pkg/spyglass/lenses/html to find real escaping bugs. These tests are a means, not a deliverable.

Context: pkg/spyglass/lenses/html/html.go injects a height notifier into artifact content and then escapes the whole string before it is placed in `<iframe srcdoc="{{.Content}}">` (template.html:16). Escaping currently happens via html.EscapeString; if the "switch to html/template" followup has already landed, probe that version instead. The height notifier script interpolates `doc.ID` (derived from the artifact filename) into a JS string literal.

Exercise at least these behaviours, each by rendering through Lens{}.Body and re-parsing the output with golang.org/x/net/html:
1. Round-trip: the iframe's srcdoc attribute equals injectHeightNotifier(original content, id) byte for byte for content containing `&lt;`, `&gt;`, `&amp;`, `&quot;`, `&#39;`, `&nbsp;`.
2. Literal `"`, `'`, backslash, `\r`, `\r\n`, a multibyte string, a string with an invalid UTF-8 byte, and a NUL byte.
3. Empty artifact, whitespace-only artifact, and the nested `<iframe srcdoc="...&quot;...">` case from issue #1096.
4. Content ending in an unclosed `<!--` comment or an open `<script>` tag, so the notifier is appended inside it.
5. Filenames containing `"`, `<`, `&`, `</script>` and a newline; check the rendered page still has exactly one iframe per artifact, the srcdoc attribute is intact, and the injected script still parses (or at least that the damage is described precisely).
6. Consistency between the iframe's id attribute and the id sent in the postMessage payload.

A real bug is: round-trip broken, artifact markup or entities rendered differently inside the iframe, notifier script syntactically broken or detached from its document, or an id mismatch between the iframe and the message.

Acceptance criteria:
- Every behaviour above is exercised and each result classified as pass or as a real bug with the failing case recorded verbatim.
- If real bugs are found, apply only the minimal fix and report the failing case so it can be turned into a permanent regression test.
- If no real bugs are found, no files are changed.

Scope guard: delete the probe tests before finishing; do not refactor the lens, do not add a generic test harness, do not change escaping semantics beyond a minimal bug fix, and do not touch other lenses.
```

### 4. Drop allow-same-origin from the html lens iframe sandbox (Mode: deliver)

- category: security
- necessity: could
- where: `pkg/spyglass/lenses/html/template.html:16`
- why: `allow-scripts` plus `allow-same-origin` let the framed document remove its own sandbox attribute and reload, so artifact HTML from a PR job currently runs with deck's origin; the notifier only needs `parent.postMessage` and `offsetHeight`, both of which work from an opaque origin. Needs validation against real artifacts before shipping.
- prompt:

```text
In kubernetes-sigs/prow, following PR #1097 (merged as 6dceccd0), evaluate removing allow-same-origin from the html lens iframe sandbox and ship it only if real artifacts still render.

Context: pkg/spyglass/lenses/html/template.html:16 renders `<iframe srcdoc="{{.Content}}" ... sandbox="allow-scripts allow-popups allow-same-origin" ...>`. Per MDN, allow-scripts together with allow-same-origin lets the framed document remove its own sandbox attribute and reload, so the sandbox does not constrain artifact HTML produced by PR jobs: it runs with deck's origin and can reach the parent document. The lens's content only needs: the injected notifier running `parent.postMessage({height, id})`, the `window.self === window.top` identity check, and `document.getElementById("wrapper").offsetHeight`, all of which work in an opaque-origin document. Relative <img>/<link rel=stylesheet> still load, because subresource loads are not origin-checked; relative fetch()/XHR, localStorage and cookies would break.

Tasks:
1. Change the sandbox attribute to `allow-scripts allow-popups`.
2. Build local fixtures that exercise the patterns Spyglass actually serves: a nested `<iframe srcdoc="...">`, a relative <img> and <link rel="stylesheet">, an inline <script>, and document.write. Render them through Lens{}.Body and embed the result in a page that exercises the parent-side message handler from pkg/spyglass/lenses/html/html.ts.
3. Verify in a real browser that the iframe resizes (height message received and iframe id matched) and that the fixture renders; if no browser is available, say so explicitly and do not claim it was verified.
4. Add a test asserting the sandbox attribute value, and document the trade-off: a short comment in template.html and a note wherever the html lens is described for users.
5. In the PR description, state which artifact behaviours now break (relative fetch/XHR, localStorage, cookies) and why that is acceptable.

Acceptance criteria:
- The browser check above passes, or the change is abandoned and the findings are reported instead.
- Spelling out the sandbox attribute value in a test, and the height/resize path is either verified or explicitly called unverified.

Scope guard: do not remove allow-scripts or allow-popups, do not change the escaping, the notifier body, the filename/ID derivation, or other lenses. Do not claim verification you did not perform.
```
