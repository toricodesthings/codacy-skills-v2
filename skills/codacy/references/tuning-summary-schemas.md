# Codacy Tuning Summary Schemas

Machine-readable summary schemas for `playbooks/configure-local.md` and `playbooks/configure-cloud.md`.

## Contents

- [Local tuning summary (`.codacy/configure-codacy-summary.json`)](#local-tuning-summary-codacyconfigure-codacy-summaryjson)
- [Cloud tuning summary (`.codacy/configure-codacy-cloud-summary.json`)](#cloud-tuning-summary-codacyconfigure-codacy-cloud-summaryjson)

## Local tuning summary (`.codacy/configure-codacy-summary.json`)

`before` comes from Step 0 (Cloud config for Track A, local config for Track B, or `0` counts / `null` runtime for Track C). `after` comes from the Step 4 validation run. Runtime values are raw milliseconds (`durationMs`).

```json
{
  "summary": {
    "enabledPatterns": { "before": 1000, "after": 300 },
    "enabledTools": { "before": 34, "after": 15 },
    "issues": { "before": 7000, "after": 550 },
    "analysisRuntime": { "before": 240000, "after": 60000 }
  },
  "toolChanges": [
    {
      "toolId": "Biome",
      "action": "disabled",
      "reason": "Redundant with ESLint9 local config; high false-positive rate",
      "patternsAffected": 232
    }
  ],
  "patternChanges": [
    {
      "patternId": "Lizard_ccn-medium",
      "toolId": "Lizard",
      "action": "updated",
      "reason": "Raised threshold from 10 to 20 to match codebase profile",
      "delta": -120,
      "parameters": [{ "id": "threshold", "before": "10", "after": "20" }]
    }
  ],
  "fileExclusions": {
    "global": ["src/routeTree.gen.ts"],
    "perTool": { "markdownlint": ["README.md"] }
  },
  "securityCoverage": {
    "deduplication": ["Disabled redundant rule; kept more precise rule"],
    "newCoverage": ["unsafe-dynamic-method (Critical, 5 issues)"],
    "noisyButKept": ["Semgrep hard-coded-password (101 issues) — kept per guardrail"]
  },
  "keyImprovements": [
    "3-6 concise sentences summarizing quantitative impact"
  ],
  "localConfigTools": [
    {
      "toolId": "ESLint9",
      "configFile": "eslint.config.js",
      "issueCount": 42,
      "note": "Controlled by eslint.config.js, not Codacy managed patterns."
    }
  ],
  "codacyYaml": "---\nexclude_paths:\n  - \"dist/**\"\n",
  "importResults": null,
  "cloudVerification": null
}
```

### Local summary field rules

- **`toolChanges`**: Whole tools added (`"enabled"`) or removed (`"disabled"`). Do not repeat their individual patterns in `patternChanges`.
- **`patternChanges`**: Surgical changes (`"enabled"`, `"disabled"`, `"updated"`) within tools that stay enabled. `delta` compares Step 0 baseline vs the Step 4 validation run. Omit patterns restored by lost-patterns recovery.
- **`fileExclusions`**: Only newly added excludes; omit the key if none were added.
- **`codacyYaml`**: Full string content of the created or updated `.codacy.yaml`.
- **`importResults`**: `null` until Step 6 runs. Shape when populated:
  ```json
  {
    "status": "success | completed_with_errors | failed",
    "toolsConfigured": 10,
    "toolsEnabled": ["markdownlint"],
    "toolsDisabled": ["PMD"],
    "errors": [{ "toolId": "ESLint9", "error": "Conflict (409)", "detail": "..." }],
    "warnings": ["..."],
    "codingStandards": ["..."],
    "forceUsed": false
  }
  ```
- **`cloudVerification`**: `null` unless the post-import Cloud verification runs. Shape when populated:
  ```json
  {
    "reanalysisCompleted": true,
    "issuesBefore": 375,
    "issuesAfter": 280,
    "patternsDisabled": [
      { "patternId": "markdownlint_MD033", "toolId": "markdownlint", "reason": "...", "issueCount": 150 }
    ],
    "warnings": []
  }
  ```

## Cloud tuning summary (`.codacy/configure-codacy-cloud-summary.json`)

`before` comes from the startup baseline; `after` comes from the final overview. Map overview levels: `Error` → `Critical`, `High` → `High`, `Warning` → `Medium`, `Info` → `Minor`.

```json
{
  "summary": {
    "languageCount": 4,
    "fileCount": 83,
    "enabledPatterns": { "before": 1000, "after": 300 },
    "enabledTools": { "before": 34, "after": 15 },
    "issues": { "before": 7000, "after": 550 },
    "issuesByCategory": {
      "Security": { "before": 56, "after": 89 },
      "ErrorProne": { "before": 140, "after": 123 },
      "CodeStyle": { "before": 3000, "after": 230 }
    },
    "issuesBySeverity": {
      "Critical": { "before": 56, "after": 89 },
      "High": { "before": 140, "after": 123 },
      "Medium": { "before": 900, "after": 210 },
      "Minor": { "before": 5904, "after": 128 }
    }
  },
  "toolChanges": [
    { "toolName": "Biome", "action": "disabled", "reason": "...", "patternsAffected": 232 }
  ],
  "patternChanges": [
    {
      "patternId": "Lizard_ccn-medium",
      "toolName": "Lizard",
      "action": "updated",
      "reason": "...",
      "deltaIssues": -120,
      "parameters": [{ "id": "threshold", "before": "10", "after": "20" }]
    }
  ],
  "pathChanges": [
    { "path": "src/generated/**", "tools": [], "reason": "Generated code. Ignored for every tool." },
    { "path": "tests/**", "tools": ["Lizard"], "reason": "Test code. Ignored for complexity metrics only." }
  ],
  "keyImprovements": [
    "3-6 concise sentences summarizing quantitative impact"
  ],
  "conflicts": [
    {
      "toolName": "Biome",
      "conflict": "EnforcedByCodingStandard",
      "codingStandardName": "Default Security Rules",
      "reason": "Whole-tool conflict (omit patternId). Recommend removing Biome from the coding standard."
    },
    {
      "patternId": "ESLint9_unused_import",
      "toolName": "ESLint9",
      "conflict": "ConfigurationFile",
      "reason": "Uses project ESLint config; adjust eslint.config.js instead."
    },
    {
      "toolName": "",
      "conflict": "ConfigurationFile",
      "paths": ["src/generated/**"],
      "reason": "Repository uses .codacy.yaml; add these paths to top-level exclude_paths."
    }
  ]
}
```

### Cloud summary field rules

One invalid item in `pathChanges` or `conflicts` drops its whole list, so check every item.

- **`summary.languageCount` / `fileCount`**: Snapshots from `codacy repo -o json` (`.repository.repository.languages | length` and `.repository.fileCount`), not before/after pairs. `fileCount` is `null` when Codacy omits it.
- **`toolName`**: Cloud name from `codacy tools` (may differ from Analysis CLI `toolId`, such as `Opengrep` vs `Semgrep`). Use `""` for all-tools path conflicts; never `null` or omitted.
- **`pathChanges`**: Copied from `--ignore-rules-report` (`pathChanges`). Every item has string `reason` and array `tools` (`[]` for every tool). Do not emit `recommendedPathsToIgnore`.
- **`conflicts`**: Every item has string `toolName` and non-empty string `reason`. Omit `patternId` for whole-tool and path conflicts. Allowed `conflict` values: `"EnforcedByCodingStandard"` (include `codingStandardName`), `"ConfigurationFile"`, `"LimitReached"`, `"AlreadyExists"`, `"InvalidPattern"`. Path conflicts include `paths`.
