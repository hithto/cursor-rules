# Tool compatibility notes

## Cursor

Cursor reads project rules from `.cursor/rules`. This package keeps flat `.mdc` files with `general-*` and `rental-*` prefixes so the rule list is easy to scan and version-control.

## Claude Code

Claude Code reads `CLAUDE.md` from the project root as a project memory/instruction file. This package keeps `CLAUDE.md` concise and points to `AI_RULES.md` plus detailed rules.

## Codex / AGENTS-compatible tools

Codex reads `AGENTS.md` before work. This package keeps a root-level `AGENTS.md` with stable repository expectations and points to detailed rules. For specialized areas, optional nested `AGENTS.md` files can be copied from `templates/nested-agents/` into real project folders.

## Why not one giant file?

A giant instruction file is easy to ignore, hard to update, and may exceed context limits. This package uses small focused files:

- Root entry files for discovery.
- General rules for common engineering.
- Rental rules for domain behavior.
- Cursor `.mdc` copies for automatic activation.
