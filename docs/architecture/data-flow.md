# Data flows

## Local write lifecycle

1. The application calls an SDK write API.
2. The SDK validates the mutation and loads the current local record/version.
3. In one SQLite transaction, the storage layer updates the local record, creates an operation with a new operation ID and base version, and updates local metadata.
4. The transaction commits; the application can read the new value immediately.
5. The operation queue exposes the operation as pending. Synchronization may happen immediately or later.

If any part fails, the transaction rolls back and neither the record nor its outbound operation is visible as committed.

## Offline operation lifecycle

An operation starts as `pending`, becomes `in_flight` for a particular attempt, and returns to `pending` after a retryable failure. A successful server acknowledgement marks it `acked`; a permanent validation or authorization error marks it `rejected`; a stale-base or semantic collision marks it `conflicted`. Process termination can leave an operation `in_flight`; startup recovery resets leases whose expiry has passed to `pending`.

## Push synchronization

```mermaid
sequenceDiagram
    participant App
    participant SDK
    participant SQLite
    participant Manager
    participant API
    participant PG

    App->>SDK: request sync
    SDK->>SQLite: select pending batch
    SDK->>Manager: batch + device cursor
    Manager->>API: push(operation IDs, base versions, mutations)
    API->>PG: transaction: idempotency + validation + apply
    PG-->>API: ack / conflict / rejection per operation
    API-->>Manager: batch result + server positions
    Manager->>SQLite: atomically update queue and local state
    Manager-->>App: sync status
```

The server checks operation IDs before applying business logic. A duplicate request returns the original result. The client marks only explicitly acknowledged operations as complete; unresolved operations remain inspectable.

## Pull synchronization

The client sends its last applied cursor for a dataset. The server returns changes strictly after that cursor, with a next cursor and a flag indicating whether more pages exist. The client applies remote changes and advances the cursor in one SQLite transaction. If applying the page fails, the transaction rolls back and the same cursor is retried. Page size limits bound memory and transaction duration.

## Conflict detection and resolution

The operation carries the client's base version (or base hash) for the record. The server compares it with the current canonical version. If they match, the mutation can be applied. If they differ, the server evaluates the configured policy and records the competing versions and decision. A conflict response contains a stable conflict ID and enough current state for the client to expose or resolve it. Resolution is a new operation referencing the conflict, not a mutation of historical results.

## Retry and recovery

Network timeouts, connection failures, and 5xx responses are retryable; authentication failures, malformed payloads, revoked devices, and unsupported protocol versions are not automatically retried. The manager uses bounded exponential backoff with jitter and persists the next-attempt time. Request timeouts do not imply server failure, so every retried push relies on idempotency. On startup, expired in-flight leases are returned to the pending state. Pull retries the same cursor until a page commits.

## End-to-end flow

```mermaid
flowchart TD
    A[Local SDK write] --> B[SQLite transaction]
    B --> C[Pending operation]
    C --> D{Connectivity}
    D -- no --> C
    D -- yes --> E[Push batch]
    E --> F{Server result}
    F -- acknowledged --> G[Mark acked]
    F -- retryable --> C
    F -- conflict --> H[Persist conflict]
    F -- rejected --> I[Persist rejection]
    G --> J[Pull after cursor]
    J --> K[Apply remote page + advance cursor]
    H --> L[Resolve explicitly]
    L --> C
```
