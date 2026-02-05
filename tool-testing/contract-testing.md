# Contract Testing for MCP Tools

## What a Tool Contract Is

A tool contract is the explicit specification of what a tool accepts, returns, and does. It consists of:

1. **Name**: A stable, unique identifier. The agent uses this to select and invoke the tool.
2. **Inputs**: Required and optional parameters, with types and constraints.
3. **Outputs**: The structure and semantics of the result. Not just shape, but meaning.
4. **Side effects**: What the tool does to the outside world: writes, deletions, external API calls.

The contract is the agreement between the tool implementer and the agent (or its operator). Violations cause misbehavior that is hard to debug and potentially harmful.

## Why Strict Contracts Matter for Agents

Agents rely on tool contracts to:

- **Choose the right tool**: Ambiguous names or overlapping inputs lead to wrong tool selection.
- **Construct valid arguments**: Missing or incorrect schema causes invalid calls or silent misuse.
- **Interpret results**: Undocumented output semantics cause the agent to misinterpret success or failure.
- **Reason about side effects**: Hidden side effects cause duplicate writes, unintended deletions, or unexpected external calls.

A loose or undocumented contract shifts responsibility to the LLM. LLMs cannot reliably infer intent from vague descriptions. Strict contracts reduce guesswork and failure modes.

## Schema Validation for Tool Inputs and Outputs

### Input Validation

Before execution, validate that:

- All required parameters are present.
- Parameter types match the schema (string, number, boolean, array, object).
- Enums and constraints (min, max, pattern) are satisfied.
- Unknown parameters are rejected or explicitly ignored.

Reject invalid input with a clear error message. Do not coerce or guess. Silent coercion hides bugs.

### Output Validation

After execution, validate that:

- The result conforms to the declared output schema.
- No extra fields are added unless documented.
- Error responses use a consistent structure.

Output validation catches implementation bugs before the agent receives incorrect data.

## Example Tool Contract

```json
{
  "name": "create_ticket",
  "description": "Create a support ticket. Idempotent when given the same idempotency_key.",
  "inputSchema": {
    "type": "object",
    "required": ["title", "body"],
    "properties": {
      "title": {
        "type": "string",
        "minLength": 1,
        "maxLength": 200
      },
      "body": {
        "type": "string",
        "minLength": 1,
        "maxLength": 10000
      },
      "idempotency_key": {
        "type": "string",
        "description": "Optional key to deduplicate retries. Same key returns same ticket."
      }
    }
  },
  "sideEffects": ["creates support ticket in external system"]
}
```

Output contract:

```json
{
  "ticket_id": "string",
  "status": "string",
  "created_at": "string (ISO 8601)"
}
```

## Example of a Contract Violation

**Violation**: The tool returns `ticketId` (camelCase) in the output, but the schema declares `ticket_id` (snake_case).

**Consequence**: An agent that expects `ticket_id` may treat the result as missing or malformed. Downstream tools (e.g., `update_ticket`) receive incorrect identifiers.

**Test**: Assert that the actual output JSON conforms to the declared schema. Fail the test if field names or types diverge.

## Checklist for Contract Completeness

- [ ] Tool name is stable and unique within the server
- [ ] All required inputs are documented with types and constraints
- [ ] Optional inputs are documented; defaults are specified
- [ ] Input schema rejects unknown parameters or documents allowed extras
- [ ] Output schema declares all fields the tool returns
- [ ] Error responses have a documented structure
- [ ] Side effects are listed explicitly
- [ ] Idempotency behavior is documented for write tools
- [ ] Tests validate input rejection for malformed arguments
- [ ] Tests validate output conformance against the schema
