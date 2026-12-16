---
pr: kubernetes-sigs/prow#1135
title: "cleanup: simplify transfer issue tests by embedding `FakeClient`"
head_sha: 52ac33fc65adf969b0309621ba77114175fe1ea3
base: main
reviewed_at: 2026-12-16T00:27:46Z
verdict: approve
---

# Review

## Verdict

Approve — a behavior-preserving test cleanup that removes forwarding boilerplate and follows an
established pattern in this package.

`testClient` now embeds `*fakegithub.FakeClient`, deleting five hand-written forwarders. The
promoted methods have signatures identical to the deleted ones and to the `githubClient`
interface, while the two meaningful overrides (`GetRepo` and `MutateWithGitHubAppsSupport`) are
kept. Package tests, `go vet`, and `gofmt` are clean, and the diff touches only the test file.

## What this PR does

- Replaces `testClient.fc *fakegithub.FakeClient` with an embedded `*fakegithub.FakeClient`.
- Deletes the boilerplate forwarders for `CreateComment`, `IsMember`, `GetIssue`, `GetPullRequest`, and `UpdatePullRequest`.
- Keeps the custom `GetRepo` (whitespace control-character edge case plus `repoNodeID` injection) and the GraphQL mutation stub.
- Updates the construction site to `&testClient{FakeClient: fc}`.

## Findings

No findings.

## Checked

- Promoted `FakeClient` methods match the deleted forwarders and the `githubClient` interface exactly, so method promotion preserves behavior.
- `Test_transferIssue`'s `&testClient{}` has a nil embedded client, but its only call goes through the overridden `MutateWithGitHubAppsSupport`, which does not dereference it — same safety as the previous nil `fc` field.
- Embedding matches the existing `pinFakeClient` pattern in `pkg/plugins/issue-management/pin-issue_test.go` and other plugin tests.
- `go test -count=1 ./pkg/plugins/issue-management/`, `go vet ./pkg/plugins/issue-management/`, and `gofmt -l` all pass.
- Diff scope is limited to `pkg/plugins/issue-management/transfer-issue_test.go`; no production code changes.

## Open questions

None.
