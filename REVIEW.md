---
pr: kubernetes-sigs/prow#1133
title: "Add an ai-policy command"
head_sha: 88fe345c66c2486738c6f7d999cef72c91181728
base: main
reviewed_at: 2026-12-16T00:54:43Z
verdict: request-changes
---

# Review

## Verdict

Request changes: the plugin is small, clean, and well-tested, but the summary it posts omits one explicit prohibition from the policy it claims to summarize.

The implementation is straightforward and correct: registration, regex, reply formatting, and tests all look good, and the linked page and anchor resolve. The only substantive problem is content accuracy: the posted bullets leave out that large AI-generated PRs and AI-generated commit messages are not allowed, which is one of the stricter rules in the source guidance and the one most likely to be violated by the people this command targets.

## What this PR does

- Adds a new `ai-policy` generic-comment plugin that replies to `/ai-policy` on PRs and issues.
- Posts a short summary of the Kubernetes AI guidance plus a link to the full policy.
- Optionally tags a single GitHub login supplied after the command (`/ai-policy @user`).
- Registers the plugin in both `plugin-imports` lists so `hook` and `checkconfig` know it.
- Adds table-driven tests for matching, mention extraction, reply content, and non-retriggering.

## Findings

### [should-fix] Posted summary omits the "large AI-generated PRs / commit messages" prohibition
- where: `pkg/plugins/aipolicy/aipolicy.go:46-52`
- concern: The source guidance explicitly says "Large AI generated PRs and AI generated commit messages are not allowed." The posted summary is presented as the policy "in short" but drops that rule, so a reader who only sees the bot comment could reasonably conclude that bulk AI-generated submissions are acceptable. Add a bullet for it; while here, consider strengthening the closing line, since the source states the consequence for the engagement/explanation cases more firmly ("will be closed") than the summary's "may result in".
- excerpt: |
    const policySummary = `- **You are ultimately responsible.** AI tools may help you write a PR or issue, but you must understand all of it and be able to explain it.
    - **Disclose AI use in the description.** For example, including “This PR was written in part with the assistance of generative AI,” is sufficient.
    - **No AI co-authors.** Listing AI tooling as a co-author, co-signing commits using an AI tool, or using the assisted-by, co-developed or similar commit trailer is not allowed.
    - **Verify before you submit.** Do not leave the first review of AI generated changes to the reviewers. Verify the changes (code review, testing, etc.) before submitting.
    - **Engage with reviewers yourself.** When responding to review or issue comments, you must do so without relying solely on AI tools. Reviewers want to engage directly with you, not with generated responses.

    Violation of the AI policy may result in your PR or issue being closed. Repeated violations may result in losing access to the Kubernetes organization.`

### [nit] Code-block examples will trigger the command
- where: `pkg/plugins/aipolicy/aipolicy.go:42`
- concern: The line-anchored regex also matches `/ai-policy` inside a fenced code block. This is a common Prow-command limitation, but it is worth noting because the PR says the plugin will be enabled on `k/website`, where contributors document commands in code blocks; those snippets would make the bot post. Accepting the limitation is fine, but it should be a conscious choice.
- excerpt: |
    var aiPolicyRe = regexp.MustCompile(`(?mi)^/ai-policy(?:[ \t]+@([a-z0-9](?:[a-z0-9-]{0,38})))?[ \t]*$`)

## Checked

- `https://www.kubernetes.dev/docs/guide/contributing/#ai-guidance` returns 200 and the page has an `ai-guidance` anchor.
- The remaining bullets match the current source guidance (responsibility, disclosure, no AI co-authors/trailers, self-review before submitting, direct engagement with reviewers).
- `go test ./pkg/plugins/aipolicy/` passes; `go build ./cmd/hook/... ./cmd/checkconfig` passes.
- `gofmt` and `go vet` report nothing for the new package.
- `plugin-imports` was updated in both copies, so `hook` loads the plugin and `checkconfig`'s `ValidatePluginsUnknown` (which reads the registered help map) will recognize the name.
- Only `created` comments trigger; edits do not repost.
- The reply cannot retrigger the plugin, and the username regex cannot produce team mentions (`@org/team`).

## Open questions

- `/ai-policy @someone` lets any commenter make the bot notify an arbitrary user. `/cc` already allows arbitrary mentions, so this may be acceptable, but should there be any restriction (for example, only the PR/issue author, or only collaborators)?
- The plugin hardcodes Kubernetes-specific guidance while living in generic Prow and being configurable per repo. Is it intended to be enabled outside the Kubernetes org, or should the help text steer maintainers accordingly?
