# Friendly — social history, with less mental overhead

Friendly is an in-progress mobile application exploring how calendar evidence can help people remember shared experiences and make plans. It addresses a small but persistent problem: meaningful social context is scattered across events and personal memory, so following up or planning something together can take more effort than it should.

This repository is a **public project showcase**, not the application source. The primary Friendly source repository remains private.

Created by [Inga Girshfeld](https://github.com/ingagotyofinga).

## My role

I am Friendly’s creator and developer. I set the product direction, worked through architecture and safety tradeoffs, implemented and iterated on the application, and validated key flows with automated tests and hands-on iPhone review. AI coding tools assisted parts of implementation and review; I do not present the code as exclusively hand-written.

## Technology

- **Mobile:** React Native, TypeScript, Expo, and Expo Router
- **Backend:** Python and FastAPI
- **Data and authentication:** PostgreSQL through Supabase, with owner-scoped access controls
- **External source:** Google Calendar OAuth with read-only calendar access
- **Validation:** Python/API tests, mobile tests, SQL regression tests, TypeScript, linting, and device testing

## Implemented work

- Calendar connection and user-triggered synchronization, including incremental sync and recurring-event occurrence handling.
- An identity-resolution workflow that keeps observed calendar evidence separate from confirmed people, applies deterministic safeguards, and supports user correction. Optional identity inference is feature-flagged off by default.
- Social-history materialization from calendar events, with idempotency protections and distinct handling for completed, upcoming, canceled, declined, and missing events.
- Authenticated, owner-scoped read-only APIs for a People overview and paginated person history.
- Phone-first People, identity-review, and planning flows. The planner can use known plans and shared-activity evidence and prepare a user-controlled message draft; it does not send messages or create calendar events.
- An optional relationship-category classifier integration that provides suggestions only and is disabled by default. Its experimental model and training data are not part of this showcase.

These capabilities describe the implemented project, not a launched service. The application is still under active development and is not publicly deployed.

## Engineering focus

Friendly has required careful decisions about what imported evidence can and cannot establish. A calendar attendee is not automatically a confirmed person; an event is not proof of attendance; and a model score is not a calibrated probability. The implementation preserves source evidence, makes generated records repeatable, protects explicit user decisions, and leaves uncertain cases unresolved for review.

The project also treats synchronization as a consistency problem: repeated syncs should not duplicate occurrences or interactions, and unchanged derived event data should not churn update timestamps. Identity changes need to refresh the social history that depends on them.

See the [architecture overview](docs/architecture.md), [identity-resolution deep dive](docs/identity-resolution.md), and [evaluation and reliability notes](docs/evaluation-and-reliability.md).

## Current boundaries and roadmap

Friendly currently focuses on calendar evidence. Text-message, Instagram, and Partiful integrations; adaptive questions; recommendation systems; and automatically suggested social groups are future work, not implemented capabilities. Draft autosave and resuming an unfinished plan are also recorded as follow-up work.

Paid identity inference and the relationship classifier are disabled by default. The app does not infer that a person attended an event merely because it appears on a calendar.

## Privacy

This showcase contains no application source, credentials, environment files, database exports, logs, model binaries, private training records, or personal calendar/contact data. No screenshots are included: available captures contain real personal information, and this project summary does not need them.
