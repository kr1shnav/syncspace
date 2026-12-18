# Architecture decisions and trade-offs

## SQLite schema strategy

Recommendation: keep application records in a namespaced data table or documented record representation, with separate internal tables for `operations`, `conflicts`, `sync_cursors`, `devices`, and schema metadata. Use migrations tracked by an internal schema version.

This keeps synchronization metadata separate from application data and makes queue recovery queryable. A table-per-application-model design is more natural for typed applications but requires SDK-specific schema integration and migration coordination. An opaque JSON document table is easier for the first SDK but weakens indexing and relational constraints. The first release should choose a constrained record model and document its limits rather than pretending to support arbitrary ORM schemas.

## PostgreSQL schema strategy

Recommendation: use normalized control tables (`devices`, `datasets`, `operations`, `conflicts`, `sync_cursors` where needed) and a canonical record table plus append-only `change_log`. Put unique constraints on `(namespace, operation_id)` and stable record identity. JSONB can hold payloads while indexed columns hold routing, versions, and timestamps.

Fully normalized domain tables give stronger query constraints but force SyncSpace to own application schema evolution. A document/JSONB model is more flexible for a synchronization service but moves validation into application code. The boundary between SyncSpace metadata and application domain storage remains unresolved and should be decided before server implementation.

## Operation identification

Use a client-generated UUIDv4 or UUIDv7 as `operation_id`, scoped by authenticated tenant/device namespace and enforced uniquely by PostgreSQL. UUIDv4 avoids ordering assumptions; UUIDv7 improves diagnostics and locality but can expose timing and is not a substitute for server ordering. The server change position remains authoritative for pull ordering.

## Versioning strategy

Use a per-record integer version on the canonical server record and include the observed `base_version` in each mutation. This is easy to compare and explain. Hashes may supplement versions for integrity but do not replace them. A global version is simpler for cursors but creates contention and makes independent datasets needlessly coupled. Vector clocks provide richer causality but add payload, storage, and conflict complexity; defer them unless multi-master causality becomes a real requirement.

## Synchronization cursor

Use an opaque monotonic per-dataset server change position. A timestamp cursor is vulnerable to clock skew and ties; a composite timestamp/ID cursor is workable but leaks implementation details. A database sequence or committed position is straightforward, provided retention and cursor-expiration behavior are specified. Cursor advancement is client-local and transactional with applying the page.

## Idempotency mechanism

Use a durable unique operation ID plus stored outcome. A short-lived HTTP idempotency cache alone fails after eviction or restart. Storing every operation forever may be expensive, so retention/compaction is an unresolved operational decision; compaction must not remove records needed to answer valid retries.

## Transaction boundaries

Client local write: record mutation, outbound operation, and relevant metadata in one SQLite transaction. Client pull: apply the complete page and advance the cursor in one transaction. Client push acknowledgement: update queue state and apply any server canonical result atomically.

Server push: authenticate and validate outside the database transaction where possible, then atomically check idempotency, check base version, apply or record the outcome, and append a change-log entry. Do not hold a database transaction across network calls. Batch transactions reduce overhead but increase lock duration; the first release should use bounded batches and define whether a batch is all-or-nothing or per-operation. Per-operation outcomes are recommended for usability, with each operation independently atomic.

## Conflict resolution

Recommendation: detect conflicts using base versions and begin with explicit, deterministic policies: last-write-wins only where the domain can tolerate it, field-level merge only for declared fields, and manual resolution for otherwise incompatible edits. Automatic merges are attractive but can silently corrupt meaning. Every decision should retain both competing versions, the policy, and the resulting operation. Resolution should be a new idempotent operation.

## Why no Redis or Celery yet

The first release can perform synchronization through client-triggered FastAPI requests and database-backed state. Redis would add an availability and consistency dependency without being required for correctness. Celery would be useful for long-running server jobs, but background sync is primarily a client concern at this stage. Revisit both after measuring queue volume, fan-out, latency, or server-side work that cannot fit within request limits.

## Risks and unresolved questions

- The exact domain record model and whether SyncSpace owns or merely embeds application schemas.
- Authentication provider, token format, tenant model, and authorization granularity.
- Whether one device may have multiple local SQLite databases or datasets.
- Change-log retention, compaction, and cursor-expiration/resync behavior.
- Maximum operation/page sizes and behavior for large payloads or blobs.
- Delete/tombstone retention and resurrection semantics.
- Whether field-level patches are required in the first release or whole-record mutations suffice.
- How manual conflicts are presented and resolved by SDK consumers.
- Encryption at rest and protection of sensitive local data.
- Schema migration compatibility between older SDKs and newer servers.
- Whether server-side canonical records are owned by SyncSpace or projected from an application service.
