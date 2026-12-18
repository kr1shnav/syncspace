# SyncSpace architecture overview

## Scope and status

This document describes the intended architecture for SyncSpace. It is a design artifact, not an implementation specification that has already been built. The repository currently contains no synchronization engine, server, database schema, or SDK behavior.

SyncSpace will be a local-first Python SDK backed by SQLite on each device and a single deployable FastAPI service backed by PostgreSQL. The first release should keep the server modular but monolithic: authentication, synchronization endpoints, conflict handling, and persistence live behind one service boundary. Redis, Celery, and other distributed infrastructure are intentionally out of scope until measured requirements justify them.

## Architectural goals

- Make local writes immediately durable and usable while offline.
- Represent synchronization as explicit, inspectable operations.
- Make retries safe through stable operation identities and idempotent server handling.
- Preserve enough history and metadata to detect conflicts rather than silently overwriting data.
- Keep client, protocol, and server responsibilities independently testable.
- Prefer correctness and understandable recovery semantics over early throughput optimization.

## High-level architecture

```mermaid
flowchart LR
    App[Application] --> SDK[Client SDK]
    SDK --> Store[Local storage layer\nSQLite]
    SDK --> Tracker[Change tracking engine]
    Tracker --> Queue[Operation queue]
    Queue --> Manager[Synchronization manager]
    Manager <--> Protocol[Synchronization protocol]
    Protocol <--> API[FastAPI server]
    API --> ServerSync[Server synchronization service]
    ServerSync --> PG[(PostgreSQL)]
    ServerSync --> Conflict[Conflict resolution engine]
    API --> Devices[Device management]
```

## Core model

An application writes domain data through the SDK. The SDK commits the domain mutation and its corresponding local operation record in one SQLite transaction. The operation remains pending until the synchronization manager receives an acknowledged result from the server. The server assigns an ordered change position to accepted changes and exposes that position through a pull cursor.

The protocol is deliberately operation-oriented rather than row-diff-oriented. A client sends a batch of operations with their base version; the server accepts, rejects, or marks each operation as conflicted. A client pulls committed changes after a cursor and advances its cursor only after applying the batch transactionally.

## First-release boundaries

The first release should support one logical dataset or tenant boundary per sync session, explicit JSON-like records, a single canonical server, and deterministic conflict policies. It should not attempt multi-master server federation, arbitrary database replication, background worker infrastructure, schema migration orchestration, or transparent synchronization of every ORM.

## Important invariants

1. A successful local write always has a durable corresponding operation, or the entire transaction rolls back.
2. A server operation identifier is processed at most once semantically, even if its HTTP request is retried.
3. A pull cursor advances only in the same transaction that applies the pulled changes.
4. Conflicts are represented explicitly; a client never treats a rejected operation as acknowledged.
5. Device identity is separate from user identity and is revocable.
