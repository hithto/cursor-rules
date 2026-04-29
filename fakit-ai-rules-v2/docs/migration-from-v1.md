# Migration from v1 package

## Old structure

The first package mixed common engineering rules and rental-module domain rules in one `.cursor/rules` list.

## New structure

- `general-*`: common engineering and platform rules.
- `rental-*`: FAKIT rental-module domain rules.
- `AI_RULES.md`: shared index.
- `CLAUDE.md`: Claude Code entry point.
- `AGENTS.md`: Codex/agents entry point.
- `rules/general/` and `rules/rental/`: tool-neutral Markdown copies.

## Suggested migration

1. Back up existing `.cursor/rules`.
2. Replace old generated rules with the new `.cursor/rules/*.mdc` files.
3. Copy `AI_RULES.md`, `CLAUDE.md`, `AGENTS.md`, `rules/general/`, and `rules/rental/` to project root.
4. If the repository already has `AGENTS.md` or `CLAUDE.md`, merge the content manually rather than overwriting.
5. Commit the changes together so future AI sessions see a consistent rule set.
