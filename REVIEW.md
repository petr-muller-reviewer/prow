---
pr: kubernetes-sigs/prow#984
title: "deck: fix a panic and retries on GCS errors"
head_sha: 440fb4f15287c02423612c0ee21f3f5bac6ea11d
base: main
reviewed_at: 2026-12-01T22:38:36Z
verdict: request-changes
refresh_log:
  - old_sha: 440fb4f15287c02423612c0ee21f3f5bac6ea11d
    new_sha: 440fb4f15287c02423612c0ee21f3f5bac6ea11d
    summary: "No code changes; recorded one issue comment tagging @petr-muller; no inline comments or reviews."
  - old_sha: 440fb4f15287c02423612c0ee21f3f5bac6ea11d
    new_sha: 440fb4f15287c02423612c0ee21f3f5bac6ea11d
    summary: "No code changes. Recorded Prucek's APPROVED review (2026-12-01) and the lgtm label, plus upodroid's 'bump @cblecker' issue comment (2026-11-24); both findings still stand."
gate:
  decision: hold
  gated_at: 2026-12-02T13:46:16Z
  gated_head_sha: 440fb4f15287c02423612c0ee21f3f5bac6ea11d
  reviewed_head_sha: 440fb4f15287c02423612c0ee21f3f5bac6ea11d
---

# Review

## Gate

**Verdict: HOLD**

The PR is still open at the exact reviewed SHA (`440fb4f`), with no commits since review, and both `should-fix` findings remain in the current code: the lens server can render with another lens's config after a config reorder, and supported presubmit path shapes still map to `unmatched`. Neither gap is a regression — both leave pre-existing behavior in place — but the metrics fix is incomplete for documented/legacy presubmit URLs and the lens guard does not fully close the reload race the PR sets out to fix.

The only reviewer evidence is `Prucek`'s `APPROVED` review, which has an empty body and no inline comments, so it carries no rationale for accepting either gap; no `CHANGES_REQUESTED` review or substantive inline comment exists. Treating that approval as a disposition of my findings would be an inference the review does not support, so the gate stays at hold until each item is fixed or explicitly accepted by the maintainer.

### Gating list

- **Not addressed — verify lens identity after config reload** (`pkg/spyglass/lenses/common/common.go:118-123`, source: `REVIEW.md`). The handler only bounds-checks `request.LensIndex`; an in-range index that names a different lens after a config reorder still passes that lens's config. Deck's own handler already checks `lenses[request.Index].Lens.Name != lensName` (`cmd/deck/main.go:1304-1307`) and the PR documents config drift as the motivation, so the lens server should apply the same name check against `opts.LensName`. Disposition: hold — two-line fix, no compatibility impact.
- **Not addressed — cover existing presubmit URL forms** (`cmd/deck/main.go:277-279`, source: `REVIEW.md`). The simplifier still requires an `<org_repo>` segment and rejects trailing slashes, so `/view/gcs/kubernetes-jenkins/pr-logs/pull/93714/pull-kubernetes-node-e2e/1291409525907132416/` (the legacy layout exercised by `cmd/deck/pr_history_test.go:280-345`) stays `unmatched`. Disposition: hold, but lower stakes — those paths were unmatched before this PR, so merging does not regress them; either add the legacy/trailing-slash shapes or record them as an accepted follow-up.

### Independent merge risk

- No exported Go API changes: every new symbol (`viewBucketPath`, `jobHistoryBucketPath`, `isPermanentStorageError`) is unexported, and no exported signature or struct field changed.
- No configuration, flag, or environment-variable changes; no CRD or wire-format changes.
- Behavioral: missing-resource and `401`/`403`/`404` listing errors now fail fast with one warning instead of exhausting the backoff window (blast radius: every Deck/Spyglass deployment listing GCS/S3 artifacts). Other errors keep retrying. A transient IAM-propagation or token-refresh `403` is no longer retried, so this deserves a release note.
- Behavioral: an out-of-range or mismatched lens index now yields HTTP 400 instead of a panic or a wrong-config render; stale Spyglass iframes after a lens reorder will error until the page is reloaded.
- Metrics: paths previously labeled `unmatched` gain labeled forms; dashboards filtering on `path="unmatched"` will see legacy no-`org_repo` presubmit paths remain there. No routing change.
- No repository skill covers API/config compatibility for this repo; the pass above is a direct diff read against `main` (`ae4792128..440fb4f`).

## Verdict

Request changes for two gaps in the fixes. The lens server still accepts an in-range index that now names a different lens after config reload, and the path simplifier leaves documented presubmit URL forms unmatched. `Prucek`'s approval on 2026-12-01 landed without code changes and does not address either gap.

## What this PR does

- Validates the lens index in Deck and the lens server.
- Extends Deck's request path labels for common job and history routes.
- Stops retrying permanent GCS listing failures while retaining retries for transient errors.

Since previous review:
- No commits or code changes; PR head remains `440fb4f`.
- `upodroid` added an issue comment on 2026-10-07 containing `/cc @petr-muller`; no inline review comments or submitted reviews were added.
- `Prucek` submitted an `APPROVED` review on 2026-12-01T13:22:50Z, recorded against the same head SHA `440fb4f`, and the `lgtm` label is now present. The approval notifier is asking for `michelle192837` to be assigned.
- `upodroid` commented "bump @cblecker" on 2026-11-24; no inline review comments were added.

## Findings

### [should-fix] Verify the lens identity after config reload
- where: `pkg/spyglass/lenses/common/common.go:118-123`
- concern: The new guard rejects indexes that are out of range, but an in-range index can point to a different lens after the config is reordered or replaced. The handler then renders this lens with the other lens's config, so the backend check does not fully protect the config reload race described in the PR; compare the selected config's name with `opts.LensName` as Deck does.
- excerpt: |
    lenses := opts.ConfigGetter().Deck.Spyglass.Lenses
    if request.LensIndex < 0 || request.LensIndex >= len(lenses) {
        writeHTTPError(w, fmt.Errorf("invalid lens index %d, %d lenses are configured", request.LensIndex, len(lenses)), http.StatusBadRequest)
        return
    }
    lensConfig := lenses[request.LensIndex].Lens.Config

### [should-fix] Cover existing presubmit URL forms in the path labels
- where: `cmd/deck/main.go:277-279`
- concern: This only matches pull paths with an `<org_repo>` segment and no trailing slash. The repository documents `/view/gcs/kubernetes-jenkins/pr-logs/pull/93714/pull-kubernetes-node-e2e/1291409525907132416/`, and existing Spyglass cases support the form without an org or repo segment. Those requests still resolve to `unmatched`, so the path metrics fix is incomplete for supported presubmit links.
- excerpt: |
    l("pr-logs",
        l("pull", v("org_repo", v("pr", v("job", v("build"))))),
        l("directory", v("job", v("build")))),

## Checked

- Deck rejects negative, out-of-range, and mismatched lens indexes before proxying.
- The GCS classifier covers missing buckets and objects, plus API 401, 403, and 404 responses; other errors retain the retry path.
- The simplifier tests cover the newly added route shapes without trailing slashes.
- Standards review found no applicable local style violations or clear baseline smells.

## Open questions

- `Prucek` approved without any accompanying code change: is the missing no-`org_repo`/trailing-slash presubmit path form considered out of scope for this PR, or was the coverage gap simply missed?
