# AI Rules Index — FAKIT Vue 3 + ASP.NET 8 + Vite

This file is the shared entry point for AI coding tools. It separates common engineering rules from FAKIT rental-module domain rules.

## Entry points by tool

| Tool | Primary file/folder |
|---|---|
| Cursor | `.cursor/rules/*.mdc` |
| Claude Code | `CLAUDE.md` plus this file |
| Codex / AGENTS-compatible tools | `AGENTS.md` plus this file |
| Generic agents | this file plus `rules/general/` and `rules/rental/` |

## Rule groups

### General engineering rules

Use these for all Vue 3, Vite, ASP.NET 8, Oracle, API, UI, and security work:

- `rules/general/project-context.md`
- `rules/general/rule-authoring.md`
- `rules/general/vue3-vite-style.md`
- `rules/general/bootstrap-enterprise-ui.md`
- `rules/general/frontend-api-client.md`
- `rules/general/table-pagination.md`
- `rules/general/modal-form-workflow.md`
- `rules/general/aspnet8-controller-api.md`
- `rules/general/api-response-contract.md`
- `rules/general/service-dto-validation.md`
- `rules/general/error-logging.md`
- `rules/general/oracle-dbfunc-sql.md`
- `rules/general/security-audit.md`
- `rules/general/change-plan-output.md`

### Rental module rules

Use these when touching FA32/FA40/FA45, rental documents, inventory close, preselect, contracts, pricing, or reports:

- `rules/rental/domain-context.md`
- `rules/rental/doc-number-confirm-restore.md`
- `rules/rental/inventory-snap-close.md`
- `rules/rental/preselect-workflow.md`
- `rules/rental/contract-stage-locks.md`
- `rules/rental/lot-sorting-pricing.md`
- `rules/rental/reports-excel-export.md`

## How agents should choose rules

- Frontend-only task: read project context + Vue/Vite + UI + API client + pagination/modal if relevant.
- Backend API task: read project context + ASP.NET + API response + DTO/validation + error/logging.
- SQL/data task: read project context + Oracle/DBFunc + security/audit.
- Rental task: read all relevant rental rules plus the general rule for the touched layer.
- Report task: read report rule + Oracle/DBFunc + API response if the UI/API changes.

## Golden constraints

- Preserve existing architecture unless the user explicitly asks for a redesign.
- Keep general engineering rules separate from rental domain rules.
- Do not change database structure, document number semantics, confirmation/restore behavior, or close-month logic without calling out risk and rollback.
- Always state FA32 and FA40 differences when both are affected.
