# Configure Codacy (Local-First)

Tailor `.codacy/codacy.config.json` locally by discovering the stack, starting broad with `init --auto`, running local analysis, cutting noise from data, and optionally importing to Codacy Cloud.

For tuning an existing Codacy Cloud repo in place without running local analysis, use `playbooks/configure-cloud.md`.

Read before editing config:
- [`../references/analysis-config-format.md`](../references/analysis-config-format.md) (`exclude`, not `excludePaths`; remove pattern entry to disable pattern; remove tool entry to disable tool)
- [`../references/tuning-guidance.md`](../references/tuning-guidance.md) (noise floor, priority chain, security guardrail, per-tool tips)
- [`../references/tuning-summary-schemas.md`](../references/tuning-summary-schemas.md) (schema for `.codacy/configure-codacy-summary.json`)

## Contents

- [Prerequisites & invocation modes](#prerequisites--invocation-modes)
- [Step 0: Environment & BEFORE baseline](#step-0-environment--before-baseline)
- [Step 1–3: Discover, broad init & baseline scan](#step-13-discover-broad-init--baseline-scan)
- [Step 4: Noise tuning, recovery & validation](#step-4-noise-tuning-recovery--validation)
- [Step 5: Local summary & `.codacy.yaml`](#step-5-local-summary--codacyyaml)
- [Step 6–7: Optional Cloud import & clean-up](#step-67-optional-cloud-import--clean-up)

## Prerequisites & invocation modes

- Requires `codacy-analysis` (with `discover` and `init --auto`) and `codacy` (for Cloud detection and import).
- `.codacy/codacy.config.json` applies only to local analysis; pushing it does not update Codacy Cloud. Sync to Cloud via `codacy tools --import`.
- Org Coding Standards override repo-level changes (return 409).

Parse what the user wrote with the request at the start:
- **Interactive (default):** Ask the user before importing to Cloud.
- **Auto-import:** User asked to `"import"` → import automatically after presenting local results.
- **Local-only:** Repo is not on Codacy Cloud (Step 0) → skip Cloud import without asking.
- **Force flag:** Default is off; on 409 Coding Standard conflicts, ask the user before retrying with `--force`. If the user explicitly asked for `"force"`, retry with `--force` automatically. Never unlink Coding Standards without explicit user approval or the `"force"` request.

## Step 0: Environment & BEFORE baseline

```bash
mkdir -p .codacy/tmp
codacy repository -o json 2>/dev/null
```

If that succeeds, the repo is on Codacy Cloud (**Track A**). List enabled Cloud tools:
```bash
codacy tools -o json 2>/dev/null | jq '[.[] | select(.settings.isEnabled == true) | {name, isClientSide}]'
```
If it fails, set mode to local-only (**Track B** if `.codacy/codacy.config.json` exists, else **Track C**).

Track A and Step 1–3 replace `.codacy/codacy.config.json`. If that file exists, first copy it to `.codacy/codacy.config.backup.json`, tell the user, and leave the copy in place at clean-up.

Capture the true BEFORE reference for Step 5:

- **Track A (on Cloud):**
  ```bash
  rm -f .codacy/codacy.config.json
  codacy-analysis init --remote <provider> <org> <repo>
  cp .codacy/codacy.config.json .codacy/tmp/codacy-remote-config.json
  codacy-analysis analyze --install-dependencies --output-format json --output .codacy/tmp/codacy-remote-results.json
  codacy issues -O -o json 2>/dev/null > .codacy/tmp/codacy-cloud-overview.json
  codacy issues -O 2>/dev/null > .codacy/tmp/codacy-cloud-overview.txt        # suggested actions, table output only
  codacy issues --false-positives -n 1000 -o json 2>/dev/null > .codacy/tmp/codacy-cloud-false-positives.json
  ```
  Record BEFORE patterns (`jq '[.tools[].patterns | length] | add'`), tools (`jq '.tools | length'`), issues (`jq '.issues | length'`), and `metadata.durationMs`.
  Compare Cloud-enabled tools against `codacy-analysis info` to spot cloud-only tools (for example SonarSharp, ScalaMeta Pro); if any exist, fetch `codacy issues -o json 2>/dev/null > .codacy/tmp/codacy-remote-cloud-results.json`.
  **Cloud noise pre-filter:** From these three files, pick patterns with a suggested action, top-5% CodeStyle/Documentation/Comprehensibility counts, a wrong-language prefix, or a false-positive share over 30% (see [`../references/tuning-guidance.md`](../references/tuning-guidance.md)). Never pre-disable Security or Critical/High patterns. Split candidates into `cloudNoiseLocal` (remove right after Step 2) and `cloudNoiseCloudOnly` (disable in Step 6 if importing).
- **Track B (local config only):** Copy `.codacy/codacy.config.json` to `.codacy/tmp/codacy-previous-config.json`, run `codacy-analysis analyze --install-dependencies --output-format json --output .codacy/tmp/codacy-previous-results.json`, and record BEFORE counts and `durationMs`.
- **Track C (no prior config):** Record BEFORE as `0` patterns, `0` tools, `0` issues, `null` runtime.

## Step 1–3: Discover, broad init & baseline scan

1. **Discover stack:**
   ```bash
   codacy-analysis discover --output-format json --output .codacy/tmp/codacy-discover.json
   ```
2. **Broad auto-init:**
   ```bash
   rm -f .codacy/codacy.config.json
   codacy-analysis init --auto "Critical,High,Warning,Minor,AllSecurity,ErrorProne,Performance,BestPractice,UnusedCode,Compatibility,Complexity,Comprehensibility,CodeStyle,Documentation"
   ```
   Keep the auto-generated global and Lizard excludes.
   - Track A: remove `cloudNoiseLocal` patterns from `.codacy/codacy.config.json` and log them for `patternChanges`.
   - Track A / B: merge global `exclude`, per-tool `exclude`, and any `useLocalConfigurationFile: true` (+ `localConfigurationFile`) from the stored Step 0 config into `.codacy/codacy.config.json`.
3. **Broad baseline scan** (internal only; do not report as BEFORE):
   ```bash
   codacy-analysis analyze --install-dependencies --output-format json --output .codacy/tmp/codacy-baseline.json
   ```
   Inspect distributions with `jq` on `.codacy/tmp/codacy-baseline.json`: issues grouped by `patternId`, `severity`, `category`, top 20 `filePath`, and `toolResults`.

## Step 4: Noise tuning, recovery & validation

Apply [`../references/tuning-guidance.md`](../references/tuning-guidance.md) (noise floor, pattern priority chain, data-driven file exclusions, tool evaluation, per-tool tips), cross-referencing `.codacy/tmp/codacy-cloud-overview.json` on Track A.

- **Lost-patterns recovery (Track A / B):** Restore any pattern from Step 0 baseline results with `category == "Security"` or `severity` in `("Error", "High")` that was dropped by `init --auto` or tuning. Do not list restored patterns in `patternChanges`.
- **Security guardrail:** Before saving `.codacy/codacy.config.json`, verify every security concern still has at least one active Security pattern.
- **Validate:**
  ```bash
  codacy-analysis analyze --install-dependencies --output-format json --output .codacy/tmp/codacy-tuned.json
  ```
  Record AFTER patterns, tools, issues, and `metadata.durationMs`. If issues did not drop meaningfully (`< 20%` vs Step 3 broad baseline), do one more tuning pass and re-validate.

## Step 5: Local summary & `.codacy.yaml`

1. Write `.codacy/configure-codacy-summary.json` using the Local schema in [`../references/tuning-summary-schemas.md`](../references/tuning-summary-schemas.md).
2. Present before/after metrics table, tool changes, top pattern changes by `|delta|`, new security coverage, deduplication, key improvements, warnings, and any `useLocalConfigurationFile: true` tools (whose noise is controlled by the repo's own linter config).
3. **Write the excludes to `.codacy.yaml`** at the repo root, on every track. Cloud then reads excludes only from this file, so it must hold all of them:
   - **No `.codacy.yaml` or `.codacy.yml` yet:** create `.codacy.yaml` from the tuned config: global `exclude` as `exclude_paths`, per-tool `exclude` as `engines.<name>.exclude_paths` with the lowercase tool ID as the name. On Track A, also carry over the repo's existing ignore rules (`codacy ignore-rules --sources user,autoconfig -o json`), because Cloud stops using them once the file exists.
   - **The file exists:** keep its content and merge in the new global and per-tool excludes. Reuse the engine names already in the file.
   - **Validate:** run `codacy-analysis validate-configuration` and fix every error. For an unknown-engine warning, recheck only names you added, because Cloud may accept names this CLI does not know.
   - **Commit:** save the content in `codacyYaml`, then commit only this file. Ask before pushing, unless the user already asked for a push. It takes effect on Cloud once it is on the default branch, so get it there before Step 6; if it is not there yet, tell the user.

## Step 6–7: Optional Cloud import & clean-up

Skip Step 6 on Track B/C (note that the config is ready for local analysis). On Track A:

1. **Confirm import:** In interactive mode, ask the user whether to import to Codacy Cloud; skip to clean-up if declined.
2. **Cloud-only tools:** Apply the same noise rules to `.codacy/tmp/codacy-remote-cloud-results.json` via `codacy pattern <tool> <id> --parameter k=v` or `--disable` (note 409 Coding Standard errors).
3. **Import config:**
   ```bash
   codacy tools --import .codacy/codacy.config.json -y --ignore-rules-report .codacy/tmp/import.json
   ```
   Record the report's `conflicts` and `fixable` rows in `importResults.warnings`.
   On 409 Coding Standard conflicts: in force mode retry with `--force -y`; otherwise list the blocking standards and ask the user before retrying with `--force -y`.
4. **Post-import Cloud verification:**
   ```bash
   codacy repository --reanalyze-and-wait -o json 2>/dev/null > .codacy/tmp/codacy-reanalysis-delta.json
   codacy issues -O -o json 2>/dev/null > .codacy/tmp/codacy-post-import-overview.json
   ```
   If the wait times out after 20 minutes, set `reanalysisCompleted: false`, add a warning, and skip the comparison. Otherwise compare against the pre-import overview; disable remaining non-Security, non-Critical/High noisy patterns and deferred `cloudNoiseCloudOnly` patterns via `codacy pattern <tool> <id> --disable`.
5. Update `importResults` and `cloudVerification` in `.codacy/configure-codacy-summary.json` and report outcomes.
6. **Clean-up:**
   ```bash
   rm -rf .codacy/tmp
   ```
