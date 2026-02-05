# TypeScript Examples

Equivalent TypeScript examples for MCP tool testing. Focus on structure, not libraries.

## Tool Contract Validation

Validate that tool input conforms to a schema and that output conforms to expectations.

```typescript
// Schema: JSON Schema for create_ticket
const CREATE_TICKET_INPUT_SCHEMA = {
  type: "object",
  required: ["title", "body"],
  properties: {
    title: { type: "string", minLength: 1, maxLength: 200 },
    body: { type: "string", minLength: 1, maxLength: 10000 },
    idempotency_key: { type: "string" },
  },
} as const;

const CREATE_TICKET_OUTPUT_SCHEMA = {
  type: "object",
  required: ["ticket_id", "status"],
  properties: {
    ticket_id: { type: "string" },
    status: { type: "string" },
  },
} as const;

function validateInput(schema: { required?: string[]; properties?: Record<string, unknown> }, data: Record<string, unknown>): string[] {
  const errors: string[] = [];
  for (const key of schema.required ?? []) {
    if (!(key in data)) {
      errors.push(`Missing required field: ${key}`);
    }
  }
  for (const key of Object.keys(data)) {
    if (!(key in (schema.properties ?? {}))) {
      errors.push(`Unknown field: ${key}`);
    }
  }
  return errors;
}

function validateOutput(schema: { required?: string[] }, data: Record<string, unknown>): string[] {
  const errors: string[] = [];
  for (const key of schema.required ?? []) {
    if (!(key in data)) {
      errors.push(`Missing required output field: ${key}`);
    }
  }
  return errors;
}

function testContractRejectsMissingRequired(): void {
  const result = validateInput(CREATE_TICKET_INPUT_SCHEMA, { body: "x" });
  if (!result.some((e) => e.includes("title"))) throw new Error("Expected title error");
}
```

## Permission Enforcement Testing

Assert that tools reject out-of-scope requests.

```typescript
function checkScope(
  _userId: string,
  workspaceIds: string[],
  resourceWorkspaceId: string
): boolean {
  return workspaceIds.includes(resourceWorkspaceId);
}

function testMissingScopeRejected(): void {
  const userWorkspaces = ["ws_A"];
  const resourceWorkspace = "ws_B";
  if (checkScope("u1", userWorkspaces, resourceWorkspace)) {
    throw new Error("Expected rejection for out-of-scope resource");
  }
}

function testCorrectScopeAccepted(): void {
  const userWorkspaces = ["ws_A", "ws_B"];
  const resourceWorkspace = "ws_B";
  if (!checkScope("u1", userWorkspaces, resourceWorkspace)) {
    throw new Error("Expected acceptance for in-scope resource");
  }
}

function testEmptyScopeRejected(): void {
  const userWorkspaces: string[] = [];
  const resourceWorkspace = "ws_A";
  if (checkScope("u1", userWorkspaces, resourceWorkspace)) {
    throw new Error("Expected rejection for empty scope");
  }
}
```

## Retry and Idempotency Testing

Assert that calling a tool twice with the same idempotency key yields equivalent outcome.

```typescript
const idempotencyStore: Record<string, { ticket_id: string; status: string }> = {};

function createTicketSimulation(
  title: string,
  body: string,
  idempotencyKey: string | null
): { ticket_id: string; status: string } {
  if (idempotencyKey && idempotencyKey in idempotencyStore) {
    return idempotencyStore[idempotencyKey];
  }
  const result = {
    ticket_id: `TKT-${Object.keys(idempotencyStore).length + 1}`,
    status: "created" as const,
  };
  if (idempotencyKey) {
    idempotencyStore[idempotencyKey] = result;
  }
  return result;
}

function testIdempotentSameResult(): void {
  for (const k of Object.keys(idempotencyStore)) delete idempotencyStore[k];
  const key = "key_001";
  const r1 = createTicketSimulation("t1", "b1", key);
  const r2 = createTicketSimulation("t1", "b1", key);
  if (r1.ticket_id !== r2.ticket_id || r1.status !== r2.status) {
    throw new Error("Expected identical result for idempotent call");
  }
}

function testNonIdempotentWithoutKey(): void {
  for (const k of Object.keys(idempotencyStore)) delete idempotencyStore[k];
  const r1 = createTicketSimulation("t1", "b1", null);
  const r2 = createTicketSimulation("t1", "b1", null);
  if (r1.ticket_id === r2.ticket_id) {
    throw new Error("Expected different result without idempotency key");
  }
}
```

## Replay Comparison

Compare actual tool result to recorded baseline.

```typescript
function replayCompare(
  actual: Record<string, unknown>,
  expected: Record<string, unknown>,
  ignoreFields: string[] = []
): string[] {
  const ignore = new Set(ignoreFields);
  const diffs: string[] = [];
  for (const [k, v] of Object.entries(expected)) {
    if (ignore.has(k)) continue;
    if (!(k in actual)) {
      diffs.push(`Missing key: ${k}`);
      continue;
    }
    if (v === "{{any}}") {
      const a = actual[k];
      if (a == null || a === "") {
        diffs.push(`Key ${k}: expected non-empty, got ${a}`);
      }
      continue;
    }
    if (actual[k] !== v) {
      diffs.push(`Key ${k}: expected ${v}, got ${actual[k]}`);
    }
  }
  return diffs;
}

function testReplayMatchesBaseline(): void {
  const baseline = { ticket_id: "{{any}}", status: "created" };
  const actual = { ticket_id: "TKT-001", status: "created" };
  const diffs = replayCompare(actual, baseline);
  if (diffs.length > 0) throw new Error(diffs.join("; "));
}

function testReplayDetectsRegression(): void {
  const baseline = { ticket_id: "{{any}}", status: "created", title: "Test" };
  const actual = { ticket_id: "TKT-001", status: "created" };
  const diffs = replayCompare(actual, baseline);
  if (!diffs.some((d) => d.includes("title"))) {
    throw new Error("Expected regression for missing title");
  }
}
```

## Notes

These examples use plain TypeScript. No MCP SDK, test framework, or HTTP server. Adapt to your stack. The structure aligns with the principles in the playbook: contract validation, permission checks, idempotency, and replay comparison.
