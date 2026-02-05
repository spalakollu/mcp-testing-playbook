# Failure Modes: What to Break in Tests

## Common MCP Failure Modes

MCP tools fail in predictable ways. Testing must intentionally provoke these failures to verify that the system degrades gracefully.

| Failure Mode | Description |
|--------------|-------------|
| Network failure | Tool cannot reach an external service. Connection refused, timeout, DNS failure. |
| Timeout | External call takes too long. Tool hangs or returns late. |
| Partial execution | Tool starts a multi-step operation, fails mid-way. Some side effects applied, some not. |
| Invalid input | Agent passes malformed or out-of-range arguments. |
| Rate limit | External API returns 429 or equivalent. |
| Permission denied | Scope check fails or external service returns 403. |
| Resource not found | Referenced resource (ID) does not exist. |
| Idempotency conflict | Same idempotency key used, but prior result unknown or stale. |
| Server crash | Tool process dies during execution. |

Each failure mode should have a corresponding test that simulates it and asserts correct handling.

## How to Intentionally Break Systems in Tests

### Network Failures

- **Inject failure**: Use a test double (mock, stub) that simulates connection refused, DNS failure, or socket timeout.
- **Assert**: Tool returns a clear error (not a raw exception). No partial side effects. Agent receives actionable information.

### Timeouts

- **Inject failure**: Configure external call with a short timeout. Use a slow or blocking test double.
- **Assert**: Tool returns within a bounded time. Returns timeout error, not hang indefinitely. No orphaned state.

### Partial Execution

- **Inject failure**: Simulate failure after step 1 of a multi-step operation (e.g., after creating a record but before sending notification).
- **Assert**: Tool reports failure. State is consistent (either fully rolled back or documented as partial). No silent half-applied changes.

### Invalid Input

- **Inject failure**: Pass null, empty string, wrong type, out-of-range value for required parameters.
- **Assert**: Tool rejects with validation error. No side effects. Error message is clear.

### Rate Limit

- **Inject failure**: Configure external service mock to return 429.
- **Assert**: Tool returns rate limit error. Does not retry indefinitely. Does not mask error as generic failure.

### Permission Denied

- **Inject failure**: Call with out-of-scope context or credentials that lack required permission.
- **Assert**: Tool returns permission error. No data leaked. No side effects.

### Resource Not Found

- **Inject failure**: Pass valid-format but non-existent ID.
- **Assert**: Tool returns not-found error. No 500. No partial behavior.

### Idempotency Conflict

- **Inject failure**: Replay same idempotency key when prior result is unknown (e.g., after crash).
- **Assert**: Tool either returns cached result, returns conflict with guidance, or fails safely. Does not duplicate side effects.

### Server Crash

- **Inject failure**: Kill tool process mid-execution (e.g., in integration test).
- **Assert**: Client receives connection error or timeout. No silent success. Idempotency key can be retried safely.

## Network Failures, Timeouts, Partial Execution

These three merit special attention because they are common in distributed systems and agents frequently retry.

**Network failures**: The agent will retry. The tool must be idempotent. Test that retry after simulated network failure produces correct outcome.

**Timeouts**: The agent may retry. The tool may have partially executed. Test that timeout is reported clearly and that retry does not duplicate work.

**Partial execution**: The worst case. State is inconsistent. Test that the tool either supports rollback or documents partial state. Test that retry does not corrupt state further.
