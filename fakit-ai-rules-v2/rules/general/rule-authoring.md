# Rule authoring and agent readability

This repository supports three agent entry points:

- Cursor: `.cursor/rules/*.mdc`
- Claude Code: `CLAUDE.md`
- Codex and other agents: `AGENTS.md`
- Shared canonical index: `AI_RULES.md`

## How to write rules

- Keep each rule focused on one concern.
- Prefer short, enforceable instructions over abstract principles.
- Include examples only when they prevent recurring mistakes.
- Separate general engineering rules from rental-module domain rules.
- Avoid tool-specific wording in shared markdown files unless the section is explicitly tool-specific.
- Use stable filenames and prefixes:
  - `general-*` for common engineering rules.
  - `rental-*` for FAKIT rental/domain rules.

## Rule precedence

1. User's direct request in the current task.
2. Project safety and compatibility constraints.
3. Rental-domain rules when touching FA32/FA40/FA45/rental/inventory/contract/close/preselect/report logic.
4. General engineering rules.
5. Style preferences.

## Output expectation

When proposing changes, include:

- Files to change.
- Why each file is changed.
- Compatibility risks.
- Test or manual verification steps.
- Rollback notes when database, SQL, confirmation, closing, or document-number logic is involved.
