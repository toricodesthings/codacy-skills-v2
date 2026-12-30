# Codacy Skills v2

A lean, single-router fork of [codacy/codacy-skills](https://github.com/codacy/codacy-skills) for working with the [Codacy Cloud CLI](https://github.com/codacy/codacy-cloud-cli) and [Codacy Analysis CLI](https://www.npmjs.com/package/@codacy/analysis-cli).

Compatible with Antigravity, Claude Code, OpenAI Codex, Gemini CLI, and any agent supporting the [Agent Skills](https://agentskills.io/) standard.

## What changed from upstream

- **Single router skill (`codacy`)**: replaces 6 separate skills with one small [SKILL.md](skills/codacy/SKILL.md) router, cutting always-loaded prompt overhead by ~90%.
- **Scoped auto-invocation**: triggers only when you explicitly ask for Codacy, instead of firing on generic PR review, linting, or coverage requests.
- **Split & deduplicated**: large tuning workflows (`configure-local`, `configure-cloud`) are split into compact playbooks under 10 KB each, with shared tuning guidance and JSON schemas in `skills/codacy/references/`.

## Playbooks

All workflows route through [`skills/codacy/SKILL.md`](skills/codacy/SKILL.md):

| Playbook | Purpose |
| --- | --- |
| [`cloud-cli.md`](skills/codacy/playbooks/cloud-cli.md) | Query and update Codacy Cloud (repos, issues, findings, PRs, tools, patterns, ignore rules, images, reanalysis) |
| [`analysis-cli.md`](skills/codacy/playbooks/analysis-cli.md) | Run local static analysis, init/update configs, apply fixes, upload SARIF, scan containers |
| [`code-review.md`](skills/codacy/playbooks/code-review.md) | Enrich PR reviews with local Codacy analysis, cloud coverage delta, and quality gate status |
| [`configure-local.md`](skills/codacy/playbooks/configure-local.md) | Local-first config tuning (`init --auto`, baseline scan, noise cuts, `.codacy.yaml`, optional Cloud import) |
| [`configure-cloud.md`](skills/codacy/playbooks/configure-cloud.md) | Two-pass in-place Codacy Cloud config tuning without local analysis |
| [`setup-coverage.md`](skills/codacy/playbooks/setup-coverage.md) | Add coverage generation and CI upload to Codacy |

## Requirements

- Codacy Cloud CLI: `npm install -g @codacy/codacy-cloud-cli`
- Codacy Analysis CLI: `npm install -g @codacy/analysis-cli`
- `CODACY_API_TOKEN` environment variable or `codacy login` (credentials are shared at `~/.codacy/credentials`)

## Installation

### Antigravity

```sh
git clone https://github.com/toricodesthings/codacy-skills-v2.git
agy plugin install ./codacy-skills-v2
```

### Claude Code

The upstream plugin has the same marketplace and plugin names, so remove it first if you have it:

```sh
claude plugin uninstall codacy-skills@codacy
claude plugin marketplace remove codacy
```

Then install this one:

```sh
claude plugin marketplace add toricodesthings/codacy-skills-v2
claude plugin install codacy-skills@codacy
```

### OpenAI Codex

```sh
git clone https://github.com/toricodesthings/codacy-skills-v2.git ~/.codacy-skills
mkdir -p ~/.agents/skills
ln -s ~/.codacy-skills/.agents/skills/codacy ~/.agents/skills/codacy
```

### Gemini CLI

```sh
gemini extensions install https://github.com/toricodesthings/codacy-skills-v2.git --consent
```

## Local development

Run `claude --plugin-dir .` from the repo to load your working copy, and `/reload-plugins` after an edit. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT, see [LICENSE](LICENSE).
