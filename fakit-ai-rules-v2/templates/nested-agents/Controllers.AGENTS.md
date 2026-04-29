# AGENTS.md — Controllers-specific guidance

Use this as a nested Codex instruction file only if copied into `Controllers/`.

- Keep controllers thin.
- Use request/response DTOs.
- Return unified ApiResponse shape.
- Do not leak raw exceptions.
- For FA32/FA40/FA45 controllers, read `../rules/rental/domain-context.md` and the specific rental rule first.
