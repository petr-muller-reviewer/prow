---
pr: kubernetes-sigs/prow#1001
title: "docs: generate the metrics reference from Go declarations"
head_sha: 5170fab228686fa1768bdfc188d37a79986d99f3
base: main
reviewed_at: 2026-12-02T13:47:44Z
verdict: request-changes
gate:
  decision: hold
  gated_at: 2026-12-02T14:23:57Z
  gated_head_sha: 5170fab228686fa1768bdfc188d37a79986d99f3
  reviewed_head_sha: 5170fab228686fa1768bdfc188d37a79986d99f3
refresh_log:
  - old_sha: 7a209d855110d9c9a13b66c418a93d2cdd29c75e
    new_sha: 7a209d855110d9c9a13b66c418a93d2cdd29c75e
    at: 2026-10-15T23:14:23Z
    summary: "No code changes; kubernetes-prow[bot] commented that the PR needs rebase."
  - old_sha: 7a209d855110d9c9a13b66c418a93d2cdd29c75e
    new_sha: 8c27c2ddf45c23ccbd2e89c3382ef82c42cb0d0b
    at: 2026-10-21T14:00:32Z
    summary: "PR branch updated onto main; generator unchanged and the missing-help finding remains."
  - old_sha: 8c27c2ddf45c23ccbd2e89c3382ef82c42cb0d0b
    new_sha: 8c27c2ddf45c23ccbd2e89c3382ef82c42cb0d0b
    at: 2026-11-11T11:47:49Z
    summary: "No code changes; incorporated petr-muller's help-text comment and recorded documentation losses identified in the local follow-up comparison."
  - old_sha: 8c27c2ddf45c23ccbd2e89c3382ef82c42cb0d0b
    new_sha: 5170fab228686fa1768bdfc188d37a79986d99f3
    at: 2026-12-02T13:47:44Z
    summary: "Help-text requirement implemented with missing/empty/whitespace validation, two declarations described, tests added, and docs regenerated; required codegen check now fails against the advanced base."
---

# Review

## Gate

**Decision: hold**

The help-text concern is addressed at `5170fab228686fa1768bdfc188d37a79986d99f3`: the generator rejects absent or blank help, both previously silent metrics now have descriptions, and the tests cover missing, empty, and whitespace-only values. The replacement documentation still loses operator-facing context from the handcrafted page, however, and the generated page was produced from the older `61402617b` tree while the PR base is now `14b3a13`. Hold until the page is regenerated against the current base and the operator-context losses are restored or explicitly accepted by a maintainer.

### Findings disposition

- **Addressed — REVIEW.md, “Require help text for every generated metric row”** (`hack/gen-prow-documented/metrics.go:304-312`): `parseMetric` now returns `empty metric help` for missing, empty, or whitespace-only `Help`; `pkg/jira/metrics.go:33` and `pkg/metrics/prowjobs/collector.go:118` declare descriptions; the generated rows are populated.
- **Not addressed — REVIEW.md, “Preserve operator context from the handcrafted reference”** (`site/content/en/docs/metrics/_index.md:121`): The generated Tide descriptions are materially less precise than the replaced handcrafted rows, and the `prow_config_static_job_definition` row is still absent even though `pkg/config/agent.go:34` declares a Gauge with a `type` label. Recommended disposition: hold; restore the richer wording and metric metadata, or record maintainer acceptance of the loss.
- **Borderline — REVIEW.md, “Regenerate the metrics reference against the current base”** (`site/content/en/docs/metrics/_index.md`): The branch is based on `61402617b`, while the PR base has advanced to `14b3a13`; the committed generated page therefore reflects the older tree. Recommended disposition: rebase and regenerate before merge; this is a mechanical freshness issue, not an architectural risk.

### Independent merge risk

- **API:** None. No exported Go symbols, CRDs, protobuf definitions, or generated clients change.
- **Configuration:** None. No flags, defaults, config schema, or environment variables change.
- **Behavioral output:** The two runtime edits add `Help` metadata for `jira_request_duration_seconds` and `prow_job_runtime_seconds`; `/metrics` HELP lines change for every Prow deployment exposing those metrics, while names, types, labels, and values stay unchanged.
- **Tooling:** `gen-prow-documented` now fails on any scanned metric declaration with missing or blank help. This affects maintainers running code generation, not deployed Prow instances, and is intentional and unit-tested.

### Gating list

- Unaddressed should-fix in `site/content/en/docs/metrics/_index.md`: restore Tide interpretation details, component mappings, and static-job metric metadata, or obtain explicit acceptance.
- Generated page is based on `61402617b` rather than the current `14b3a13` base; rebase and regenerate it before merge.

## Verdict

Request changes. The previously blocking help-text issue is resolved at `5170fab228686fa1768bdfc188d37a79986d99f3`, but regeneration now fails the required codegen check against the advanced base. A follow-up comparison also found that the replacement still loses operator context from the handcrafted reference. Deployment risk is low because the change affects documentation tooling and generated docs, not deployed Prow behavior.

## What this PR does

- Parses Prometheus declarations under `cmd/` and `pkg/` to build a metrics reference.
- Resolves static names, labels, and help values, then sorts and links rows to their source definitions.
- Preserves surrounding guidance and documents HTTP helper and exporter metrics separately.
- Adds the metrics page to code generation and verification.

**Since previous review:**

- The PR head advanced from `7a209d855110d9c9a13b66c418a93d2cdd29c75e` to `8c27c2ddf45c23ccbd2e89c3382ef82c42cb0d0b` while updating onto `main`. The old-to-new history spans 36 commits, but only the existing feature commit is ahead of current `main`; the current PR diff remains the same five files, with no changes to the generator implementation.
- The generated documentation has updated source line links for `cmd/sinker`; the two empty descriptions remain. No new reviews, inline comments, or issue comments were added, and the PR remains open.

**Since previous review (2026-11-11):**

- No code changes: the PR remains open at `8c27c2ddf45c23ccbd2e89c3382ef82c42cb0d0b`.
- @petr-muller added an inline comment at `2026-11-11T11:28:10Z` on `hack/gen-prow-documented/metrics.go:307`, requesting nonempty help validation and descriptions for the two exceptions, then submitted a COMMENTED review at `2026-11-11T11:33:18Z`. This reinforces the existing blocking finding; there are no new issue comments.
- The local follow-up comparison found lost Tide interpretation details, component ownership mappings, and static-job metric metadata. These are recorded below as a should-fix finding; the static-job operational guidance, replica warning, Pushgateway explanation, and monitoring link are preserved.

**Since previous review (2026-12-02):**

- The branch was force-rebuilt: `8c27c2ddf45c23ccbd2e89c3382ef82c42cb0d0b` is no longer an ancestor of `5170fab228686fa1768bdfc188d37a79986d99f3`; the head is one amended commit on `61402617b`. The PR base has since advanced to `14b3a13`.
- The help-text finding is addressed: the generator rejects missing, empty, and whitespace-only help; `jira_request_duration_seconds` and `prow_job_runtime_seconds` gained descriptions; regenerated rows show both. Tests add all three rejection cases.
- @Prucek replied “Updated, thanks!” and submitted a COMMENTED review at `2026-12-02T12:44:19Z`. The required `pull-prow-verify-lint` check then failed at `12:46:55Z` with “out of date codegen files,” and @petr-muller repeated that at `13:36:40Z`.

## Findings

### [blocking] Regenerate the metrics reference against the current base
- where: `site/content/en/docs/metrics/_index.md`, `hack/make-rules/verify/codegen.sh:25`
- concern: The required `pull-prow-verify-lint` job fails at `5170fab` with “out of date codegen files.” The commit is based on `61402617b`, but the PR base is now `14b3a13`; source links and metric content can drift when `main` moves. Rebase and run `make update-codegen`, then push the regenerated page so the verifier is green.

### [should-fix] Preserve operator context from the handcrafted reference
- where: `site/content/en/docs/metrics/_index.md:11`, `site/content/en/docs/metrics/_index.md:121`, `site/content/en/docs/metrics/_index.md:157`
- concern: Replacing the handcrafted table loses useful information: Tide descriptions no longer explain pagination, inclusion of partial results in PR counts and error counts, or the completeness ratio's latest nonempty search cycle; source-package links replace component mappings such as Hook and Plank/Jenkins-Operator. The `prow_config_static_job_definition` row also disappears because its `prometheus.NewDesc` declaration is unsupported by the extractor, losing its explicit Gauge type and `type` label even though its explanatory section survives. Preserve the richer Tide wording in Go Help, retain component mappings in surrounding guidance, and document the static-job metric's type and label outside the generated table or extend extraction to cover it.
- excerpt: |
    | [pkg/tide](https://github.com/kubernetes-sigs/prow/blob/main/pkg/tide/tide.go#L347) | Gauge | `tide_pool_completeness_ratio` | controller | Fraction of query shards that completed fully. |
    | [pkg/tide](https://github.com/kubernetes-sigs/prow/blob/main/pkg/tide/tide.go#L308) | Histogram | `tide_query_duration_seconds` | controller, result | Duration of individual Tide GitHub search queries per shard. |
    | [pkg/tide](https://github.com/kubernetes-sigs/prow/blob/main/pkg/tide/tide.go#L316) | Histogram | `tide_query_prs_returned` | controller | Number of PRs returned per Tide query shard. |

## Resolved

### Require help text for every generated metric row
- resolved in: `5170fab228686fa1768bdfc188d37a79986d99f3`
- note: `parseMetric` now returns `empty metric help` for missing, empty, or whitespace-only `Help`. `pkg/jira/metrics.go` and `pkg/metrics/prowjobs/collector.go` declare descriptions, the regenerated rows contain them, and tests cover all three rejection cases.

## Checked

- The `8c27c2d..5170fab` diff was inspected directly: 57 insertions and 2 deletions across the parser, tests, two metric declarations, and the generated page.
- Static aliases, constructor variants, runtime HTTP helper exclusions, sorting, source links, and codegen check integration were reviewed.
- Tests cover aliases, dynamic definitions, escaping, markers, idempotent generation, and missing/empty/whitespace help; `go test ./hack/gen-prow-documented` passes locally.
- Deployment review found no configuration, dependency, or resource changes; the two runtime-source edits only add metric help text, so deployment risk is low.
- No repository-specific code standards were found in `CONTRIBUTING.md`.
- Compared the handcrafted metrics page at `8c27c2d^` with `8c27c2d`: the main table expands from 48 unique metric names to 105, but drops the static-job metric row and some operator context. This comparison used static inspection; no tests were run.

## Open questions

- Should the extractor's supported static declaration forms be documented so maintainers know how to extend it when new metric declaration patterns appear?
