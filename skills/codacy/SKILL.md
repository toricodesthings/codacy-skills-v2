---
name: codacy
description: >-
  Queries and updates Codacy Cloud, runs Codacy analysis locally, adds Codacy
  data to PR reviews, tunes Codacy tools, patterns and coding standards, and
  sets up Codacy coverage upload. Use when the user explicitly asks for Codacy.
  Not for general linting, code review, or test coverage without Codacy.
---

# Codacy

Route each Codacy task to one playbook below. Load only the playbook and references the task needs.

## Shared CLI facts

- **Two CLIs:** `codacy` (`@codacy/codacy-cloud-cli`) queries and updates Codacy Cloud; `codacy-analysis` (`@codacy/analysis-cli`) runs local static analysis and config operations.
- **Shared credentials:** Both CLIs read `~/.codacy/credentials` (plus `CODACY_API_TOKEN` or `CODACY_PROJECT_TOKEN` / `--repository-token`). Logging in with either CLI covers both.
- **Auto-detection:** Run inside a git repo to let `codacy` detect `<provider> <org> <repo>` from the remote origin (`gh`, `gl`, `bb`).
- **JSON piping:** Both CLIs write progress lines to stderr before JSON. Redirect stderr when piping: `codacy ... -o json 2>/dev/null | jq '...'`.
- **`jq` is optional:** The examples use `jq`. When it is not installed, save the JSON to a file and read it with `node -e` (both CLIs already need Node.js).
- **Source of truth:** Check `codacy <cmd> --help` or `codacy-analysis <cmd> --help` for exact flags.

## Playbooks

Pick the first matching row and read that file before running commands.

| Playbook | Route when |
| --- | --- |
| [`playbooks/code-review.md`](./playbooks/code-review.md) | Enriching a pull request review with Codacy local analysis, cloud coverage delta, quality gate, and PR issue triage |
| [`playbooks/configure-local.md`](./playbooks/configure-local.md) | Setting up Codacy config, or cutting noise with local analysis (`init --auto`, local baseline scan, noise reduction, `.codacy.yaml` excludes, optional cloud import) |
| [`playbooks/configure-cloud.md`](./playbooks/configure-cloud.md) | Tuning an existing Codacy Cloud repo in place across two cloud passes without running local analysis |
| [`playbooks/setup-coverage.md`](./playbooks/setup-coverage.md) | Adding test coverage generation and CI upload to Codacy, or troubleshooting missing Codacy coverage |
| [`playbooks/analysis-cli.md`](./playbooks/analysis-cli.md) | Running local static analysis with `codacy-analysis`, initializing/updating `.codacy/codacy.config.json`, applying fixes, uploading SARIF, container scanning, or validating `.codacy.yaml` |
| [`playbooks/cloud-cli.md`](./playbooks/cloud-cli.md) | Any other Codacy Cloud query or change: repos, coding standards, issues, security findings, PRs, tools, patterns, files, ignore rules, container images, config import, or reanalysis |

## References

Load a reference only when the active playbook points to it.

| File | Load when |
| --- | --- |
| [`references/glossary.md`](./references/glossary.md) | Checking Codacy terms, provider codes (`gh`, `gl`, `bb`), severity/category names, or ignore-rule semantics |
| [`references/coding-standards.md`](./references/coding-standards.md) | Viewing, creating, editing, linking, or deleting an organization coding standard |
| [`references/analysis-config-format.md`](./references/analysis-config-format.md) | Editing `.codacy/codacy.config.json` or `.codacy/auto.config.json` |
| [`references/analysis-output-format.md`](./references/analysis-output-format.md) | Parsing `codacy-analysis analyze --output-format json` fields |
| [`references/analysis-supported-tools.md`](./references/analysis-supported-tools.md) | Checking local tool IDs (case-sensitive) or manual install commands |
| [`references/analysis-trustworthy-results.md`](./references/analysis-trustworthy-results.md) | Interpreting `--fail-if-missing`, exit codes, or verifying a clean scan ran |
| [`references/analysis-other-commands.md`](./references/analysis-other-commands.md) | Using `upload`, `container-scan`, `upload-sbom`, `complexity`, `validate-configuration`, `config`, or `install` |
| [`references/tuning-guidance.md`](./references/tuning-guidance.md) | Evaluating pattern noise, deduplicating tools, applying the security guardrail, or tuning specific tools |
| [`references/tuning-summary-schemas.md`](./references/tuning-summary-schemas.md) | Writing `.codacy/configure-codacy-summary.json` or `.codacy/configure-codacy-cloud-summary.json` |
| [`references/coverage-formats.md`](./references/coverage-formats.md) | Picking a Codacy-supported coverage report format by language |
| [`references/coverage-upload.md`](./references/coverage-upload.md) | Configuring partial uploads, multi-language reports, or advanced coverage reporter flags |
