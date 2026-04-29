# Contract stage, lock, and pricing-date rules

## Stage concepts

- Stage 10: initial stage where users may still choose contract level.
- Stage 15: system-controlled level based on total contract value.
- Stage 85/90: mature or closed-like states depending on module behavior.

## Key-field lock principle

Once demand or movement forms exist, do not allow tightening key contract conditions so existing forms become invalid.

Examples:

- Original bounds `0.1–15`: allowing `0–16` is loosening.
- Original bounds `0.1–15`: changing to `1–7` is tightening and should be blocked if used.

## Stage 85 considerations

- Effective date and adjusted effective date may be allowed, but should respect closed periods.
- Future-dated adjusted pricing can be supported when not contradicting existing used data.
- If any form already used adjusted pricing, do not back-date adjusted effective date without a strict business-approved rule.

## Main/supplement contract relationship

If the main contract reached a closed/final state, supplement contracts should not tighten conditions merely because their own stage still appears early.

## Usage checks

Before allowing deletion/tightening, check whether contract items are used by QS/demand or movement documents.
