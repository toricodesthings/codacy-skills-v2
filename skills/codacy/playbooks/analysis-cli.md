# Codacy Analysis CLI

Run static analysis locally with `codacy-analysis` (`@codacy/analysis-cli`) without pushing to Codacy. For remote data, use `playbooks/cloud-cli.md`. See [`../references/glossary.md`](../references/glossary.md) for Codacy terms and provider codes (`gh`, `gl`, `bb`).

Always pass `--output-format json` in agent workflows. For gate checks (pre-commit, PR review, CI), also pass `--fail-if-missing`.

## Contents

- [Setup & files](#setup--files)
- [Analysis workflow](#analysis-workflow)
- [Other commands](#other-commands)
- [Troubleshooting](#troubleshooting)

## Setup & files

```bash
npm i -g @codacy/analysis-cli
codacy-analysis --help
```

- **Auth (optional):** Needed only for `init --remote`, `update-config` on a remote config, `upload`, and `upload-sbom`. Use `codacy-analysis login [--token <t>]`, `CODACY_API_TOKEN`, or `--repository-token <t>` / `CODACY_PROJECT_TOKEN` (takes precedence over account token). Shares `~/.codacy/credentials` with `codacy`.
- **Managed locations:**
  - `.codacy/` (repo root): `codacy.config.json` ([`../references/analysis-config-format.md`](../references/analysis-config-format.md)), `codacy.config.baseline.json` (commit with config so `update-config` keeps edits), `generated/` (gitignored), `.gitignore` (auto-created).
  - `~/.codacy/`: tool runtimes, binaries, caches, logs (`~/.codacy/logs/*.log`, JSON lines), credentials.

## Analysis workflow

### 1. Initialize or update config

Pick the mode that fits the repo:

```bash
codacy-analysis init --remote <provider> <org> <repo>   # exact Cloud config + Cloud ignores (requires auth)
codacy-analysis init --default                          # Codacy public defaults (no auth)
codacy-analysis init --auto                             # auto-tuned defaults for detected stack (no auth)
codacy-analysis init --auto "AllCritical,AllSecurity"   # custom severity/category filter
codacy-analysis init --auto --dry-run                   # print JSON + suggestedExcludes without writing
codacy-analysis init [path]                             # local-only detection
```

- `init --auto` (no filter) skips low-value warnings/info and writes detected vendored, generated, minified, and fixture paths into `exclude` (and test paths into Lizard's `exclude`; pass `--no-auto-exclude` to disable). Any filter turns off the no-filter selection. Severities combine with OR, categories combine with OR, and a pattern must match both groups. The `All` prefix includes non-default patterns.
- If `.codacy.yaml` / `.codacy.yml` exists, its `exclude_paths` merge automatically.
- **Update existing config:** `codacy-analysis update-config` re-runs the original init mode and keeps your edits. Three cases lose them: a config from `init --remote` is always re-synced from Cloud, `--reset` drops every edit, and without `codacy.config.baseline.json` disabled patterns can come back. It exits `2` on a malformed `.codacy.yaml`.
- **Alternative config files:** Pass `--config-file <path>` to `init`, `analyze`, and `update-config` to compare configs side by side. Combine configs with `codacy-analysis config --merge|--intersect|--diff --source <a> --dest <b>`, which overwrites `--dest` (see [`../references/analysis-other-commands.md`](../references/analysis-other-commands.md)).
- **Stack & tool discovery:** `codacy-analysis discover --output-format json --output /tmp/discover.json` lists languages, frameworks, tools, `suggestedExcludes`, and code metrics. `codacy-analysis info` lists locally supported tools.

### 2. Inspect tool readiness

```bash
codacy-analysis analyze --inspect --output-format json 2>/dev/null \
  | jq '{ready: [.capability.ready[].toolId], unavailable: [.capability.unavailable[] | {toolId, reason, remediation}]}'
```

`--inspect`, `--install-dependencies`, and `--fail-if-missing` are mutually exclusive (combining any two exits `2`). Run them in sequence.

### 3. Install missing dependencies

```bash
codacy-analysis analyze --install-dependencies --output-format json
# Or install without analyzing:
codacy-analysis install --tool ESLint9 --tool Biome   # or: install --all
```

Installs binaries and npm tools into `~/.codacy/`. If a tool fails to install automatically, check [`../references/analysis-supported-tools.md`](../references/analysis-supported-tools.md) for manual install.

### 4. Run analysis

```bash
# Full repo or targeted paths/globs (quote globs)
codacy-analysis analyze --output-format json
codacy-analysis analyze ./src/main.py --output-format json
codacy-analysis analyze --files "src/**/*.ts" --output-format json

# Specific tools (case-sensitive IDs; see analysis-supported-tools.md)
codacy-analysis analyze --tool Ruff --tool Bandit --output-format json

# Git-aware scoping (gate checks: include --fail-if-missing)
codacy-analysis analyze --staged --fail-if-missing --output-format json
codacy-analysis analyze --diff [base] --fail-if-missing --output-format json
codacy-analysis analyze --pr --fail-if-missing --output-format json

# Performance, fixes, and output files
codacy-analysis analyze --parallel-tools 4 --tool-timeout 1800000 --max-file-size 1MB --output-format json
codacy-analysis analyze --fix [--unsafe-fixes] --output-format json   # not with --staged or --inspect
codacy-analysis analyze --output-format json --output results.json
codacy-analysis analyze --output-format sarif --output results.sarif
```

- `--fix` runs one pass (ESLint 8/9, Ruff, ShellCheck, Stylelint, markdownlint, Opengrep, SQLFluff, Revive); re-run to converge.
- Use `--log-level debug` for stderr diagnostics and `--no-log` in CI.

### 5. Interpret results & verify clean runs

Full schema: [`../references/analysis-output-format.md`](../references/analysis-output-format.md). Trustworthiness details: [`../references/analysis-trustworthy-results.md`](../references/analysis-trustworthy-results.md).

```bash
# Verify scanners actually ran before reporting "no issues"
codacy-analysis analyze --fail-if-missing --output-format json 2>/dev/null \
  | jq '{blocked: [.errors[].kind], executed: [.toolResults[].toolId], skipped: [.capability.unavailable[].toolId]}'
```

- Empty `executed` means **unverified, not clean**. Always name the tools that ran.
- **Exit codes:** `0` = no issues (trustworthy only when `toolResults` is non-empty); `1` = issues found; `2` = error (check `errors[].kind`, such as `"UnavailableTools"`; never means clean).
- `--fail-if-missing` checks every configured tool (narrow with `--tool <id>` if needed) and does not catch a config with zero tools enabled.

## Other commands

Details, flags, and exit codes: [`../references/analysis-other-commands.md`](../references/analysis-other-commands.md).

| Command | Purpose |
| --- | --- |
| `upload <report>` | Upload SARIF or JSON report to Codacy for a commit (defaults to git HEAD) |
| `container-scan <image>` | Scan container image with Trivy (exits `1` when findings exist) |
| `upload-sbom <image> -p <p> -o <org>` | Generate Trivy SBOM and upload to Codacy (account token only) |
| `complexity [path]` | Lizard cyclomatic/cognitive complexity and nesting depth |
| `validate-configuration [dir]` | Check `.codacy.yaml` syntax (exits `2` on errors) |
| `install --tool <id>` | Pre-install tool binaries without analyzing |

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Tool in `unavailable` or exit `2` (`UnavailableTools`) | Run with `--install-dependencies` (separate run), or scope with `--tool <id>` |
| Clean result with empty `toolResults` | Check `.codacy/codacy.config.json` has enabled tools, or re-run `init` |
| `Config already exists` on `init` | Use `update-config` or remove `.codacy/codacy.config.json` first |
| `update-config` exits `2` | Run `codacy-analysis validate-configuration` and fix `.codacy.yaml` |
| Tool timeout | Increase `--tool-timeout <ms>` (default in `codacy-analysis analyze --help`) |
| Results differ from Cloud | Run `init --remote` to sync config; compare versions in `--inspect` |
| Debug logs | `cat ~/.codacy/logs/*.log \| jq 'select(.level == "error")'` |
