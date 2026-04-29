# CLAUDE.md — Project Memory for Claude Code

Read this first. Then read `AI_RULES.md`. For detailed rules, load only the files relevant to the task from `rules/general/` and `rules/rental/`.

## Project summary

This is a Vue 3 + Vite + Bootstrap 5 frontend with ASP.NET 8 Controller-based backend, Oracle database, and existing `DBFunc` / `SqlHelper` data-access patterns. It is an enterprise back-office system with a specialized FAKIT rental module.

## Rule separation

- General rules live in `rules/general/`.
- Rental-module domain rules live in `rules/rental/`.
- Cursor-specific rules live in `.cursor/rules/*.mdc`.
- Do not merge rental domain constraints into generic frontend/backend advice unless the task touches rental behavior.

## Default working agreements

- Preserve existing Controller/Razor/jQuery/DBFunc architecture unless the user explicitly asks to modernize.
- Prefer incremental, compatible changes.
- Use Vue 3 Composition API and `<script setup>` for new Vue components.
- Use Bootstrap 5 enterprise back-office patterns: search card, toolbar, compact table, pagination, modal.
- Use unified API response: `success`, `message`, `data`, `errors`, `statusCode`.
- Use Oracle bind parameters. Do not concatenate user input into SQL.
- Do not leak raw exception details to frontend users.

## Rental-module warning zones

Before changing these areas, read the matching `rules/rental/*.md` file:

- FA32 / FA40 document number, confirmation, restore, print.
- Inventory reconciliation, snapshot, apply, close month.
- Preselect/checking material workflow.
- Contract stage/key-field locks.
- Lot sorting and pricing effective dates.
- ReportFA43/FA44/FA72 exports and grouping.

## Required response structure for code changes

When proposing a change, include:

1. Files to change.
2. Backend changes.
3. Frontend changes.
4. SQL/database impact.
5. FA32/FA40/FA45 differences if relevant.
6. Test steps.
7. Rollback notes for risky changes.
