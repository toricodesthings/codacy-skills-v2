# Coding Standards (CLI >= 1.19.0)

A coding standard sets the languages, tools and patterns for every repository linked to it (see [Coding Standard](./glossary.md#coding-standard)). `<standard>` is a name or an ID. These commands need an account token, and always take `<provider> <org>`.

## Commands

```bash
# List them, or show one: languages, repositories and enabled tools (short: stds, std)
codacy standards gh my-org
codacy standards gh my-org --drafts                              # unpublished versions. They list repositories, but have no effect on them
codacy standard gh my-org "Backend"
codacy standard gh my-org "Backend" --tool bandit                # patterns that are on for one tool

# Edit tools, patterns, name and languages
codacy standard gh my-org "Backend" --disable-tools pylint --enable-patterns Bandit_B101 --dry-run
codacy standard gh my-org "Backend" --enable-patterns Lizard_nloc-medium --parameter threshold=80 --dry-run
codacy standard gh my-org "Backend" --rename "Services" --languages Python,Go --dry-run

# Link repositories, and set as default for repositories added from now on
codacy standard gh my-org "Backend" --link-repos api,billing --unlink-repos web --set-default --dry-run

# Create from Codacy's defaults, from a repository's settings, or as a copy
codacy standard gh my-org --create "Python baseline" --languages Python --link-repos api --dry-run
codacy standard gh my-org --create "Services" --from-repository api --dry-run
codacy standard gh my-org --create "Backend strict" --from-standard "Backend" --dry-run

# Delete a coding standard and the drafts made from it, or only one draft by its ID
codacy standard gh my-org "Backend" --delete --dry-run
codacy standard gh my-org <draftId> --delete --dry-run
```

## Before creating, changing or deleting

One change can affect many repositories.
1. Run the command with `--dry-run` and show the user the result. An edit also says how many repositories it applies to.
2. Run it again with `-y` instead of `--dry-run` only after the user agrees to that result. If they already told you to go ahead without asking, still do the dry run first, and stop if it shows something they didn't mention.
3. Never use `--delete` unless the user asked to delete that coding standard. It can't be undone. To remove drafts, delete each draft by its ID, never the live coding standard. Codacy only matches drafts by name, so show the user what each one has first.

## What to expect

- **An edit gives the coding standard a new ID** and deletes its open drafts, also other people's. Afterwards use the name, or `newId` from `-o json`. Linking and the default setting keep the ID.
- **Any edit unlinks the repositories that have none of the coding standard's languages**, even if the languages don't change. The dry run lists them. Linking such a repository gives no warning, so compare the languages first.
- Edits can't be in the same command as `--link-repos`, `--unlink-repos`, `--set-default` or `--unset-default`. Run two commands.
- `--create` also takes `--link-repos` and `--set-default`. Make other changes afterwards, as an edit.
- `--languages` replaces the whole list. Adding a language turns on its default tools, and removing one can remove tools. The dry run lists both.
- `--parameter` needs exactly one pattern in `--enable-patterns`, and turns that pattern on if it was off. To only change a limit, first check with `--tool` that the pattern is on.
- A pattern can only change if its tool is on, so add `--enable-tools` if it's off.
- Use hyphens for the spaces in a tool name (CLI ≥ 1.19.1): `php-mess-detector`.
- `--from-repository` refuses a repository that follows a coding standard. If it follows one, copy that with `--from-standard`. If it follows several, no single copy has the same settings, so ask the user which one to copy, or link the other repositories to the same ones.
- A repository can follow several coding standards, so a pattern that you turn off in one can still be on through another, with its own limit. `codacy pattern gh my-org my-repo <tool> <patternId>` shows the values a repository uses and which coding standard sets them. After an unlink, the repository uses its own settings for the tools that no other coding standard covers.
- To find pattern IDs, use `--tool` above, or `codacy patterns gh my-org my-repo <tool> --search <text>` on any repository.
