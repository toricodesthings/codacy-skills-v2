# Codacy Skills — agent router

One lean router skill (`skills/codacy/SKILL.md`) covering Codacy Cloud CLI, local Analysis CLI, PR review enrichment, local/cloud config tuning, and coverage setup.

## Structure

- `skills/codacy/SKILL.md`: router entry point (description <= 400 chars, triggers only when the user asks for Codacy).
- `skills/codacy/playbooks/`: six task playbooks (`cloud-cli.md`, `analysis-cli.md`, `code-review.md`, `configure-local.md`, `configure-cloud.md`, `setup-coverage.md`), each kept compact and under Antigravity's 24 KB load limit.
- `skills/codacy/references/`: shared glossary, CLI schemas, tool lists, tuning guidance, summary schemas, and coverage references. Every reference file is named in `skills/codacy/SKILL.md`.
- `.agents/skills/codacy`: symlink to `../../skills/codacy` for Agent Skills / Codex discovery.
- `plugin.json`, `.claude-plugin/`, `gemini-extension.json`: harness manifests.

## Authoring rules

- Keep `skills/codacy/SKILL.md` under 500 lines and focused on routing; put step-by-step workflows in `playbooks/` and schemas/tables in `references/`.
- Open any support file over 100 lines with a `## Contents` list.
- Name every new support file in `skills/codacy/SKILL.md`.
- Keep the skill `description` scoped to explicit Codacy requests so it does not auto-trigger on generic linting, code review, or coverage tasks.
- Avoid harness-specific tool names or slash syntax inside playbooks and references.
