# AGENTS.md — Instructions for Codex and AI Coding Agents

## Repository expectations

This repository is a Vue 3 + Vite + Bootstrap 5 frontend with ASP.NET 8 Controller-based backend, Oracle database, and existing `DBFunc` / `SqlHelper` data access. It includes a specialized FAKIT rental module.

Read `AI_RULES.md` before doing multi-file work. Use the detailed rules under:

- `rules/general/` for common engineering rules.
- `rules/rental/` for FAKIT rental domain rules.
- `.cursor/rules/*.mdc` for Cursor-compatible copies of the same rules.

## Rule selection

- Frontend changes: read `rules/general/vue3-vite-style.md`, `bootstrap-enterprise-ui.md`, `frontend-api-client.md`, and related pagination/modal rules.
- Backend API changes: read `rules/general/aspnet8-controller-api.md`, `api-response-contract.md`, `service-dto-validation.md`, and `error-logging.md`.
- SQL/data changes: read `rules/general/oracle-dbfunc-sql.md` and `security-audit.md`.
- Rental-module changes: read `rules/rental/domain-context.md` plus the specific rental rule for the touched area.

## Do not do these unless explicitly requested

- Do not rewrite Controller-based APIs into Minimal APIs.
- Do not replace `DBFunc` / `SqlHelper` with EF Core.
- Do not remove Razor Views or legacy jQuery flows without a compatibility plan.
- Do not change route names, action names, field names, document number behavior, or close-month semantics without stating migration risk.
- Do not expose stack traces, connection strings, SQL secrets, tokens, or raw exception details.

## Coding conventions

- New Vue components: Vue 3 Composition API with `<script setup>`.
- UI: Bootstrap 5 enterprise back-office style.
- API responses: `{ success, message, data, errors, statusCode }`.
- Paging requests: `{ page, pageSize, sortBy, ascending }`.
- SQL: bind parameters such as `:PROJECT_ID`, not string concatenation.

## Change output requirements

For any non-trivial change, provide:

1. Files changed.
2. Why each file changed.
3. Backend/frontend/database impact.
4. Rental-module impact when applicable.
5. Test steps.
6. Rollback notes for high-risk areas.
