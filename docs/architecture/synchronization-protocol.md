# Synchronization protocol

## Protocol shape

The protocol should use versioned JSON envelopes over HTTPS. The first release can expose:

- `POST /v1/devices` — register a device within an authenticated user/tenant.
- `POST /v1/sync/push` — submit a bounded batch of operations.
- `POST /v1/sync/pull` — request changes after a dataset cursor.
- `POST /v1/conflicts/{conflict_id}/resolve` — submit an explicit resolution operation.
- `DELETE /v1/devices/{device_id}` — revoke a device.

Exact routes remain an unresolved API design decision; the resource semantics matter more than the route spelling at this stage.

## Push request semantics

A push request contains protocol version, device ID, dataset ID, request ID, and an ordered list of operations. Each operation contains:

- `operation_id`: globally unique, client-generated UUID.
- `record_id`: stable identity within the dataset.
- `kind`: create, update, delete, or future operation type.
- `payload` or patch: the intended mutation.
- `base_version`: the version observed when the local write was made.
- `client_created_at`: informational only; server time controls ordering.

The server returns one result per operation: `acked`, `already_applied`, `conflicted`, or `rejected`, plus the canonical record/version when needed. `already_applied` is a successful idempotent replay result.

## Pull request semantics

A pull request contains dataset ID, device ID, and an opaque cursor. The response contains a bounded list of committed changes, `next_cursor`, `has_more`, and optional invalidation/resync information. Cursors are opaque to clients and must not be constructed by concatenating timestamps.

The server's change log is append-only for the retention period. A monotonically increasing per-dataset position is the simplest first-release cursor. If retention removes history before a client's cursor, the server returns a resync-required error rather than silently omitting changes.

## Ordering and visibility

PostgreSQL assigns a server change position only after the canonical mutation and its change-log entry are part of the same committed transaction. Pull never exposes an uncommitted position. Concurrent transactions may receive positions in commit/order allocation order; clients must not infer wall-clock ordering from them.

## Idempotency and retries

`operation_id` is unique within the server's logical namespace, with a database unique constraint. The server stores the original result (including conflict or rejection) so a repeated operation returns the same semantic outcome. A request-level ID can be retained for tracing, but operation-level idempotency is the correctness mechanism.

## Authentication and device identity

Every sync request is authenticated and scoped to a user/tenant and device. The server verifies that the device belongs to that scope and is active. Device credentials should be revocable and rotated without changing the logical device ID. Authentication details are intentionally left open to the deployment environment; the protocol must not embed a specific identity provider.

## Error categories

- `retryable`: network failure, timeout, temporary server unavailability.
- `rate_limited`: retry after server-provided delay.
- `unauthorized` or `device_revoked`: surface to the application; do not retry blindly.
- `invalid_operation`: permanent client error; reject and preserve diagnostics.
- `conflict`: domain outcome requiring policy or user action.
- `cursor_expired`: client must perform a defined resync flow.
- `protocol_unsupported`: client/server compatibility issue.

## Compatibility

Requests and responses include a protocol version. Additive fields should be tolerated; behavior-changing changes require a new version or explicitly negotiated capability. The SDK should reject unknown required semantics rather than pretending they are understood.
