# Codacy Cloud CLI

Query and update Codacy Cloud data using `codacy` (`@codacy/codacy-cloud-cli`). For local static analysis, use `playbooks/analysis-cli.md`. See [`../references/glossary.md`](../references/glossary.md) for Codacy terms and provider codes (`gh`, `gl`, `bb`).

## Contents

- [Setup & auth](#setup--auth)
- [Core behavior & reanalysis](#core-behavior--reanalysis)
- [Command reference](#command-reference)
- [Common workflows](#common-workflows)

## Setup & auth

Requires Node.js `^22.23.4`, `^24.22.1`, or `>=26.12.1`:

```bash
npm install -g @codacy/codacy-cloud-cli
codacy login                  # or: codacy login --token <token>, or export CODACY_API_TOKEN=<token>
codacy info                   # verify auth and list orgs
```

Account tokens come from Codacy > My Account > Access Management (<https://app.codacy.com/account/access-management>).

- **Repository (project) token:** Pass `--repository-token <token>` or set `CODACY_PROJECT_TOKEN` (for CI). Works only for `tools`, `tool`, `patterns`, `pattern`, `ignore-rules`, `ignore-rule`, `issues`, `repository` (without PRs), and `repository --reanalyze`. Precedence: `--repository-token` > `CODACY_PROJECT_TOKEN` > `CODACY_API_TOKEN` > `~/.codacy/credentials`.
- **Proxy:** Honors `HTTPS_PROXY`, `HTTP_PROXY`, `NO_PROXY`, `SSL_CERT_FILE`, and `NODE_EXTRA_CA_CERTS`.
- **Auto-detection:** Run inside a git repo to omit `<provider> <org> <repo>` (GitHub, GitLab, Bitbucket remotes). Use `--output json` (`-o json`) and redirect stderr (`2>/dev/null`) when piping to `jq`.

## Core behavior & reanalysis

- Data reflects the HEAD commit of the branch or PR.
- Config changes (tools, patterns, parameters, ignore rules) apply only on the next analysis.
- Org Coding Standards override repo settings, so the CLI refuses repo-level changes to what they enforce. Edit the standard instead ([`../references/coding-standards.md`](../references/coding-standards.md)), which affects every linked repo.
- Prefer `--reanalyze-and-wait` (`-w`), which polls every 10s (up to 20 min) and prints a delta report:

```bash
codacy repository --reanalyze-and-wait -o json 2>/dev/null   # blocks with delta report
codacy repository --reanalyze                                # fire-and-forget
```

For fire-and-forget, poll `codacy repository` until `"Finished X ago"` (table) or `startedAnalysis > triggerTime && endedAnalysis > startedAnalysis` (JSON).

## Command reference

### Account & repositories

```bash
codacy info
codacy repositories <provider> <org> [--search <name>]
codacy repository [gh org repo] [--add | --remove | --follow | --unfollow]
codacy repository [gh org repo] --link-standard <id> | --unlink-standard <id>
```

### Coding standards (CLI >= 1.19.0)

```bash
codacy standards <provider> <org> [--drafts]                        # short: stds
codacy standard <provider> <org> <name|id> [--tool bandit]          # short: std
```

Before creating, editing, linking, or deleting one, read [`../references/coding-standards.md`](../references/coding-standards.md): one edit can change or unlink many repositories.

### Issues (code quality)

```bash
codacy issues [--branch main] [--severities Critical,High] [--categories Security] [--tools eslint,semgrep] [--limit 500]
codacy issues -O -o json 2>/dev/null                # overview: totals per pattern, category, severity
codacy issue <issueId>                              # full details + vulnerable functions (SCA)
codacy issue <issueId> --ignore [--ignore-reason FalsePositive --ignore-comment "..."]
codacy issue <issueId> --unignore
codacy issues --severities Minor --categories CodeStyle --ignore   # bulk-ignore (-y skips prompt)
codacy issues --ignored                             # or: --false-positives
```

- Filters: `--branch`, `--patterns`, `--severities` (`Critical,High,Medium,Minor`), `--categories`, `--languages`, `--tools`, `--tags`, `--authors`, `--limit` (default 100, max 1000).
- Ignore reasons: `AcceptedUse` (default), `FalsePositive`, `NotExploitable`, `TestCode`, `ExternalCode`.

### Security findings

```bash
codacy findings [gh org [repo]] [--severities Critical,High] [--statuses Overdue,DueSoon] [--limit 500]
codacy findings gh <org> --scan-types ContainerSCA [--image nginx --image-tag 1.25.3]
codacy finding <provider> <org> <findingId> [--ignore --ignore-reason FalsePositive --ignore-comment "..." | --unignore]
```

- Filters: `--search`, `--severities` (`Critical,High,Medium,Low`), `--statuses` (`Overdue,OnTrack,DueSoon,ClosedOnTime,ClosedLate,Ignored`), `--categories`, `--scan-types`, `--image`, `--image-tag`, `--dast-targets`.

### Pull requests

```bash
codacy pull-requests [--state closed --base main --search "..."]     # short: prs
codacy pull-request <prNumber> [--diff | --issue <issueId>]
codacy pull-request <prNumber> --ignore-issue <issueId> [--ignore-reason FalsePositive]
codacy pull-request <prNumber> --unignore-issue <issueId>
codacy pull-request <prNumber> --ignore-all-false-positives
codacy pull-request <prNumber> --reanalyze | --reanalyze-and-wait
```

### Tools & patterns

```bash
codacy tools
codacy tool <tool> --enable | --disable | --configuration-file true
codacy patterns <tool> [--enabled] [--categories Security] [--search <id>] [--matches-stack]
codacy pattern <tool> <patternId> [--enable | --disable | --parameter key=value]
codacy patterns <tool> --categories CodeStyle --severities Minor --disable-all | --enable-all
```

- **Pagination caveat:** `codacy patterns` returns only the first 100 results and has no `--limit` flag; never treat its length as a total count. Query one pattern with `codacy pattern <tool> <patternId>` or `--search <id>`.
- **Cloud tool name vs config `toolId`:** Cloud commands use names from `codacy tools` (for example `Opengrep`, whereas local config uses `Semgrep`).
- **Tool names with spaces:** use hyphens (CLI >= 1.19.1), for example `php-mess-detector`.
- When `--configuration-file true` is set, managed patterns do not apply.

### Files & folders

```bash
codacy ls [--path src/website] [--sort issues --direction desc]
codacy directories --path src --plus-children                        # short: dirs
codacy file src/index.ts [--lines 40-120] [--no-source] [--branch develop]
```

### Ignore rules (CLI >= 1.18.0)

```bash
codacy ignore-rules [--sources user,autoconfig] [--search docs/] [--tools eslint] -o json   # short: igrs
codacy ignore-rules --add "docs/**" --add generated/schema.ts [--tools eslint,pmd] [--reason "..."] [--dry-run]
codacy ignore-rules --sources autoconfig --delete [--dry-run | -y]
codacy ignore-rule <id> [--tools eslint,pmd | --all-tools] [--reason "..."] [--delete -y]   # short: igr
```

- `--delete` with `--tools` removes only those tools from each matching rule, and deletes a rule left with no tool.
- `--sources`: `user`, `autoconfig`, `default` (`default` rules cannot be deleted). `--type file|glob` overrides auto-detection (literal path with `/` defaults to `file`).

### Container images

```bash
codacy images gh <org>                                               # short: imgs
codacy image gh <org> <name> [--tag 1.2.3]                           # short: img
codacy image gh <org> <name> --tag 1.2.3 --upload ./sbom.json --environment production --repository <repo>
codacy image gh <org> <name> --delete --keep-latest 10 --dry-run
```

### Importing configuration

```bash
codacy tools --import [.codacy/codacy.config.json] [--dry-run] [--source user|autoconfig] [--ignore-rules-report report.json] [-y] [--force]
```

- `.codacy/codacy.config.json` is local-only; committing it does not update Cloud. `--import` is the only way to sync it.
- Preserves cloud-only tools and respects local-config-file mode.
- Adds `exclude` globs as ignore rules (CLI >= 1.17.0) unless the repo has a `.codacy.yaml`. The command exits `0` even when some rules fail, so read the `conflicts` and `fixable` lists in the `--ignore-rules-report` JSON.
- `--force` unlinks org Coding Standards before importing; use only with explicit user approval.

## Common workflows

- **SCA reachability audit (one or multiple repos):**
  ```bash
  codacy findings gh <org> <repo> --scan-types SCA -o json 2>/dev/null
  ```
  Keep findings where `advisoryInformation.vulnerableFunctions` is a non-empty array. Check `dependencyChains` (1 item = Direct, 2+ = Transitive; missing = unknown, not Direct). Search the local checkout for calls to those functions (including wrappers/re-exports), report reachability per repo, and wait for user confirmation before ignoring with `--ignore-reason NotExploitable` or upgrading.
- **Noise check:** Run `codacy issues -O` as a table. It ends with suggested disable commands, which `-o json` leaves out.
