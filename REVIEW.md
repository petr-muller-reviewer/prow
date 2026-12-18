---
pr: kubernetes-sigs/prow#871
title: "statusreconciler: decouple reconciliation from config change messages"
head_sha: 70745d2037f48b912a1dcb8f1e460756e2936836
base: main
reviewed_at: 2026-10-01T17:46:20Z
verdict: request-changes
---
# Review

## Verdict

Request changes: the retry exhaustion path marks a failed config transition as reconciled and persists past it. A transient API failure can therefore leave newly required presubmits untriggered permanently, which recreates the issue this PR is intended to fix.

## What this PR does

- Drains config notifications separately from reconciliation and coalesces pending updates.
- Builds each reconciliation delta from the last locally reconciled config instead of trusting the notification's `Before` value.
- Logs config delta delivery timeouts with revision information.
- Retries failed reconciliation and honors `continueOnError` while filtering presubmits.

## Findings

### [blocking] Keep failed transitions eligible for reconciliation
- where: `pkg/statusreconciler/controller.go:223-234`
- concern: After retries are exhausted, `Run` still advances `lastReconciled` and calls `Save()`. If a transient GitHub or ProwJob API error prevents triggering a newly added blocking presubmit for all attempts, the next config delta starts from a config that already contains that job, so the presubmit is never retried. The issue spec requires advancing only after relevant work succeeds.
- excerpt: |
    if err := c.reconcileWithRetry(ctx, delta, log); err != nil {
        if ctx.Err() != nil {
            // Preserve the baseline when shutdown interrupts retries.
            continue
        }
        // Advance the baseline even on failure to unblock later config changes.
        log.WithError(err).Error("Giving up reconciling statuses after retries; skipping this transition to avoid blocking later config changes")
    }
    reconciled := after
    lastReconciled = &reconciled
    log.WithField("duration", fmt.Sprintf("%v", time.Since(start))).Info("Statuses reconciled")
    c.statusClient.Save()

### [nit] Share the config loader in the new tests
- where: `pkg/statusreconciler/controller_test.go:1352-1363,1446-1457`
- concern: Both new controller tests duplicate the same YAML unmarshalling and presubmit-regex setup closure. A shared test helper would keep this setup in one place.
- excerpt: |
    mustConfig := func(data string) config.Config {
        var c config.Config
        if err := yaml.Unmarshal([]byte(data), &c); err != nil {
            t.Fatalf("could not unmarshal config: %v", err)
        }
        for _, presubmits := range c.PresubmitsStatic {
            if err := config.SetPresubmitRegexes(presubmits); err != nil {
                t.Fatalf("could not set presubmit regexes: %v", err)
            }
        }
        return c
    }

## Checked

- The controller now ignores a missed delta's `Before` value when forming later transitions.
- The config agent emits a warning with old and new revision fields when a subscriber times out.
- `continueOnError` is applied to changed-file filtering failures.
- `CONTRIBUTING.md` contains no local code style rules beyond generic Kubernetes contribution references.

## Open questions

- Could the recovery test exercise a real `config.Agent.Set()` delivery timeout while reconciliation is busy, including an assertion on the timeout warning?
