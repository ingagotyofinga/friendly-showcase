# Architecture

Friendly separates mobile interaction, authenticated application logic, imported evidence, and derived social history. The diagram shows the implemented high-level flow; optional inference is shown as disabled by default.

```mermaid
flowchart LR
    U[User] --> M[Expo mobile app<br/>React Native + TypeScript]
    M -->|Authenticated API requests| A[FastAPI backend]
    M -->|Sign-in and session| S[Supabase Auth]
    A -->|Validate user and scope data| S
    A -->|Owner-scoped reads and writes| DB[(Supabase PostgreSQL)]
    G[Google Calendar] -->|OAuth read-only access<br/>user-triggered sync| A
    A -->|Events and attendee evidence| DB
    DB -->|Identity evidence| R[Identity resolution]
    R -->|Deterministic rules and user decisions| DB
    R -.->|Optional; feature flag off by default| L[LLM provider]
    DB -->|Resolved people and events| H[Social-history materializer]
    H -->|Generated interactions and activity links| DB
    DB -->|Read-only overview and person history| A
    A -->|Plans, history, and review data| M
```

## Components

### Mobile application

The Expo app uses TypeScript and file-based navigation. It presents calendar connection and sync status, People and identity review, person history, and a people-first planning flow. The client requests only the data needed for the active screen; the People directory supports separate search and pagination.

### Backend and authentication

FastAPI provides authenticated endpoints. Requests are associated with the signed-in owner, and data access is scoped to that owner. Read-only dashboard and person-history endpoints expose derived social history without allowing the client to write event or interaction records through those reads.

### PostgreSQL data model

The schema keeps source events, participant evidence, identity references, people, interactions, activities, and event-activity associations distinct. Calendar-generated records are distinguishable from user-managed records. This preserves provenance and allows re-materialization without overwriting user-managed information.

### Calendar ingestion

Google Calendar access uses a read-only OAuth scope. The user initiates sync. The backend processes incremental changes, stores event and attendee evidence, and expands recurring series into individual occurrences over a rolling horizon. Sync and materialization paths are designed to be repeatable and to avoid duplicate records.

### Identity resolution and social history

Attendee evidence is not itself a confirmed Person. Deterministic matching and saved user choices are considered before optional inference. Once identities are resolved or corrected, the social-history path materializes the eligible person-event associations and activity links. Past, non-canceled events can represent presumed interactions; upcoming, canceled, declined, or missing events remain distinguishable evidence and are not counted as completed interactions.

## Important boundaries

- Calendar evidence is not attendance verification.
- Similar-looking events are not merged without reliable identity evidence.
- Explicit user corrections and rejections take precedence over automated suggestions.
- Optional identity inference and the relationship classifier are disabled by default.
- The planning flow can prepare a message for user-controlled sharing; it does not send messages or create calendar events.
