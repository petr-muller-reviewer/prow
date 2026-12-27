---
pr: kubernetes-sigs/prow#1028
title: "secretutil: censor the values inside JSON and INI secrets"
head_sha: 64dfcfc066db22c2825005f7e4a82d905e2db809
base: main
reviewed_at: 2026-12-27T00:45:38Z
verdict: request-changes
refresh_log:
  - at: 2026-11-16T23:38:54Z
    old_sha: 365526a1b1483fb958bbcb2e74d9541c084ca79c
    new_sha: 83a46404ed6ae541d7825d8b4f9191400c475ff3
    summary: Content-identical re-commit (same parent and tree; only "Fixes #939" dropped from the message). No code change, no review activity; all findings stand.
  - at: 2026-12-27T00:45:38Z
    old_sha: 83a46404ed6ae541d7825d8b4f9191400c475ff3
    new_sha: 64dfcfc066db22c2825005f7e4a82d905e2db809
    summary: Full re-review after the force-pushed rewrite. Extraction is now gated by sensitive-key heuristics; the base64-padding blocker and JSON fall-through are fixed, the ordering blocker persists, and new over/under-censoring edges are recorded.
---

# Review

## Verdict

Request changes: the rewrite fixes the base64-padding blocker, but the longer-secret ordering leak still reproduces and the new sensitive-key gate leaves the core #939 case open.

The force-pushed head replaces extract-all semantics with key-filtered extraction. That fixes the two most disruptive over-censoring reports (base64 `=` padding and GCP metadata), and the sidecar tests that failed on the previous revision now pass. But the prior blocking ordering defect is unchanged and is now nondeterministic because JSON map iteration feeds registration order. More fundamentally, the new gate only protects values whose key contains one of eight substrings, so a secret stored under an ordinary key still leaks when printed alone — the exact scenario #939 asked to fix, and the test suite now codifies that leak. URL-valued credentials, single-line INI secrets, top-level arrays, multi-line values, and short values each add a distinct over- or under-censoring edge. The design needs another pass before merge.

## What this PR does

- Expands JSON objects/arrays and INI documents inside `Refresh`, registering values stored under keys matching `secret`, `token`, `pass`, `pwd`, `key`, `auth`, `cred`, or `private`.
- Skips empty and http(s) URL values, requires INI input to have a section header or at least two keys, and always keeps the whole secret registered.
- Applies the existing trim, base64, minimum-length, and `true`/`false` handling to extracted values, covering sidecar and in-process censoring.
- Rewrites `TestReloadingCensorerStructuredSecrets` for the new contract, including dockerconfigjson, GCP service account, and base64-token cases.
- Re-reviewed at `64dfcfc066db` after the force-push; this replaces the extract-all implementation reviewed at `83a46404ed6a`.

## Findings

### [blocking] Extracted values still suppress longer secret matches
- where: `pkg/secretutil/censor.go:144-153` (registration at `104-132`, map iteration at `208-211`)
- concern: Confirmed by public-API probes, and unchanged from the previous review's first blocker. `Refresh({"password":"abc"}, "abcdefghi")` censors `abcdefghi` to `XXXdefghi`, exposing the suffix of a previously protected secret, because `bytereplacer` uses registration order rather than longest match. Within one JSON object the result is nondeterministic: with `{"password":"abc","secret":"abcdefghi"}`, 5 of 6 probe runs produced `XXXdefghi`. Register longer values before their substrings (or sort expanded values by descending length) and add regression coverage for both cross-secret and intra-object overlaps.
- excerpt: |
    for _, secret := range secrets {
    	expanded = append(expanded, secret)
    	if values, ok := jsonSensitiveValues(secret); ok {
    		expanded = append(expanded, values...)
    	} else {
    		expanded = append(expanded, iniSensitiveValues(secret)...)
    	}
    }

### [blocking] The sensitive-key gate leaves the #939 leak open for arbitrary keys
- where: `pkg/secretutil/censor.go:157-171`, `208-214`, `247`; test at `pkg/secretutil/censor_test.go:246-249`
- concern: Issue #939 asks for generic extraction and explicitly says "No need to hardcode key names", but the implementation only extracts values whose key contains one of eight substrings. A secret such as `{"a":"s3cretvalue"}` (or keys like `config`, `data`, `webhook`, `foo`) still leaks when a job prints the value alone, and the test at `censor_test.go:246-249` codifies that leak by expecting `s3cretvalue` to stay visible. The PR therefore fixes #939 only for keys that happen to match. Extract all string values and address over-censoring separately (for example, a minimum length for extracted values), or get explicit maintainer agreement that the heuristic is the intended contract and narrow the issue.
- excerpt: |
    var sensitiveKeyParts = []string{"secret", "token", "pass", "pwd", "key", "auth", "cred", "private"}

    func sensitiveKey(key string) bool {
    	key = strings.ToLower(key)
    	for _, part := range sensitiveKeyParts {
    		if strings.Contains(key, part) {
    		return true
    		}
    	}
    	return false
    }

### [should-fix] URL-valued secrets are excluded from extraction
- where: `pkg/secretutil/censor.go:173-178`
- concern: `sensitiveValue` drops every http(s) value so GCP `token_uri`/`auth_uri` stay readable, but URL-shaped credentials are common. Probes show `{"token":"https://hooks.slack.com/services/T000/B000/XXXX"}` and `{"password":"https://user:pass@example.com"}` leak the URL when it is printed alone. Narrow the exclusion to known metadata fields (for example `*_uri`) or to URLs without userinfo or credential-like query/path components, and add a regression case.
- excerpt: |
    func sensitiveValue(value string) bool {
    	value = strings.TrimSpace(value)
    	return value != "" && !strings.HasPrefix(value, "https://") && !strings.HasPrefix(value, "http://")
    }

### [should-fix] Multi-line secret values leak line by line
- where: `pkg/secretutil/censor.go:198-203`; test at `pkg/secretutil/censor_test.go:258-261`
- concern: Only the whole decoded string is registered, so a job that prints one line of a multi-line secret leaks it. The GCP test defines a `private_key` whose body contains `MIIEv` and explicitly expects `MIIEv` to remain visible; a probe confirms the bare line is uncensored while the full decoded PEM is masked. Register non-empty lines of extracted values (at least for PEM-like material) and change the test to assert that key material is censored.
- excerpt: |
    case string:
    	if sensitive && sensitiveValue(typed) {
    		values = append(values, typed)
    	}

### [should-fix] Single-line INI/env secrets are no longer expanded
- where: `pkg/secretutil/censor.go:218-238`
- concern: The new shape check requires a section header or at least two keys, so a one-line secret such as `aws_secret_access_key = wJalrXUtnFEMI/K7MDENG` is not extracted and the bare value leaks (probe). The previous revision handled it. Reject base64 padding more narrowly (for example, when the text after `=` is only padding, or the whole line is valid base64) instead of dropping every single-line `key = value` secret, and add a one-line sensitive-key case.
- excerpt: |
    if keys == 0 || (sections == 0 && keys < 2) {
    	return nil
    }

### [should-fix] Substring key matching over-censors ordinary fields
- where: `pkg/secretutil/censor.go:157-170`
- concern: `strings.Contains` matches common words. Probes show `{"author":"Ernest Hemingway"}`, `{"monkey":"business"}`, and `{"compass":"north"}` censor those ordinary values, and the GCP test itself expects the `private_key_id` identifier `abc123def456` to be masked despite its "identifiers ... are not" name. pavan3401 also reports `auth_type=basic` and `key_algorithm=rsa` redacting unrelated log text. Use token-boundary or exact-ish matching (split keys on `_`/`-` and case transitions) and add false-positive cases; this is the same over-censoring class the rewrite set out to fix.
- excerpt: |
    for _, part := range sensitiveKeyParts {
    	if strings.Contains(key, part) {
    		return true
    	}
    }

### [should-fix] Short extracted values over-censor at the default minimum length
- where: `pkg/secretutil/censor.go:120-128`, `144-153`
- concern: Extracted values pass through `minimum_secret_length`, which defaults to 0, so `{"key":"a"}` registers `a` and turns every `a` in logs and artifacts into `X`, and `{"token":"abc"}` masks every `abc` (probes). The key filter does not prevent this. Consider a separate minimum length for extracted values (pavan3401 suggested 8) or skip values too short to be meaningful credentials, and document the tradeoff.
- excerpt: |
    if len(secret) < c.minimumSecretLength {
    	// Skip secrets that are shorter than the minimum length
    	continue
    }

### [should-fix] Top-level JSON arrays are not extracted
- where: `pkg/secretutil/censor.go:181-215`
- concern: The doc says "JSON object or array", but `walk(parsed, false)` means a top-level array starts with sensitivity false and its string items inherit it: `["AKIAEXAMPLE","wJalrXUtnFEMI"]` yields no extracted values (probe). Arrays only work when nested under a sensitive key. Start top-level arrays as sensitive (or walk with `true` when the document itself is an array) and add a case.
- excerpt: |
    walk(parsed, false)
    return values, true

### [should-fix] Nested objects under a sensitive key lose protection
- where: `pkg/secretutil/censor.go:197-214`
- concern: Arrays propagate the parent's sensitivity but maps reset it to the child key's own `sensitiveKey`, so `{"apiTokens":["abc123secret"]}` is censored while `{"tokens":[{"value":"abc123secret"}]}` leaks the same value (probes). Define one consistent rule for collections; if "only the key holding the value counts" is intended for objects, arrays of objects should not silently differ, and the behavior needs tests either way.
- excerpt: |
    case []interface{}:
    	for _, item := range typed {
    		walk(item, sensitive)
    	}
    case map[string]interface{}:
    	for key, item := range typed {
    		walk(item, sensitiveKey(key))
    	}

### [should-fix] Validate the complete JSON document
- where: `pkg/secretutil/censor.go:191-195`
- concern: Nonblocking, carried over from the previous review. `decoder.More()` does not establish end-of-input, so malformed `{"token":"s3cretvalue"}}` is accepted and `s3cretvalue` is registered (probe). Use `json.Unmarshal` or require a second decode to return `io.EOF`, and cover trailing closing delimiters.
- excerpt: |
    if err := decoder.Decode(&parsed); err != nil || decoder.More() {
    	return nil, false
    }

## Resolved

- **Base64 padding interpreted as an INI value (prior blocking).** `iniSensitiveValues` now requires at least one key and either a section header or two or more keys (`pkg/secretutil/censor.go:223-238`). Probes show `c2VjcmV0dG9rZW4xMjM0NQ==` no longer registers `=`, and the sidecar tests that failed on the previous revision pass. The residual single-line INI coverage gap is tracked in Findings.
- **Recognized JSON without strings fell through to INI (prior should-fix).** `jsonSensitiveValues` now returns `([]string, bool)`; a valid object or array returns `ok=true` even with no extracted values, so `{"a=b":1}` no longer reaches the INI parser.
- **Extraction documentation (prior should-fix).** The helper comments now document the key filter, URL exclusion, and INI shape rules. The public `Refresh` comment remains terse, so this is resolved at the helper level.

## Checked

- Re-read the complete PR diff at `64dfcfc066db22c2825005f7e4a82d905e2db809` against merge base `6c4d88e3b73e434d7acc03395ec337fa2b3f1fad`; one commit, two files (+197/−1).
- `go test ./pkg/secretutil ./pkg/config/secret ./pkg/logrusutil ./pkg/sidecar` all pass, including `TestCensorIntegration` and `TestCensorRobustnessForCorruptArchive`, which failed on the previous revision.
- Temporary public-API probes covered ordering, map-order determinism, trailing JSON delimiters, URL secrets, single-line INI, top-level arrays, nested sensitivity, short values, substring false positives, and PEM lines; probe files were removed afterward.
- Extraction remains in `Refresh`, so sidecar, secret-agent, and log-formatter paths are covered; trim, base64, minimum-length, boolean, length-preserving replacement, and locking behavior are unchanged, and parsing stays outside the lock.
- No exported API, configuration schema, flag, RBAC, or deployment change; the INI library was already a dependency.
- Standards pass found no repo-specific coding rules in `CONTRIBUTING.md`; gofmt and tests are clean. Judgement-call smells (predicate naming, duplicated extraction shape) were not promoted to findings.
- Sidecar integration at representative scale and refresh benchmarks were not run.

## Open questions

- Is the sensitive-key heuristic intended as the permanent contract for #939, or should generic extraction be restored with a different over-censoring mitigation? Should #939 stay open for keys outside the list?
- Should URL exclusion be narrowed to known metadata fields (`token_uri`, `auth_uri`) so webhook and credential-bearing URLs remain protected?
- Should extracted values have their own minimum length (pavan3401 suggested 8), independent of `minimum_secret_length`?
