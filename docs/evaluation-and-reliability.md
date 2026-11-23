# Evaluation and reliability

Friendly combines database invariants, isolated fixtures, API checks, and device review because correctness spans more than one layer.

## Testing approach

The private project’s validation has included:

- Python tests for API behavior, identity eligibility, stale-proposal protection, ownership boundaries, sync recovery, recurring occurrences, and social-history materialization.
- SQL regression tests for migrations, preservation, and owner-scoped policies.
- Mobile tests for screen state, grouping and sorting, search, identity review, history presentation, and planning flows.
- TypeScript, lint, formatting, and Expo diagnostics.
- Manual Expo Go review of key flows on an iPhone, including calendar management, identity review, People history, and the two-step planning experience.

These are project validation practices, not a claim that every future integration or edge case is complete. The application remains in development.

## Reliability decisions

- **Idempotency:** Repeated calendar sync and materialization should converge on the same event and interaction records rather than duplicate them.
- **Incremental sync recovery:** Sync state is tracked so incremental changes can be applied and expired sync tokens can be recovered through a bounded full-sync path.
- **Recurring events:** Individual occurrences are represented with their series relationship; occurrence identity and source status are preserved across repeated syncs.
- **Change-sensitive updates:** Imported event timestamps are touched only when derived fields actually change, avoiding unnecessary downstream churn.
- **Preservation:** Calendar-generated records are distinguishable from user-managed records. Cancellations, missing source events, and identity corrections are handled without treating absence as proof of a completed interaction.
- **Bounded inference:** Optional inference has feature gates, compact context, caching, output validation, and budget controls. No paid inference is enabled by default.

## Research-oriented engineering

Several decisions were treated as hypotheses to test rather than assumptions: whether attendee names are sufficient to create a person, whether repeated calendar appearances mean the same person, how rescheduled occurrences can be recognized safely, and how to reduce identity-review burden without silently making uncertain matches. Tests and controlled review flows were used to probe these boundaries.

No benchmark result or model confidence is presented as proof of real-world identity accuracy. The classifier experiment used a small, imbalanced dataset and remains optional.
