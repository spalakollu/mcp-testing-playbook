# Replay Testing for MCP Tools

## Why Deterministic Replay Matters

Agent behavior is non-deterministic. The same prompt can produce different tool call sequences. Testing for regressions requires a stable baseline: a recorded sequence of tool calls and expected outcomes.

Replay testing:

1. Captures real or synthetic tool call sequences
2. Replays them against a tool implementation
3. Compares outcomes to the recorded baseline
4. Detects regressions when outcomes diverge

Without replay, changes to a tool can break downstream agent behavior in ways that unit tests miss.

## Capturing and Replaying Tool Calls

### Capture Format

Record each tool call and its result:

```json
{
  "session_id": "sess_abc123",
  "calls": [
    {
      "sequence": 1,
      "tool_name": "create_ticket",
      "arguments": {
        "title": "Bug in login",
        "body": "Users cannot log in",
        "idempotency_key": "key_xyz"
      },
      "result": {
        "ticket_id": "TKT-001",
        "status": "created"
      }
    },
    {
      "sequence": 2,
      "tool_name": "get_ticket",
      "arguments": {
        "ticket_id": "TKT-001"
      },
      "result": {
        "ticket_id": "TKT-001",
        "status": "created",
        "title": "Bug in login"
      }
    }
  ]
}
```

Include: tool name, arguments, and the recorded result. Optionally include timing, context, or session state.

### Replay Process

1. Load the replay record
2. For each call in sequence, invoke the tool with the recorded arguments
3. Compare the actual result to the recorded result
4. Report divergence

### Handling Non-Determinism

Some tools produce non-deterministic output (e.g., timestamps, IDs). Options:

- **Ignore specific fields**: Compare only fields that are deterministic (e.g., status, count)
- **Schema-only comparison**: Assert structure and types, not exact values
- **Fuzzy matching**: Define equivalence rules (e.g., timestamp within 1 second)

Document which fields are ignored and why.

## Example Replay Record

```json
{
  "version": 1,
  "description": "Create ticket and fetch status",
  "calls": [
    {
      "sequence": 1,
      "tool_name": "create_ticket",
      "arguments": {
        "title": "Test",
        "body": "Body",
        "idempotency_key": "replay_key_001"
      },
      "result": {
        "ticket_id": "{{any_string}}",
        "status": "created"
      }
    },
    {
      "sequence": 2,
      "tool_name": "get_ticket",
      "arguments": {
        "ticket_id": "{{from_previous:1:ticket_id}}"
      },
      "result": {
        "ticket_id": "{{any_string}}",
        "status": "created",
        "title": "Test"
      }
    }
  ]
}
```

`{{any_string}}` indicates a value that must be non-empty but need not match exactly. `{{from_previous:1:ticket_id}}` indicates the value comes from the result of call 1. These placeholders enable replay when IDs are generated.

## Example Regression Detection

**Baseline**: Call 1 returns `{ "ticket_id": "TKT-001", "status": "created" }`. Call 2 returns `{ "ticket_id": "TKT-001", "status": "created", "title": "Test" }`.

**After change**: Call 2 returns `{ "ticket_id": "TKT-001", "status": "created" }` (missing `title`).

**Regression**: The output schema changed. Downstream agents that expect `title` in the response will fail or behave incorrectly.

**Assertion**: Replay test compares the actual call 2 result to the baseline. The missing `title` field triggers a failure.

## Using Replays to Detect Regressions

- Run replay tests in CI on every change to the tool implementation
- Add new replay records when new agent flows are validated
- Maintain a replay suite that covers critical paths (create, read, update, delete, error handling)
- When a replay fails, decide: fix the tool to restore baseline, or update the baseline if the change is intentional
