# Identity resolution: evidence before certainty

Identity resolution asks **who an attendee reference represents**. It is separate from relationship classification, which asks what kind of relationship the user has with an already identified person. Friendly keeps these questions separate in both data flow and user experience.

## Evidence model

Calendar events contribute attendee identifiers and observed display names. These are evidence, not a person record. Friendly preserves the distinction so a display name, an email address, a company label, or a mention in a group event does not silently become a confirmed human identity. The review UI can expose useful event context while keeping raw technical identifiers out of the main view.

Deterministic processing handles only cases supported by the current rules. For example, a consistent attendee name associated with an email can support creating and linking a Person when there is no conflicting evidence, ambiguous existing profile, resource/company label, or protected user decision. Email-only records are not converted into guessed names. Saved ignores, corrections, and rejected matches constrain later processing.

## Optional inference path

When explicitly enabled, the LLM path is a bounded evidence-analysis step, not an unrestricted database agent. In broad terms, it:

1. Selects an unresolved identity with eligible evidence.
2. Builds a compact, evidence-specific snapshot instead of sending raw calendar payloads.
3. Reuses a cached result when the relevant evidence fingerprint is unchanged.
4. Requests a constrained proposal and validates its target and cited evidence against the current snapshot.
5. Rejects proposals that conflict with user decisions, rely on unsupported evidence, or have become stale.
6. Applies only according to the configured operating mode; a review gate is available for experiments.

Paid identity inference is disabled by default. A proposal is not a calibrated probability or a fact. The system is designed to leave insufficiently supported identities unresolved rather than force a match.

## Correctness and tradeoffs

The implementation favors traceability and recoverability over maximizing automatic match rate. It avoids matching a name in an event title to an attendee email solely because both occur in the same event; group titles can refer to someone else. Rejected candidates and explicit user corrections remain protected. Before applying a proposal, evidence is checked again so an old answer cannot overwrite a decision made against newer data.

Calendar sync and identity updates can affect derived interactions. The application refreshes social history after relevant sync or identity changes, while idempotent materialization prevents a retry from creating duplicate person-event interactions. This keeps identity changes connected to history without making the source calendar records disappear.

## Evaluation and limits

The project includes tests for deterministic eligibility, preserved overrides, duplicate prevention, stale evidence, owner isolation, and downstream history refresh. An experimental relationship classifier was evaluated separately and integrated as an optional suggestion-only feature; its training set was small and imbalanced, so its scores are not treated as authoritative. The classifier is disabled by default. Neither its artifact nor its private training data belongs in this repository.

The goal is not perfect reconstruction of a person’s social life. Friendly externalizes a useful, correctable model from available evidence while preserving uncertainty and user control.
