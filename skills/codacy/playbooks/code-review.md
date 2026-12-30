# Codacy PR Code Review

Enrich a pull request review with Codacy local analysis (`codacy-analysis`) and Cloud PR metrics (`codacy`). When another review workflow is already active, append a Codacy data section rather than replacing it.

See [`../references/glossary.md`](../references/glossary.md) for terms, [`cloud-cli.md`](./cloud-cli.md) for Cloud CLI setup, and [`analysis-cli.md`](./analysis-cli.md) for Analysis CLI setup.

## Contents

- [Local vs Cloud roles](#local-vs-cloud-roles)
- [Review workflow](#review-workflow)
- [Output template](#output-template)

## Local vs Cloud roles

- **Local (`codacy-analysis`):** Fast issue and security detection on working-tree changes (`--pr` or `--diff`) without waiting for push/CI. Note any tools unavailable locally or cloud-only (`--inspect`).
- **Cloud (`codacy`):** Coverage delta, quality gate status, duplication delta, cloud-only tool issues, and issue ignoring (`--ignore-issue`). Reflects the PR's latest pushed HEAD commit.

## Review workflow

1. **Gather PR context:** Fetch PR title, description, and any linked ticket/issue from the git host, branch name, or commits.
2. **Run local analysis on PR changes:**
   ```bash
   # Existing PR (compares against PR target branch)
   codacy-analysis analyze --pr --fail-if-missing --output-format json

   # Branch before PR exists (compares against merge base)
   codacy-analysis analyze --diff --fail-if-missing --output-format json
   ```
   If blocked (`errors[].kind == "UnavailableTools"`) or uninitialized, run `codacy-analysis init` (if needed), then `codacy-analysis analyze --pr --install-dependencies --output-format json`, then the strict command again. The two flags can't be combined. Confirm `toolResults` is non-empty before reporting zero issues (see [`../references/analysis-trustworthy-results.md`](../references/analysis-trustworthy-results.md)).
3. **Fetch Cloud PR data:**
   ```bash
   codacy pull-request <prNumber>           # quality gate, coverage/complexity/duplication deltas
   codacy pull-request <prNumber> --diff    # inline coverage and issues
   ```
   If remote analysis is stale or missing, trigger `codacy pull-request <prNumber> --reanalyze-and-wait` (polls up to 20 min; continue local review while waiting) or `--reanalyze` for fire-and-forget.
4. **Triage introduced issues:** Combine local and Cloud issues, noting severity, category, and file/line. Flag Critical and High issues as blockers. For false positives, offer Cloud ignore commands:
   ```bash
   codacy pull-request <prNumber> --ignore-issue <issueId> --ignore-reason FalsePositive
   codacy pull-request <prNumber> --ignore-all-false-positives
   codacy pull-request <prNumber> --unignore-issue <issueId>
   ```
   For recurring false positives across PRs, suggest tuning via `playbooks/configure-local.md` or `playbooks/configure-cloud.md`.
5. **Check coverage:** Review overall coverage delta and uncovered lines (`✘` in `--diff`). Flag new uncovered lines that need tests.
6. **Verify alignment:** Compare changes against the linked ticket and PR description; note missing requirements, out-of-scope changes, or inaccurate descriptions.
7. **Propose test plan:** List happy-path, edge-case, and error-case scenarios; flag any lacking both tests in the diff and coverage in Codacy.
8. **Present summary** using the template below.

## Output template

```markdown
## Codacy Review Summary

### Quality gate
[Pass / Fail — from Codacy PR analysis]

### Issues introduced
[Issues by severity, or "None — see Analysis coverage"]

### Analysis coverage
[Tools that ran; any skipped with reason, or cloud-only]

### Coverage
[Delta and uncovered lines in new code]

### Alignment
- Ticket: [aligned / gaps]
- PR description: [accurate / suggested edits]

### Test plan
[Scenarios and whether tests exist]

### Suggested improvements
- [PR description / ticket / recurring noise follow-ups]
```
