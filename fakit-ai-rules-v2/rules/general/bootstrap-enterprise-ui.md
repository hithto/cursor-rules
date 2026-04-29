# Bootstrap 5 enterprise UI rules

This system is an ERP/MIS-style back office. Prioritize clarity, density, and predictability over decorative effects.

## Standard page layout

1. Page title and brief status hint.
2. Search card.
3. Toolbar with primary actions.
4. Compact table.
5. Pagination bar.
6. Detail/create/edit modal.
7. Optional print preview modal.

## Bootstrap conventions

- Search panels use `card shadow-sm mb-3`.
- Tables use `table table-sm table-hover table-bordered align-middle` unless a page already has a fixed convention.
- Action buttons use `d-flex justify-content-end gap-2`.
- Status uses badges rather than raw text when it improves scanning.
- Keep modal primary actions on the right side and destructive actions visually separated.

## Enterprise back-office UX

- Use concise labels and stable button placement.
- Never hide critical actions behind hover-only UI.
- Use explicit disabled reasons for blocked actions such as close day, confirmed document, closed month, or insufficient status.
- For FA32/FA40/FA45-related pages, keep button behavior consistent across list and detail modal where possible.
