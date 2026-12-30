# Configure Codacy (Cloud In-Place)

Tune an existing Codacy Cloud repository directly on the cloud across two reanalysis passes, without running local analysis. Leaves `.codacy/codacy.config.json` untouched by using custom `--config-file` paths.

For local-first tuning with `codacy-analysis analyze`, use `playbooks/configure-local.md`.

Read before editing config:
- [`../references/analysis-config-format.md`](../references/analysis-config-format.md) (`tools[].toolId`, `patterns[].patternId`, `parameters`)
- [`../references/analysis-supported-tools.md`](../references/analysis-supported-tools.md)
- [`../references/tuning-guidance.md`](../references/tuning-guidance.md)
- [`../references/tuning-summary-schemas.md`](../references/tuning-summary-schemas.md) (schema for `.codacy/configure-codacy-cloud-summary.json`)

## Contents

- [Hard requirements & caveats](#hard-requirements--caveats)
- [Startup](#startup)
- [Pass 1: Merge, curate excludes, cut noise, reanalyze](#pass-1-merge-curate-excludes-cut-noise-reanalyze)
- [Pass 2: Sharpen signal & reanalyze](#pass-2-sharpen-signal--reanalyze)
- [Final: Capture metrics, report & clean-up](#final-capture-metrics-report--clean-up)

## Hard requirements & caveats

Verify all three before starting; stop with guidance if any fails:

1. **Repo is on Codacy:** `codacy repo -o json` succeeds (otherwise tell the user to add it with `codacy repo --add`).
2. **At least one finished analysis:** `codacy repo -o json` shows a completed analysis and `codacy issues -O -o json 2>/dev/null` returns overview data.
3. **Cloud CLI >= 1.17.0** (needed for `--source autoconfig --ignore-rules-report`; upgrade with `npm install -g @codacy/codacy-cloud-cli@latest`):
   ```bash
   v=$(codacy --version 2>/dev/null) && [ "$(printf '%s\n' 1.17.0 "$v" | sort -V | head -n 1)" = 1.17.0 ]
   ```

Key caveats:
- **Dual update mechanism:** Tools in `codacy-analysis info` are updated by editing `.codacy/auto.config.json` and running `codacy tools --import .codacy/auto.config.json --source autoconfig` (reconciles supported tools: omitting a supported tool disables it). Cloud-only tools are never in the file and are updated directly via `codacy tool` / `codacy pattern` / `codacy patterns`.
- **Cloud tool name vs `toolId`:** Cloud CLI commands use names from `codacy tools` (for example `Opengrep`, whereas config `toolId` is `Semgrep`).
- **`codacy patterns` 100-item cap:** Never use `codacy patterns` length as a total count for supported tools; count supported-tool patterns from the config file (`jq '[.tools[].patterns|length]|add'`).
- **Never unlink Coding Standards and never use `--force`.** Record 409 rejections in `conflicts[]` and continue.
- **Write only inside `.codacy/`.** Never create or change any other file in the repository, including `.codacy.yaml`.

## Startup

```bash
mkdir -p .codacy/tmp
codacy issues -O -o json 2>/dev/null > .codacy/tmp/overview-before.json
rm -f .codacy/remote.config.json
codacy-analysis init --remote <provider> <org> <repo> --config-file .codacy/remote.config.json
codacy repo -o json 2>/dev/null > .codacy/tmp/repo.json
```

- **Overview structure:** Nested under `.overview`: `categories[]` (`{name, total}`, sum is BEFORE total), `levels[]` (map `Error`→`Critical`, `High`→`High`, `Warning`→`Medium`, `Info`→`Minor`), `patterns[]` (`{id, title, total}`). `potentialFalsePositives[]` holds repo-wide totals only.
- **Split tools:** Compare `codacy tools -o json 2>/dev/null | jq '[.[] | select(.settings.isEnabled == true) | .name]'` against `codacy-analysis info` to identify cloud-only tools.
- **Detect Coding Standards early:** Check `jq '.repository.repository.standards' .codacy/tmp/repo.json`. Before disabling a pattern, check `codacy pattern <tool> <id> -o json 2>/dev/null | jq '.enabledBy'`; non-empty means locked (409), so classify into `conflicts[]` upfront.
- **Record BEFORE counts:** Enabled tools count, enabled patterns (supported count from `.codacy/remote.config.json` + cloud-only per-tool counts), plus scalar snapshots `languageCount` (`.repository.repository.languages | length`) and `fileCount` (`.repository.fileCount`, or `null` when Codacy omits it) from `.codacy/tmp/repo.json`.

## Pass 1: Merge, curate excludes, cut noise, reanalyze

1. **Generate and merge higher-signal config:**
   ```bash
   rm -f .codacy/auto.config.json
   codacy-analysis init --auto "AllSecurity,ErrorProne,Performance,BestPractice,Compatibility,Critical,High" --config-file .codacy/auto.config.json
   codacy-analysis config --merge --source .codacy/remote.config.json --dest .codacy/auto.config.json
   ```
2. **Curate `exclude` before the first import** (imported as `autoconfig` ignore rules; never change `exclude` again after a clean pass-1 import, and never delete ignore rules):
   - Cap at **50 paths total** (prefer `init --auto` / `codacy-analysis discover -f json` `suggestedExcludes[]`, fewer broader globs, no leading `/`).
   - Check noisy folders `discover` missed by grouping `codacy issues -n 1000 -o json 2>/dev/null` by folder; add a folder as `dir/**` only when `.gitignore` lists its files, a build script writes there, or a same-named source file exists (`.scss` for `.css`).
   - Drop redundant paths already covered by a parent `dir/**` or global `exclude`.
   - Never exclude infra folders (`infra/`, `terraform/`, `k8s/`, `helm/`, `.github/`).
   - Put test paths (`scope == "metrics-tools"` from `discover`) only in `Lizard`'s `exclude` if `Lizard` is already present in the merged config; never create a `Lizard` entry just for them. If over 50, drop test paths first.
   - Use per-tool `exclude` only for tools reporting issues.
3. **First noise cut:** Work `.codacy/tmp/overview-before.json` highest-count patterns first using [`../references/tuning-guidance.md`](../references/tuning-guidance.md). Before changing a pattern, check `codacy issues -p <patternId> -n 1000 -o json 2>/dev/null`; if most hits are inside step-2 `exclude` paths, leave the pattern for Pass 2.
4. **Apply changes:**
   ```bash
   rm -f .codacy/tmp/import-pass1-dry.json .codacy/tmp/import-pass1.json
   codacy tools --import .codacy/auto.config.json --source autoconfig --dry-run --ignore-rules-report .codacy/tmp/import-pass1-dry.json
   # Verify report: wouldAdd has at most 50 items and fixable is empty; fix exclude and re-run dry-run if not
   codacy tools --import .codacy/auto.config.json --source autoconfig -y --ignore-rules-report .codacy/tmp/import-pass1.json
   ```
   Update cloud-only tools via `codacy pattern` / `codacy patterns` / `codacy tool`. Record 409 errors in `conflicts[]`.
5. **Reanalyze and wait:**
   ```bash
   codacy repo --reanalyze-and-wait -o json 2>/dev/null > .codacy/tmp/delta-pass1.json
   ```
   If either pass times out (20 minutes), say so in the summary and go on.

## Pass 2: Sharpen signal & reanalyze

1. Capture `codacy issues -O -o json 2>/dev/null > .codacy/tmp/overview-pass1.json` and compare with `overview-before.json` and `delta-pass1.json`.
2. Trim remaining noise and newly enabled patterns that proved irrelevant or false-positive prone.
   - **Net-issue guardrail:** If total issues rose sharply vs baseline, trim low-value newly enabled patterns unless (a) the repo started with minimal config, or (b) baseline noise is locked by a Coding Standard (record in `conflicts[]`; do not over-cut valuable new Security findings).
3. Apply changes again (dry-run then `-y` for `.codacy/auto.config.json` without `--ignore-rules-report`, plus Cloud CLI for cloud-only tools). Record new 409s in `conflicts[]`.
4. Reanalyze:
   ```bash
   codacy repo --reanalyze-and-wait -o json 2>/dev/null > .codacy/tmp/delta-pass2.json
   ```

## Final: Capture metrics, report & clean-up

1. Capture `codacy issues -O -o json 2>/dev/null > .codacy/tmp/overview-after.json`.
2. Record AFTER enabled tools, enabled patterns (carry BEFORE counts forward for unchanged standard-enforced cloud-only tools), and category/severity breakdowns.
3. **Path ignores & conflicts:** Read `.codacy/tmp/import-pass1.json` (fallback to dry-run report if real run failed and note rules were not applied).
   - Copy `pathChanges` and fill any missing `reason`.
   - Append report `conflicts` to `conflicts[]`. For `ConfigurationFile` path conflicts, read `.codacy.yaml`/`.codacy.yml` (top-level `exclude_paths` and `engines.lizard.exclude_paths`; do not guess other engine keys) and keep only paths not already covered; omit items with no missing paths.
4. Validate every `pathChanges` and `conflicts` entry against the Cloud schema in [`../references/tuning-summary-schemas.md`](../references/tuning-summary-schemas.md), write `.codacy/configure-codacy-cloud-summary.json`, and present the before/after summary, improvements, conflicts, and ignored paths.
5. **Clean-up:**
   ```bash
   rm -rf .codacy/tmp
   rm -f .codacy/{remote,auto}.config.json .codacy/{remote,auto}.config.baseline.json
   ```
