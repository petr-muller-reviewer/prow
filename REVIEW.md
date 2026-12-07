---
pr: kubernetes-sigs/prow#1001
title: "docs: generate the metrics reference from Go declarations"
head_sha: 776fa0fffcad88dd8b9c0340da0551c28f8c70d5
base: main
reviewed_at: 2026-12-07T11:45:51Z
verdict: request-changes
gate:
  decision: hold
  gated_at: 2026-12-07T11:47:24Z
  gated_head_sha: 776fa0fffcad88dd8b9c0340da0551c28f8c70d5
  reviewed_head_sha: 776fa0fffcad88dd8b9c0340da0551c28f8c70d5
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
  - old_sha: 5170fab228686fa1768bdfc188d37a79986d99f3
    new_sha: 776fa0fffcad88dd8b9c0340da0551c28f8c70d5
    at: 2026-12-07T11:45:51Z
    summary: "Rebased onto 27c2bdc and regenerated the metrics page; the stale-base finding is resolved, while the operator-context should-fix remains."
---

# Review

## Gate

**Decision: hold**

The help-text concern is addressed and the generated page is now current after the rebase onto `27c2bdc`. The remaining gating concern is the unaddressed operator-context loss in `site/content/en/docs/metrics/_index.md`: Tide descriptions are less precise than the handcrafted table, component mappings are gone, and `prow_config_static_job_definition` is absent from the generated table despite being declared with a Gauge type and `type` label. Hold until that information is restored or a maintainer explicitly accepts the documentation regression.

### Findings disposition

- **Not addressed — REVIEW.md, “Preserve operator context from the handcrafted reference”** (`site/content/en/docs/metrics/_index.md:121`): The generated Tide descriptions are materially less precise than the replaced handcrafted rows, and the `prow_config_static_job_definition` row is still absent even though `pkg/config/agent.go:34` declares a Gauge with a `type` label. Recommended disposition: hold; restore the richer wording and metric metadata, or record maintainer acceptance of the loss.
- **Addressed — REVIEW.md, “Require help text for every generated metric row”** (`hack/gen-prow-documented/metrics.go:304-312`): `parseMetric` now rejects missing, empty, or whitespace-only `Help`; `pkg/jira/metrics.go:33` and `pkg/metrics/prowjobs/collector.go:118` declare descriptions; the generated rows are populated.
- **Addressed — REVIEW.md, “Regenerate the metrics reference against the current base”**: The branch is based on `27c2bdc`, and the regenerated page includes the updated `prow_configmap_size_bytes` source link.

### Independent merge risk

- **API:** None. No exported Go symbols, CRDs, protobuf definitions, or generated clients change.
- **Configuration:** None. No flags, defaults, config schema, or environment variables change.
- **Behavioral output:** The two runtime edits add `Help` metadata for `jira_request_duration_seconds` and `prow_job_runtime_seconds`; `/metrics` HELP lines change for every Prow deployment exposing those metrics, while names, types, labels, and values stay unchanged.
- **Tooling:** `gen-prow-documented` now fails on any scanned metric declaration with missing or blank help. This affects maintainers running code generation, not deployed Prow instances, and is intentional and unit-tested.

### Gating list

- Unaddressed should-fix in `site/content/en/docs/metrics/_index.md`: restore Tide interpretation details, component mappings, and static-job metric metadata, or obtain explicit acceptance.

## Verdict

Request changes. The help-text issue is resolved, and the generated page has been refreshed after rebasing onto `27c2bdc`. The remaining should-fix is operator context lost from the handcrafted reference. Deployment risk is low because the change affects documentation tooling and generated docs, not deployed Prow behavior.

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

**Since previous review (2026-12-07):**

- The head moved from `5170fab228686fa1768bdfc188d37a79986d99f3` to `776fa0fffcad88dd8b9c0340da0551c28f8c70d5` by rebasing the single feature commit onto `27c2bdc`.
- The regenerated page changed by one line: `prow_configmap_size_bytes` now links to `pkg/plugins/plugins.go#L580`, reflecting the rebased source.
- No issue comments, inline comments, or reviews were added since the previous refresh.

## Findings

### [should-fix] Preserve operator context from the handcrafted reference
- where: `site/content/en/docs/metrics/_index.md:11`, `site/content/en/docs/metrics/_index.md:121`, `site/content/en/docs/metrics/_index.md:157`
- concern: Replacing the handcrafted table loses useful information: Tide descriptions no longer explain pagination, inclusion of partial results in PR counts and error counts, or the completeness ratio's latest nonempty search cycle; source-package links replace component mappings such as Hook and Plank/Jenkins-Operator. The `prow_config_static_job_definition` row also disappears because its `prometheus.NewDesc` declaration is unsupported by the extractor, losing its explicit Gauge type and `type` label even though its explanatory section survives. Preserve the richer Tide wording in Go Help, retain component mappings in surrounding guidance, and document the static-job metric's type and label outside the generated table or extend extraction to cover it.
- excerpt: |
    | [pkg/tide](https://github.com/kubernetes-sigs/prow/blob/main/pkg/tide/tide.go#L347) | Gauge | `tide_pool_completeness_ratio` | controller | Fraction of query shards that completed fully. |
    | [pkg/tide](https://github.com/kubernetes-sigs/prow/blob/main/pkg/tide/tide.go#L308) | Histogram | `tide_query_duration_seconds` | controller, result | Duration of individual Tide GitHub search queries per shard. |
    | [pkg/tide](https://github.com/kubernetes-sigs/prow/blob/main/pkg/tide/tide.go#L316) | Histogram | `tide_query_prs_returned` | controller | Number of PRs returned per Tide query shard. |

## Resolved

### Regenerate the metrics reference against the current base
- resolved in: `776fa0fffcad88dd8b9c0340da0551c28f8c70d5`
- note: The feature commit was rebased onto `27c2bdc` and the generated page was refreshed; the only change from the previous head is the updated `prow_configmap_size_bytes` source link.

### Require help text for every generated metric row
- resolved in: `5170fab228686fa1768bdfc188d37a79986d99f3`
- note: `parseMetric` now returns `empty metric help` for missing, empty, or whitespace-only `Help`. `pkg/jira/metrics.go` and `pkg/metrics/prowjobs/collector.go` declare descriptions, the regenerated rows contain them, and tests cover all three rejection cases.

## Checked

- The `8c27c2d..5170fab` diff was inspected directly: 57 insertions and 2 deletions across the parser, tests, two metric declarations, and the generated page.
- The rebased head still changes the same seven files against `27c2bdc` (1,046 insertions, 59 deletions); comparing it with `5170fab` shows only the base update and one regenerated metrics link.
- Static aliases, constructor variants, runtime HTTP helper exclusions, sorting, source links, and codegen check integration were reviewed.
- Tests cover aliases, dynamic definitions, escaping, markers, idempotent generation, and missing/empty/whitespace help; `go test ./hack/gen-prow-documented` passes locally.
- Deployment review found no configuration, dependency, or resource changes; the two runtime-source edits only add metric help text, so deployment risk is low.
- No repository-specific code standards were found in `CONTRIBUTING.md`.
- Compared the handcrafted metrics page at `8c27c2d^` with `8c27c2d`: the main table expands from 48 unique metric names to 105, but drops the static-job metric row and some operator context. This comparison used static inspection; no tests were run.

## Open questions

- Should the extractor's supported static declaration forms be documented so maintainers know how to extend it when new metric declaration patterns appear?

## Followups

Accepted 3 followups; 0 skipped. Followup 1 is the current `/review:gate` hold for PR #1001.

### should: Restore operator context in the generated metrics reference
- category: docs
- where: `site/content/en/docs/metrics/_index.md:121`, `pkg/tide/tide.go:304-352`, `pkg/config/agent.go:34`
- necessity: should
- mode: deliver
- source: REVIEW.md, “[should-fix] Preserve operator context from the handcrafted reference”
- why: This is the only unresolved review finding and drives the gate hold. Merging without it permanently drops Tide semantics, component ownership guidance, and the static-job metric metadata.

```text
In kubernetes-sigs/prow, following PR #1001 — "docs: generate the metrics reference from Go declarations" — restore the operator-facing context lost when the handcrafted metrics table was replaced by generated output.

Context:
- The generated Tide rows at site/content/en/docs/metrics/_index.md:121 and nearby lose details from the handcrafted table: tide_query_duration_seconds no longer mentions pagination; tide_query_prs_returned no longer mentions partial results; tide_query_errors_total no longer mentions partial-result queries; tide_pool_completeness_ratio no longer explains the latest nonempty search cycle.
- The handcrafted table mapped metrics to components such as Hook and Plank/Jenkins-Operator; the generated table links only to source packages.
- prow_config_static_job_definition is declared at pkg/config/agent.go:34 via prometheus.NewDesc as a Gauge with a type label, but it is absent from the generated table.

Task:
1. Update the Tide Help strings in pkg/tide/tide.go to preserve the more precise semantics from the handcrafted page, then regenerate the metrics reference.
2. Add durable component ownership guidance around the generated table so readers can still map metrics to Hook, Plank/Jenkins-Operator, and other components.
3. Document prow_config_static_job_definition with its Gauge type and type label, either in a dedicated note outside the generated block or by extending extraction. Keep the generated-section markers intact.

Acceptance criteria:
- The regenerated page includes the richer Tide wording.
- Component ownership context is present and consistent with the handcrafted table.
- prow_config_static_job_definition documents both its Gauge type and type label.
- Running the repository's metrics generation and verification leaves no diff.

Scope guard:
- Do not change metric behavior, names, or labels.
- Do not make unrelated generator refactors.
- Do not re-litigate the PR review.
```

### could: Teach gen-prow-documented to extract `prometheus.NewDesc`
- category: tech-debt
- where: `hack/gen-prow-documented/metrics.go`, `hack/gen-prow-documented/metrics_test.go`, `pkg/config/agent.go:34`
- necessity: could
- mode: deliver
- source: REVIEW.md, “[should-fix] Preserve operator context from the handcrafted reference”; Open question about supported declaration forms
- why: The extractor currently recognizes only Counter/Gauge/Histogram/Summary constructors, so collector metrics declared with NewDesc are silently skipped. Documenting the static-job metric by hand fixes today's gap but leaves the same hole for future collectors.

```text
In kubernetes-sigs/prow, following PR #1001 — "docs: generate the metrics reference from Go declarations" — extend hack/gen-prow-documented to recognize collector-style prometheus.NewDesc declarations and include them in site/content/en/docs/metrics/_index.md.

Context:
- pkg/config/agent.go:34 declares prow_config_static_job_definition via prometheus.NewDesc(name, help, []string{"type"}, nil).
- The extractor currently visits only NewCounter, NewGauge, NewHistogram, and NewSummary constructor calls, so this metric is skipped.
- NewDesc does not encode whether the metric is a Gauge, Counter, or Histogram, so the generator needs an explicit, maintainable way to determine the type instead of guessing.

Task:
1. Extend the AST parsing in hack/gen-prow-documented/metrics.go to recognize prometheus.NewDesc, including package aliases and resolvable factory forms.
2. Define how the generator determines metric type for NewDesc declarations. Prefer a small explicit metadata or registration mechanism over inference. If the type cannot be determined reliably, fail with a clear error or document and skip the metric rather than emitting a misleading row.
3. Add table-driven tests in metrics_test.go covering name, help, labels, aliases, type resolution, and unsupported forms.
4. Regenerate the metrics page and confirm prow_config_static_job_definition appears with the correct Gauge type and type label.

Acceptance criteria:
- The new tests pass.
- The regenerated page includes prow_config_static_job_definition with correct type and labels.
- Metrics generation and verification produce no diff.
- Runtime metric behavior is unchanged.

Scope guard:
- Do not change Prometheus collector behavior or metric names.
- Do not redesign unrelated parser forms or the documentation layout.
- Keep the change focused on NewDesc and its type metadata.
```

### could: Document gen-prow-documented supported forms and extension path
- category: docs
- where: `hack/gen-prow-documented/`
- necessity: could
- mode: deliver
- source: REVIEW.md, Open questions
- why: Maintainers have no guide to which Prometheus declaration forms the extractor understands or how to extend it. That gap becomes more visible as explicit type metadata is added for NewDesc support.

```text
In kubernetes-sigs/prow, following PR #1001 — "docs: generate the metrics reference from Go declarations" — document how hack/gen-prow-documented extracts metrics and how maintainers should extend it.

Task:
1. Add a concise maintainer-facing README.md under hack/gen-prow-documented/.
2. Document the generated page and markers, the generation/verification commands, supported import and constructor forms, how aliases and factory calls are resolved, how metric type is determined, and unsupported forms such as dot imports or non-literal options.
3. Describe the exact steps for adding support for a new Prometheus declaration form: where the AST visitor and parser live, what tests to add, how to update type metadata, and how to regenerate and verify the page.
4. Write the document against the codebase at execution time. If NewDesc support has not landed yet, list it as unsupported and note the planned extension instead of documenting behavior that does not exist.

Acceptance criteria:
- A maintainer can follow the document to add a new supported declaration form.
- Every referenced command and path exists in the repository.
- The documented supported/unsupported forms match the implementation.

Scope guard:
- Do not change extractor behavior in this followup.
- Do not duplicate the full generated metrics table in the document.
- Keep the guide maintainer-focused and concise.
```
