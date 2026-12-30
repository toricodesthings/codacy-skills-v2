# Codacy Tuning Guidance

Shared noise-evaluation rules, security guardrail, and per-tool tuning tips for `playbooks/configure-local.md` and `playbooks/configure-cloud.md`.

## Contents

- [Noise floor (local tuning)](#noise-floor-local-tuning)
- [Pattern-level priority chain](#pattern-level-priority-chain)
- [File-level exclusions](#file-level-exclusions)
- [Tool-level evaluation](#tool-level-evaluation)
- [Security guardrail](#security-guardrail)
- [Per-tool tuning tips](#per-tool-tuning-tips)

## Noise floor (local tuning)

Calculate Critical + High (`Error` or `High`) share of total baseline issues to decide how aggressively to cut low-priority categories:

| Critical+High % | Action on CodeStyle & Documentation |
| --- | --- |
| `> 50%` | Disable CodeStyle and Documentation at Minor and Warning severity |
| `30–50%` | Disable Minor-severity CodeStyle and Documentation; keep Warning |
| `10–30%` | Keep patterns; focus on excluding noisy paths |
| `< 10%` | Keep all; codebase is clean enough for style rules |

Apply the same proportionality to Comprehensibility and Compatibility when critical issues dominate.

## Pattern-level priority chain

Work through patterns sorted by issue count (highest first):

1. **Security coverage:** Keep every `category == "Security"` pattern unless another active pattern from a different tool covers the same concern (rule 2), or the pattern is clearly wrong-stack / confirmed false positives on cloud tuning. When noisy without deduplication, prefer file exclusion or parameter tuning over disabling.
2. **Cross-tool deduplication:** When two tools flag the same concern (for example hardcoded secrets, SQL injection, XSS, unused imports), compare messages, files, and lines. Keep the more precise or specialized tool (for example Semgrep security over Biome generic checks), or the tool already active in CI/local config, and disable the duplicate. Record kept vs disabled and why.
3. **Critical/High issues:** Keep `Error` and `High` patterns finding real issues. Prefer excluding offending files over disabling the pattern; disable only for wrong-stack or verified false positives.
4. **Wrong stack:** Cross-reference `discover` output. Disable patterns targeting languages or frameworks absent from the repo (for example Python Semgrep rules in a JS-only repo, Apex rules from PMD7 in a Java-only repo).
5. **Noise floor:** Apply the noise-floor cuts above.
6. **Convention mismatch:** Disable style or naming patterns that flag what `> 80%` of the codebase does consistently.
7. **False-positive prone:** The overview has no per-pattern false-positive count. Group `codacy issues --false-positives -n 1000 -o json` by `patternInfo.id` and divide by the pattern's `total` in the overview. Above 30%, inspect real instances (`codacy issues -p <patternId> -o json`) before disabling.
8. **Parameter tuning over disabling:** Raise thresholds (Lizard complexity, line length) rather than disabling useful rules.
9. **File exclusion over disabling:** When a valid rule fires only on generated, vendored, or fixture files, exclude those paths instead of disabling the rule.

## File-level exclusions

Keep exclusions strictly data-driven from actual baseline results. `codacy-analysis` already honors `.gitignore`, and `init --auto` excludes detected vendored, generated, minified, and fixture paths.

For each noisy path in the top-N files by issue count:
- **Global `exclude`:** generated code (`*.generated.ts`, `routeTree.gen.ts`, `.pb.go`), committed vendored code (`.yarn/releases/`, non-gitignored `vendor/`), or committed build output affecting all tools.
- **Per-tool `exclude`:** files noisy for one tool only (for example `markdownlint` on `CHANGELOG.md`, `Stylelint` on vendor CSS, `Lizard` on test paths).
- **Legitimate source code:** never exclude it; tune or disable patterns instead.

## Tool-level evaluation

- **Irrelevant to stack:** Remove the tool entry when no files match its target language.
- **Failed to run:** Check `toolResults[].status == "failed"` and `errors[]`. Keep the tool in config and report the failure in warnings.
- **Zero issues:** Leave enabled unless clearly irrelevant to the stack.

## Security guardrail

Every security concern (hardcoded secrets, SQL injection, XSS, path traversal, open redirects, and so on) keeps at least one active `category == "Security"` pattern.

- Disabling a security pattern is allowed when deduplicating against another active tool covering the same concern.
- Before saving local config, verify no security concern lost all coverage; re-enable the most precise pattern if one did.
- For noisy non-deduplicable security patterns, exclude fixture/mock files or leave false positives for Cloud triage rather than removing the last pattern covering that concern.

## Per-tool tuning tips

- **Semgrep (cloud name: `Opengrep`):** Ships rules for 30+ languages. Disabling rules for languages absent from `discover` (check pattern ID prefix such as `python.`, `java.`) is usually the largest noise cut.
- **Lizard:** Has CCN, NLOC, and parameter-count rules at Critical, Medium, and Minor with `threshold` parameters. On mature codebases, raise Medium thresholds to match the codebase profile rather than disabling all complexity checks.
- **ESLint9 / Stylelint:** A repo config file (`eslint.config.js`, `.stylelintrc`) counts only when Configuration File mode is on: `useLocalConfigurationFile: true` locally, `settings.usesConfigurationFile` in `codacy tools -o json`. In that mode Codacy pattern edits do not apply (`ConfigurationFile` conflict on Cloud), so reduce noise in the project's own file. If ESLint fails with `InvocationError`, install the project's dependencies first.
- **markdownlint:** Rules such as `MD033` (inline HTML), `MD034` (bare URLs), `MD024` (duplicate headings), `MD010`, `MD004`, and `MD036` fire heavily on changelogs and generated docs. Exclude those files per-tool rather than disabling the rules globally.
