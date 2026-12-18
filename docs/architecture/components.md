# Components and responsibilities

## Client SDK

The public Python API used by application developers. It exposes local reads and writes, dataset/session configuration, synchronization triggers, status, and conflict callbacks or inspection APIs. It owns no network policy beyond delegating synchronization to the manager. The SDK must not require the application to understand SQLite tables or wire-level cursors.

## Local storage layer

Owns SQLite connections, migrations, transactions, domain records, operation records, conflict records, device metadata, and pull cursors. It provides narrow repository interfaces to the other client components. It should use WAL mode where supported, short transactions, and a single clear ownership model for connections.

## Change tracking engine

Turns an accepted local mutation into an operation containing the dataset, record identity, mutation type, payload or patch, base version, and stable operation ID. Tracking belongs inside the local write transaction. Server-originated changes must be marked as remote application work so they do not create new outbound operations.

## Operation queue

Stores pending, in-flight, acknowledged, rejected, and conflicted operations. It selects batches in deterministic order, records retry metadata, and prevents an operation from being lost when a process exits. Queue state is local bookkeeping, not a replacement for the server's authoritative change log.

## Synchronization manager

Coordinates push and pull, connectivity failures, backoff, batch sizing, cancellation, and state transitions. It can run on demand or be called by an application scheduler; no Celery or always-on worker is required for the first release. It must be safe to resume after interruption.

## Synchronization protocol

Defines versioned request/response envelopes, authentication context, device identity, dataset identity, batch limits, cursors, acknowledgements, conflicts, and error categories. Protocol contracts should be independent of FastAPI route implementation and should make retry behavior explicit.

## FastAPI server

Provides authenticated device registration/revocation, push, pull, health, and limited conflict-resolution endpoints. Route handlers validate envelopes and call application services; they should not contain transaction or conflict policy directly.

## PostgreSQL persistence layer

Stores users/tenants, devices, records or canonical document state, accepted operations, change-log entries, idempotency keys, conflict records, and authorization metadata. PostgreSQL transactions enforce uniqueness and ordering guarantees. The persistence layer should hide SQL details from synchronization services.

## Conflict resolution engine

Classifies stale-base writes and incompatible concurrent changes, then applies a configured policy. The first release should support explicit policies such as last-write-wins for selected fields and manual resolution records. It must retain enough information to explain the decision and must never silently convert a conflict into a successful acknowledgement.

## Device management

Registers a device per user (or tenant membership), issues or associates credentials, tracks last-seen metadata, and supports revocation. A device ID is stable for the local installation but is not a substitute for authentication. Revocation must prevent future push/pull while preserving server auditability.

## Boundaries

The client is authoritative for immediate local availability; the server is authoritative for accepted global ordering and shared state. SQLite and PostgreSQL are not synchronized by copying database rows. They communicate only through the protocol's operations and change batches.
