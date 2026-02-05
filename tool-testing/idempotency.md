# Idempotency for MCP Tools

## Why Agents May Retry Tool Calls

Agents retry tool calls for several reasons:

- **Transient failures**: Network timeouts, temporary errors. The agent retries assuming the first call may not have succeeded.
- **Uncertainty**: The agent may not know whether a call succeeded. Retrying appears safe.
- **Model hallucinations**: The agent may "forget" it already called a tool and call again.
- **Prompt context limits**: Long conversations can cause earlier tool results to be dropped. The agent loses awareness of prior calls.

In all cases, the agent cannot reliably avoid duplicate calls. The tool must be designed for retries.

## Why Idempotency Is Critical for Write Tools

A write tool performs a mutation: create, update, delete. If called twice with the same intent, an idempotent tool produces the same outcome as one call. A non-idempotent tool produces duplicated or conflicting side effects.

**Risks of non-idempotent write tools:**

- Duplicate records (tickets, orders, users)
- Double charges or duplicate notifications
- Conflicting updates (last-write-wins races)
- Unpredictable state that breaks downstream reasoning

Idempotency is not optional for write tools in agentic systems. Retries are inevitable.

## How to Test Idempotent Behavior

1. **Same inputs, multiple calls**: Call the tool N times with identical arguments. Assert the observable outcome (state, external side effect) is equivalent to a single call.
2. **Idempotency key**: If the tool accepts an idempotency key, call twice with the same key. Assert the second call returns the same result and does not create duplicate resources.
3. **Concurrent calls**: Simulate concurrent retries (same logical request). Assert no duplicate side effects.
4. **Partial failure**: If the first call succeeds and the second fails (e.g., resource already exists), assert the failure is handled gracefully and the agent receives a clear response.

## Example Idempotent Tool

```json
{
  "name": "create_user",
  "inputSchema": {
    "type": "object",
    "required": ["email", "idempotency_key"],
    "properties": {
      "email": { "type": "string", "format": "email" },
      "idempotency_key": {
        "type": "string",
        "description": "Required. Same key returns existing user."
      }
    }
  }
}
```

Behavior: Lookup by `idempotency_key` first. If a user exists with that key, return it. Otherwise create and store the key. Same key always returns the same user.

## Example Non-Idempotent Tool

```json
{
  "name": "send_email",
  "inputSchema": {
    "type": "object",
    "required": ["to", "subject", "body"],
    "properties": {
      "to": { "type": "string" },
      "subject": { "type": "string" },
      "body": { "type": "string" }
    }
  }
}
```

Behavior: Every call sends an email. No deduplication. Retries cause duplicate emails.

**Mitigation**: Add `idempotency_key`. Store (key -> sent) and return cached result for duplicate keys within a time window.

## Testing Strategies for Retries

| Strategy | Description |
|----------|-------------|
| Sequential retries | Call tool twice in sequence with same args. Assert outcome is idempotent. |
| Concurrent retries | Simulate two calls in parallel. Assert no duplicate side effects. |
| Key rotation | Call with key A, then key B. Assert two distinct resources. |
| Key reuse after TTL | If keys expire, call with same key after TTL. Document whether a new resource is created. |
| Failure then retry | First call fails (e.g., network). Retry succeeds. Assert final state is correct. |
| Success then retry | First call succeeds. Retry returns same result or clear "already exists" message. |

For tools that cannot be idempotent (e.g., send one-time notification), document this explicitly and design confirmation or human-in-the-loop workflows.
