# Change-plan and response format rules

When implementing or proposing a change, prefer this structure:

1. Goal.
2. Files to change.
3. Backend changes.
4. Frontend changes.
5. SQL/database impact.
6. FA32/FA40/FA45 differences if applicable.
7. Test steps.
8. Rollback notes.

## Code delivery

- Provide complete methods/components when the user asks for directly usable code.
- Mark new code vs modified code clearly.
- Avoid vague placeholders like `// TODO implement` unless the user asks for a design only.
- For database logic, include bind parameters and assumptions.

## Risk language

Call out risky changes plainly:

- Changes touching close month.
- Document number generation.
- Confirmation/restore behavior.
- Contract stage locks.
- Stock reconciliation and inventory balance.
- Price calculation and effective dates.
